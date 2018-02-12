<!-- --- title: A Typical Scenario: indexing a sales dataset -->
Consider that you have a DataSet about Sales Facts, where for each Sales Entry has detailed information about the Part, Supplier, Customer and Order. For those aware of theTPCH Benchmark the example schema here is built from that DataSet. Assume that you get a monthly dump of Sales Facts, and that your starting point is Data for the past 5 years. Based on your Analytics workloads you have decided that SparklineData SNAP platform has the potential to provide significant acceleration and management benefits. So you want to try it out. Let’s assume your Source Dataset has the following structure

```
CREATE TABLE IF NOT EXISTS sales_demo_source
  (  
     o_orderkey      INTEGER,
     o_orderstatus   STRING, 
     o_totalprice    DOUBLE, 
     o_orderdate     STRING, 
     o_orderpriority STRING,  
     o_shippriority  INTEGER,
     l_linenumber    INTEGER,
     l_quantity      DOUBLE, 
     l_extendedprice DOUBLE, 
     l_discount      DOUBLE, 
     l_tax           DOUBLE, 
     l_returnflag    STRING, 
     l_linestatus    STRING, 
     l_shipdate      STRING, 
     l_commitdate    STRING,  
     l_receiptdate   STRING,
     l_shipmode      STRING,
     order_year      STRING,
     ps_availqty     INTEGER,
     ps_supplycost   DOUBLE,
     s_name          STRING,
     s_acctbal       DOUBLE,
     s_nation        STRING,
     s_region        STRING,
     p_name          STRING,
     p_mfgr          STRING, 
     p_brand         STRING,
     p_type          STRING,
     p_size          INTEGER, 
     p_container     STRING,
     p_retailprice   DOUBLE,
     c_name          STRING,  
     c_phone         STRING, 
     c_acctbal       DOUBLE, 
     c_mktsegment    STRING,
     c_nation        STRING, 
     c_region        STRING,
     p_year          STRING, 
     p_month         STRING 
  )
using csv 
OPTIONS (path "s3a://snap-samples/sales/sourcedata")
partitioned by ( p_year, p_month )
```

The Dataset:

* is at the **grain **of individual Sales LineItems.
* Each LineItem has information about the Order, LineItem, Part, Supplier and Customer and several Timestamps about this Sales Item.
* we are capturing the Price, Quantity, Discount, Tax and other metrics about each LineItem.
* we also have recorded other metrics with this Fact, that are measurements about the Dimension/Context of this Fact: like the Size and Price of a Part, the Account Balance of a Supplier etc. This is a common technique of flattening all information about a Fact to the grain of the Fact.
* The DataSet is partitioned by Year and Month. The primary reasoning a partition scheme is to facilitate the process to consuming/ingesting new Facts. In our scenario assume we get a dump of new Facts at the end of every month that were shipped in that month. We could have secondary partition schemes such as further partitioning by Supplier in our case. The secondary partition scheme is driven by a combination of how data is received and of impact on Query Performance\(using Partition Pruning\).

**Alternate Scenarios/Not Covered Details**

```
1. Though we will not talk about it in our  example, it is ok to have the data further partitioned by say
   supplier. The decision should be driven by how you want to design your Index update process.

2. In our example we are describing the Indexing of 'Flattened' Dataset. We support Indexing of a
   Star/SnowFlake Schema. You need to describe the Star Schema before creating the OLAP Index. We have
   several examples of this on our wiki. In our example here we describe the Indexing processes for a
   Flattened Dataset, because the Star Schema doesn't add any new conceptual points but makes our SQLs
   very long.
```

## Defining the OLAP Index.

Now let’s get into the details of defining an OLAP Index for this DataSet.

### What to Index

The first thing to decide is: What is the Grain of your Index and what information is included in the Index. We require that the Index be at the same grain as the Facts\(support for different Indexing Grains will be provided through our Cube Management system in a future release\).

You can choose to exclude attributes/columns from the Index: a good example of this is a **Comment** field; slice-and-dice workloads typically don’t involve analysis of comments. But removal of a field should not change the grain of the Index. For example removing the partName from the Index in our example will mean that multiple lineItems in an order Parts with the same brand will be combined into a single row. **We don’t enforce this restriction: that the Index is at the grain of Facts, but Query Rewrites assume this is true.**

