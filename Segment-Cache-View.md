Use `snap$cachesegments` view to get an idea of the segment files on **cluster** hosts.
Output structure of the view is:
```
indexName : StringType
segmentName : StringType
partitionValues : StringType
creationTime : StringType
lastAccessTime : StringType
size : LongType
host : StringType
```

### Example
```
select * from `snap$cachesegments`
```