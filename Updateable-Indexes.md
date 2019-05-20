Currently any fact updates require the rebuilding of Cube Segments. We contain the rebuilding by restricting
 it to 'changed' or 'new' partitions. 

This works reasonably well in limited scenarios, for example when source data is partitioned by some time element(day, 
 month,quarter...). Even in this scheme *late arriving* facts or *restated* facts require rebuild of past 
 segments. So currently when you issue an `update olap index` command it could potentially lead to an entire 
 index reconstitution even if only a single fact has been changed in each partition. 

In case of non partitioned Cubes the only option is to rebuild the Cube on every update action. In case of Cubes partitioned
on other fields we usually have had to rebuild the Cube: every partition that receives new data needs to be rebuild. 
 
One thing to keep in mind is the breakdown of the cost of indexing:
- the time it takes to assemble a Fact Row, primarily this is the cost to join in all contextual tables
- the  time it takes to build the in memory structures of a Segment
  - during ingestion the dictionaries and columnar structures as constructed
  - the conversion to Spark datatypes to Index storage types can also add a non-trivial overhead
- the time to convert the local memory and disk structures to a final storage format, and then the movement
  of the final file to deep store.
  
In case of complex Star Schemas(like GE with `20` table join graphs) Step 1 is the costliest step. Step 2 usually takes
up more time than step 3: this is a function of number dimensions and rows in the segment, the datatypes involved etc.

**Goals:**
- reduce Cube update time for all Cube update scenarios. Ideally update time should be
  relatable to amount change in the Cube.

**Note: the goal is not to merge in change on the fly**

## Defining an Updateable Index
There is a new SNAP creation parameter **indexupdateinfo**. Use this to specify details on how the source tables can be tracked
for changes. An **Updateable** Index must have this option.

### IndexUpdateInfo specification

 Name | Description |
--- | --- | 
keyColumn | This is a column from the **Fact** table. |
 | | Currenly it must be of *Integral* datatype |
insertOrUdatedRowExpression | A String representing a sql predicate |
 |  | on the star schema join graph(so qualified columns are ok) | 
 |  |This expression is used to identify updated |
 | | or new fact rows in the source tables |
deletedRowExpression | A String representing a sql predicate |
 | | on the star schema join graph(so qualified columns are ok) | 
 | | This expression is used to identify deleted fact rows |

#### SNAP Source Last Update Time
- Users can set an appropriate value for `spark.sparklinedata.spmd.source.lastupdatetimestamp`
    - Update operation will only consider source rows after given timestamp (in long, representation of milliseconds).
    - If value is 0, it would consider all of the rows.
    - Please note, if snap_source_last_update_time is used in IndexUpdateInfo, then even at insert time this value would be used.
    - You may reset this before each individual insert and update operation.
- Expressions can use the `snap_source_last_update_time` column which will be made available in
the Source Scan Plan.

#### Specification Validations
- The Key Column must be from the Fact table and must be of IntergalType
  - subsequently we relax this to allow multiple columns and any datatype. 
  - Since having a numeric key is very prevalent we don't anticipate this to be a major issue
    - in case a numeric key is missing, current workaround is to add in a numeric key in a **view** on top of the
      source fact table.
- The insertOrUdatedRowExpression must be a validate expression on the join graph of the Star Schema, and
  it must be a boolean expression. It can refer to the `snap_source_last_update_time` attribute.
- The deletedRowExpression must be a validate expression on the join graph of the Star Schema, and
    it must be a boolean expression. It can refer to the `snap_source_last_update_time` attribute.
- The SNAP Index cannot have a *IndexTimestampDimensionColumnInfo* assigned. Because the 
  rows in the segment need to be ordered by the key column.
- The SNAP Index cannot have a *addCountMetric* defined. Because this would imply index time aggregation of 
  source rows.
- If Stats are available for the source columns, we validate that the ndv of the keyColumn is greater than the
  number of rows in the table.
- If the *keyColumn* is modeled as a dimension, we log a **warning**(but allow it) that the user should consider
  modeling the column as a metric to avoid Index bloat.
- Update of partitioning column is not supported.
- We also do not find it meaningful to have null values in partitioning columns.
- In case of Insert Overwrite on Updateable Index, only the affected partition will have change of rows.
  The Index partitions having no changes of rows will remain as it is. So user experience may change depending upon Partitioning scheme of Indexes.
  
