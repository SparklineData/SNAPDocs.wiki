## Prerequisites
- You must have a [OCI](https://docs.us-phoenix-1.oraclecloud.com/Content/GSG/Concepts/baremetalintro.htm) account
- You must have [API access](https://docs.us-phoenix-1.oraclecloud.com/Content/API/Concepts/sdks.htm) from the machine where you are installing SNAP
  - private API key file must be accessible from this machine
- You need to obtain the [OCI HDFS JAR](https://docs.us-phoenix-1.oraclecloud.com/Content/API/Concepts/sdks.htm)
  - we have tested with version `2.7.2.0`
  - make sure the jar is _unsigned_. You can run `zip -d oci_hdfs.jar "META-INF/*.SF" "META-INF/*.RSA"` to unsign the jar

## Installation
- Run the [SNAP Installer](https://github.com/SparklineData/SNAPDocs/wiki/Install:SNAP-installer).
- After running `snap-tool init` add oci configure entries in `snap/conf/sparkline.properties`
```
spark.hadoop.fs.oci.client.hostname=
spark.hadoop.fs.oci.client.auth.tenantId=
spark.hadoop.fs.oci.client.auth.userId=
spark.hadoop.fs.oci.client.auth.fingerprint=
spark.hadoop.fs.oci.client.auth.pemfilepath=
```
- copy **oci hdfs jar** to `${SNAP_HOME}/jars/oci-hdfs-full.jar`
- **start snap with oci:** `snap-tool start-oci`