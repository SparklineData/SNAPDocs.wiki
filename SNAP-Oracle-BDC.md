## Prerequisites
- you have a running BDC cluster
- Node SNAP is installed on must have hive client library setup
- Optional: you have OCI ObjectStore acces from the master node

## Install SNAP on a cluster Node
- typically the Master Node
- Use the Oracle account for setting up SNAP
- down and unzip [Apache Spark 2.2.1](https://spark.apache.org/releases/spark-release-2-2-1.html)
- install [SNAP for OCI](SNAP-Install-on-OCI) on the Master node
- configure SNAP to use hive metastore of cluster
  - copy /etc/hive/conf/hive-site.xml to SPARK_HOME/conf
  - edit hive-site.xml to remove all tez related entries
- update hive thrift server ports to an unused port
- ensure the YARN Queue used has enough resources allocated.