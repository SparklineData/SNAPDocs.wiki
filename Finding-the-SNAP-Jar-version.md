1.jar xvf <snap-assembly-2.....> .jar snap-version-info.properties

2.cat  snap-version-info.properties 

The contents will be something like the following:
```
version=1.0.0-SNAPSHOT
user=hbutani
revision=009a38d9e6a6c2c23cbca7dbe21ea1d2dbf2a1d0
branch=master
date=2017-07-10T04:00:18Z
url=git@github.com:SparklineData/snap.git
```

3.When reporting issues please include the revision entry.