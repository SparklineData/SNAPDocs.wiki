
# Setting up the AWS cluster for TPCDS testing
These instructions are prepared for performance testing the AWS cluster with 4+1 instances using the jmeter

Things you need
================
* Metastore database
* 100Scale Data  (already exists in S3)
* Spark properties file
* JDK and spark binaries

Setup the instances
==================
Create the EC2 instances through the AWS console. (choose any linux distribution)
Example 1 i3.large driver and 4 i3.xlarge executors.
Make sure you have the same security group for all the instances.
Modify the security group and open up all the ports with in the security group.

Install JDK and spark

```
sudo rpm -ivh jdk-8u181-linux-x64.rpm
unset JAVA_HOME
tar zxvf spark-2.2.1-bin-hadoop2.7.100scale.tgz
```

create mount points
-------------------
This will depend on the type of instance you choose. for i3.xlarge you only need to do the first 3 lines.


```
sudo mkdir /dev/mnt1
sudo mkfs -t ext4 /dev/nvme0n1
sudo mount -t ext4 /dev/nvme0n1 /dev/mnt1

sudo mkdir /dev/mnt2
sudo mkfs -t ext4 /dev/nvme1n1
sudo mount -t ext4 /dev/nvme1n1 /dev/mnt2
```
create Folders
--------------
```
sudo mkdir /dev/mnt1/log
sudo mkdir /dev/mnt1/tmp
sudo mkdir /dev/mnt1/work
sudo mkdir /dev/mnt1/local
sudo chmod 777 /dev/mnt1/*
sudo chmod 777 /dev/mnt1
```

setup ssh
----------
You need to setup ssh so that driver can ssh into each instance and each instance can ssh into driver without password

```
mkdir -p ~/.ssh
ssh-keygen -t rsa -P ""

#repeat for all slaves
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```

Aliases
-------
Setup the following aliases
```
alias snap-tpcds="sbin/start-sparklinedatathriftserver.sh \"/home/ec2-user/snap-assembly-2.3.0-SNAPSHOT.jar\" --properties-file /home/ec2-user/tpcds.spark.properties --master spark://<Ec2-Driver-Internal_Address>:7077"
alias snap-standalone="sbin/start-master.sh;sbin/start-slaves.sh"
alias snap-stop='sbin/stop-sparklinedatathriftserver.sh'
```

Edit the configuration
---------------------
Edit the spark configuration file conf/aliases in the driver  instance and add the slave instances.

Copy files and startup
----------------------
Copy script files such as star-sparklinedatathriftserver.sh 

Start the spark server and sparkline server using the following commands.

```
snap-standalone
snap-tpcds
```


Use ssh tunneling for spark UI
------------------------------
ssh commands

```
ssh -i ~/.ssh/sri-1.pem -L 4040:127.0.0.1:4040 ec2-user@<EC2-Driver-Instance>
ssh -i ~/.ssh/sri-1.pem -L 4040:127.0.0.1:4040 ec2-user@<EC2-Driver-Instance>
ssh -i ~/.ssh/sri-1.pem -L 10000:127.0.0.1:10000 ec2-user@<EC2-Driver-Instance>
```
