- Use the `oci` filesystem scheme to read and write data from OCI

## Example
```
-- source table
create table  oci_test_parquet 
(            
  record_id  double,
  warehouse_item_code  string,
  location  string,
  location_desc  string,
  icost  double
)
using parquet 
options (path "oci://testbucket@testnamespace/testparquet" )
;

-- snap cube
create olap index oci_test_parquet_snap on oci_test_parquet 
dimension warehouse_item_code is nullable nullvalue "na"
dimension location is nullable nullvalue "na"
metric icost aggregator doublesum is nullable nullvalue "0.0"
options (
  path "oci://testbucket@testnamespace/testsnap",
  rowflushboundary "20000", 
  nonaggregatequeryhandling "push_project_and_filters", 
  avgsizeperpartition "25mb",
  preferredsegmentsize "25mb", 
  defaultnullvalue "0"
);

-- insert/update/query
insert into olap index oci_test_parquet_snap of oci_test_parquet;

-- queries
select count(*) from oci_test_parquet;
select location, avg(icost)
from oci_test_parquet;
```