Welcome to the SNAP User Documentation!

# Introduction  
  - [Overview](https://github.com/SparklineData/SNAPDocs/wiki/Product-Overview)
  - [Approaching a SNAP project](https://github.com/SparklineData/SNAPDocs/wiki/Approaching-a-SNAP-project)
  - [FAQ](https://github.com/SparklineData/SNAPDocs/wiki/Frequently-Asked-Questions)

# User Guides and Tutorials
   - [Getting Started and Connecting to SNAP](https://github.com/SparklineData/SNAPDocs/wiki/Getting-Started)
   - [Creating a SNAP Qube on a flattened dataset](https://github.com/SparklineData/SNAPDocs/wiki/Creating-a-SNAP-Qube:-Flattened-dataset)
   - [Creating a SNAP Qube on a star schema](https://github.com/SparklineData/SNAPDocs/wiki/Example:-Star-Schema-and-SNAP)
   - [eCommerce Notebook with SNAP](https://github.com/SparklineData/SNAPDocs/blob/master/ecommercedataset-example.ipynb)
   - [Designing SNAP Qubes from Transaction normalized tables](https://github.com/SparklineData/SNAPDocs/wiki/Designing-QUBES---From-Transaction-normalized-tables)
   - [Optimizing for `count distinct` queries](https://github.com/SparklineData/SNAPDocs/wiki/Fast-queries-on-count-distinct)
 
# SNAP Indexing Guides
  - [Quick Into to Ingesting Data Into SNAP](https://github.com/SparklineData/SNAPDocs/wiki/Quick-Intro-to-getting-data-in-SNAP)
  - [Indexing Overview](https://github.com/SparklineData/SNAPDocs/wiki/Indexing-Overview)
  - [Optimizing the Indexing Process](https://github.com/SparklineData/SNAPDocs/wiki/Indexing-process-tuning)
  - [Update-able Indexes](https://github.com/SparklineData/SNAPDocs/wiki/Updateable-Indexes)
  - [Understanding Metric Binning](https://github.com/SparklineData/SNAPDocs/wiki/Understanding-metric-binning)
  - [Using Double Precision Datatypes](https://github.com/SparklineData/SNAPDocs/wiki/Using-double-precision-datatypes)

# SNAP Segment Cache
  - [The Segment Cache Lifecycle](https://github.com/SparklineData/SNAPDocs/wiki/Segment-Cache-Lifecycle)
  - [Segment Cache Views](https://github.com/SparklineData/SNAPDocs/wiki/Segment-Cache-View)
  - [Segment Query Cache](https://github.com/SparklineData/SNAPDocs/wiki/Segment-query-cache)
# SQL Reference
  - [Segment Cache Manager View](https://github.com/SparklineData/SNAPDocs/wiki/SegmentCacheManager-View)
  - [Tuning the Segment Cache](https://github.com/SparklineData/SNAPDocs/wiki/Tuning-SNAP-Segment-Cache)

### Star Schema Commands
* [Create Star Schema](/SparklineData/SNAPDocs/wiki/Create-Star-Schema)
* [Analyze Star Schema](/SparklineData/SNAPDocs/wiki/Analyze-Star-Schema)
* [Drop Star Schema](/SparklineData/SNAPDocs/wiki/DropStarSchema)
* [Refresh Star Schema](/SparklineData/SNAPDocs/wiki/RefreshStarSchema)

### SNAP Index Commands
* [Create SNAP Index](https://github.com/SparklineData/SNAPDocs/wiki/CREATE-OLAP-INDEX)
* [Insert SNAP Index](https://github.com/SparklineData/SNAPDocs/wiki/INSERT-OLAP-INDEX)
* [Update SNAP Index](https://github.com/SparklineData/SNAPDocs/wiki/UPDATE-OLAP-INDEX)
* [Alter SNAP Index](https://github.com/SparklineData/SNAPDocs/wiki/ALTER-OLAP-INDEX)
* [Drop SNAP Index](https://github.com/SparklineData/SNAPDocs/wiki/DROP-OLAP-INDEX)
* [Describe SNAP Index](https://github.com/SparklineData/SNAPDocs/wiki/DESCRIBE-OLAP-INDEX)
### SNAP Index Segment Commands
* [Clear SNAP Segments](https://github.com/SparklineData/SNAPDocs/wiki/CLEAR-OLAP-INDEX-SEGMENTS)
* [Show SNAP Segments](https://github.com/SparklineData/SNAPDocs/wiki/SHOW-OLAP-INDEX-SEGMENTS)
* [Recover SNAP Segments cache state](https://github.com/SparklineData/SNAPDocs/wiki/RECOVER-SEGMENT-CACHE-STATE)

### SNAP Model Commands
* [Export Model](https://github.com/SparklineData/SNAPDocs/wiki/EXPORT-MODEL)
* [Import Model](https://github.com/SparklineData/SNAPDocs/wiki/IMPORT-MODEL)
### Misc Commands
* [Analyze OLAP Table](https://github.com/SparklineData/SNAPDocs/wiki/ANALYZE-OLAP-TABLE)
* [Analyze Star Schema](https://github.com/SparklineData/SNAPDocs/wiki/ANALYZE-STAR-SCHEMA)
* [SNAP VERSION](https://github.com/SparklineData/SNAPDocs/wiki/SNAP-VERSION)
* [Invalidate Session Metadata Cache](https://github.com/SparklineData/SNAPDocs/wiki/INVALIDATE-SESSION-METADATA-CACHE)

### Runtime Views
* [Segment Cache View](/SparklineData/SNAPDocs/wiki/Segment-Cache-View)
* [SegmentCacheManager View](/SparklineData/SNAPDocs/wiki/SegmentCacheManager-View)
* [OLAP Index Design Views](/SparklineData/SNAPDocs/wiki/OLAP-Index-Design-Views)
### Segment Cache
* [Segment cache report](https://github.com/SparklineData/SNAPDocs/wiki/Ref:SNAP-segment-cache-report) 
* [Segment cache metrics](/SparklineData/SNAPDocs/wiki/SNAP-segment-cache-metrics)
* [Segment cache lifecycle](/SparklineData/SNAPDocs/wiki/Segment-Cache-Lifecycle)
### Query Cache
* [Segment Query cache metrics](/SparklineData/SNAPDocs/wiki/Segment-Query-Cache-Metrics)
* [Segment Query cache](/SparklineData/SNAPDocs/wiki/Segment-query-cache)
***
## SNAP Configuration
* [SNAP Metrics](/SparklineData/SNAPDocs/wiki/SNAP-Metrics)
* [SNAP Configuration parameters](/SparklineData/SNAPDocs/wiki/SNAP-configuration-parameters)
* [SNAP with Kerberos/JDBC](/SparklineData/SNAPDocs/wiki/Kerberos-and-jdbc-connections)
* [Spark Fair Scheduler](/SparklineData/SNAPDocs/wiki/fair-scheduler-xml)
* [SNAP Jar version](https://github.com/SparklineData/SNAPDocs/wiki/Config:snap-jar-version)

## SNAP on Oracle Cloud Infrastructure (OCI)
* [SNAP access OCI ObjectStore](https://github.com/SparklineData/SNAPDocs/wiki/SNAP-OCI-ObjectStore)
* [SNAP on Oracle BDC](https://github.com/SparklineData/SNAPDocs/wiki/SNAP-Oracle-BDC)

## Performance
* [Tuning SNAP Segment Cache](https://github.com/SparklineData/SNAPDocs/blob/master/TuningSegmentServing.pdf)
* [SNAP Performance - Things to consider](https://github.com/SparklineData/SNAPDocs/blob/master/SNAP%20Performance.pdf)

## Other
* [SNAP File format options](https://github.com/SparklineData/SNAPDocs/wiki/SNAP-File-Format-Options)
* [Updateable Indexes](https://github.com/SparklineData/SNAPDocs/wiki/Updateable-Indexes)