### The Index Partition scheme

SNAP indexes don't need to be partitioned but partitioning provides two advantages. 

1. Data can be indexed for a specific partition as it arrives. 
2. Some queries may be faster as partition pruning can be applied at run time. 

Choosing a partitioning scheme should be based on 

1. Need to re-process old facts for updates. In this case a partition size should be chosen so that any rows for that period can be reindexed. Example: If you have a daily partitioning scheme and you want your Qube updated hourly with new facts, SNAP will reindex data for that entire day partition, every hour. If you don't have a partition then the entire Qube has to be reindexed every hour which is more expensive. 

2. Query workloads. For example you may have multiple groups across the world looking at data for their country. Most of your query workload is at the country level. In such a case, in addition to date based partitioning, you can add additional partitions based on other columns such as country or region.


In this case we define a simple SNAP Qube as follows:

```
create OLAP INDEX sales_demo_snap on sales_demo_source
timestamp dimension l_shipdate spark timestampformat "yyyy-MM-dd" is nullable nullvalue "1992-01-01"
dimension c_mktsegment    is nullable nullvalue "NA"
dimension c_name          is nullable nullvalue "NA"  
dimension c_nation        is nullable nullvalue "NA" 
dimension c_phone         is nullable nullvalue "NA" 
dimension c_region        is nullable nullvalue "NA"
dimension l_commitdate    is nullable nullvalue "NA"  
dimension l_linenumber    is nullable nullvalue "0"
dimension l_linestatus    is nullable nullvalue "NA"  
dimension l_receiptdate   is nullable nullvalue "NA"
dimension l_returnflag    is nullable nullvalue "NA" 
dimension l_shipmode      is nullable nullvalue "NA" 
dimension o_orderdate     is nullable nullvalue "NA" 
dimension o_orderpriority is nullable nullvalue "NA"  
dimension o_orderstatus   is nullable nullvalue "NA" 
dimension o_shippriority  is nullable nullvalue "0" 
dimension order_year      is nullable nullvalue "NA"
dimension p_brand         is nullable nullvalue "NA"
dimension p_container     is nullable nullvalue "NA"
dimension p_mfgr          is nullable nullvalue "NA" 
dimension p_name          is nullable nullvalue "NA"   
dimension p_size          is nullable nullvalue "0" 
dimension p_type          is nullable nullvalue "NA"  
dimension s_name          is nullable nullvalue "NA"
dimension s_nation        is nullable nullvalue "NA"
dimension s_region        is nullable nullvalue "NA"
dimension o_orderkey      is nullable nullvalue "0"
metric ps_availqty     aggregator doubleSum is nullable nullvalue "0"
metric ps_supplycost   aggregator doubleSum is nullable nullvalue "0.0"
metric c_acctbal       aggregator doubleSum is nullable nullvalue "0.0" 
metric s_acctbal       aggregator doubleSum is nullable nullvalue "0.0"  
metric p_retailprice   aggregator doubleSum is nullable nullvalue "0.0"
metric o_totalprice    aggregator doubleSum is nullable nullvalue "0.0" 
metric l_tax           aggregator doubleSum is nullable nullvalue "0.0" 
metric l_quantity      aggregator doubleSum is nullable nullvalue "0.0" 
metric l_discount      aggregator doubleSum is nullable nullvalue "0.0" 
metric l_extendedprice aggregator doubleSum is nullable nullvalue "0.0" 
OPTIONS (path "s3a://snap-samples/sales/snap",  
         nonAggregateQueryHandling "push_project_and_filters",
         avgSizePerPartition  "800mb",
        preferredSegmentSize "400mb",
        rowFlushBoundary "25000")
PARTITION BY p_year,p_month
```

The create olap index command "defines" the Qube. You need the following "insert olap index" to ingest data into the Qube.
```
insert olap index sales_demo_snap on sales_demo_source;
```

Subsequently when indexing for some TimePeriod\(Month or Year\) worth of data set the partitions appropriately:

```
insert olap index sales_fact_index  of sales_fact
   partitions p_year="2016" p_month="12"
;

-- or to re-index a year issue
insert overwrite olap index sales_fact_index  of sales_fact
   partitions p_year="2016"
;


[[Related](https://github.com/SparklineData/SNAPDocs/wiki/Quick-Intro-to-getting-data-in-SNAP)]