#### Update Expression Suggestions
- the expression can involve columns from any Star-Schema table
- but be mindful of the numbers of rows that can match an update expression.
  - avoid choosing an expression involve only dimension columns. For e.g.
    if you have a **Product** table with an *update_timestamp* you set the update expression as
    `product.update_timestamp > snap_source_last_update_time` This will cause all fact rows that are associated
    with updated products to be re-indexed (if all rows qualify with above expression). 
    Reach for the technique of 'not adding type-1 dimension columns' in the SNAP Index before considering
    such an update expression.
- A good starting point is a expression involving a timestamp column form the fact table.
- In case of complex expressions made of multiple disjuncts
  - try to ensure each disjunct has a predicate involving a timestamp column form the fact table.
    For e.g. 
    `(fact.updt_ts > snap_source_last_update_time and product.updt_ts > snap_lit) or (f.updt_ts > .. and cust.updt_ts > snap_lit)`
  
## Indexing invocation
There are no user facing changes on this. User still uses the **insert** and **update** DML statements.
If the statements have *partition* predicates applied only segments under those partitions are rebuild.

## Examples

### Example 1: Partitioned Flat Case
Consider the following partitioned table:
```sql
CREATE TABLE if not exists lines_updateable_table_noidx(
          key int,
          key2 string,
          strMetric string,
          tsMetric timestamp,
          tsMetric2 string,
          dblMetric double,
          update_ts timestamp,
          is_deleted boolean,
          p int
          )
      USING orc
      OPTIONS (path "src/test/resources/lines_updateable")
      partitioned by (p)
```

- it is a table of some arbitrary facts
- keyed by `key` column
- update happens as
  - addition of new partitions `p`
  - cdc feeds to existing partitions
    - new rows identified by the `update_ts`. So in this case there is only 1 date marker, but easy to extend
      to separate `create` and `update` timestamps
    - updated rows identifed by `update_ts`
    - deleted rows flagged as `is_deleted = true`

The Update specification for this is:

```json
{
   "jsonClass" : "IndexUpdateInfo",  
   "keyColumn" : "key",
   "insertOrUdatedRowExpression" : "update_ts > snap_source_last_update_time",
   "deletedRowExpression" : "is_deleted"
}
```

The entire SNAP definition is:
```sql

create olap index lines_updateable_table_idx on lines_updateable_table
      dimensions "key,key2"
      OPTIONS (
        path "src/test/resources/spmd/lines_updateable_index",
        indexFieldInfos '[ {  "jsonClass" : "IndexMetricInfo",  "column" : "strMetric",  "isNullable" : true,  "nullValue" : "",  "aggregator" : {    "maxBytes" : 1  }}, {  "jsonClass" : "IndexMetricInfo",  "column" : "tsMetric",  "isNullable" : true,  "nullValue" : "2017-06-29T17:15:13.546Z",  "aggregator" : "TimestampAggregator",  "extractInfo" : {    "jsonClass" : "TimestampMetricExtractInfo",    "timeElems" : [ "year", "dayofmonth", "dayofyear", "quarter", "month", "hour", "minute", "second" ]  }}, {  "jsonClass" : "IndexMetricInfo",  "column" : "tsMetric2",  "isNullable" : true,  "nullValue" : "2017-06-29T10:15:13.546",  "aggregator" : "TimestampAggregator",  "extractInfo" : {    "jsonClass" : "TimestampMetricExtractInfo",    "timeElems" : [ "year", "dayofmonth", "dayofyear", "quarter", "month", "hour", "minute", "second" ]  }}, {  "jsonClass" : "IndexMetricInfo",  "column" : "dblMetric",  "isNullable" : true,  "nullValue" : "0.0",  "aggregator" : "DoublePrecisionSumAggregator"} ]',
        nonAggregateQueryHandling "push_project_and_filters",
        allowTopNRewrite "true"
        preferredSegmentSize "2k"
        indexupdateinfo '{  "jsonClass" : "IndexUpdateInfo",  "keyColumn" : "key",  "insertOrUdatedRowExpression" : "update_ts > snap_source_last_update_time",  "deletedRowExpression" : "is_deleted"}'
      )
      partition by p
```
- It is not necessary to create Index having partitioning columns (lines_updateable_table_idx) being same as source table (lines_updateable_table).