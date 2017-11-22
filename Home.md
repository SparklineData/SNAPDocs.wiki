Welcome to the SNAPDocs wiki!

Table of Contents
=================

   * [SNAP User Guide](/SparklineData/SNAPDocs/wiki/Approaching-a-SNAP-project#approaching-a-snap-project)
      * [Product Overview](/SparklineData/SNAPDocs/wiki/Product-Overview)      
      * [Approaching a SNAP project](/SparklineData/SNAPDocs/wiki/Approaching-a-SNAP-project#overview)
      
      * [Grammar](/SparklineData/SNAPDocs/wiki/Export-Model#grammar)
      * [Description](/SparklineData/SNAPDocs/wiki/Export-Model#description)
      * [Examples](/SparklineData/SNAPDocs/wiki/Export-Model#examples)

   * [Connecting to SNAP](/SparklineData/SNAPDocs/wiki/Getting-data-into-SNAP#connecting-to-snap)
      * [Defining external table to your datasets](/SparklineData/SNAPDocs/wiki/Getting-data-into-SNAP#defining-external-table-to-your-datasets)
      * [Creating star schemas](/SparklineData/SNAPDocs/wiki/Getting-data-into-SNAP#creating-star-schemas)
      * [Creating an OLAP Index](/SparklineData/SNAPDocs/wiki/Getting-data-into-SNAP#creating-an-olap-index)
      * [Populating the Qube.](/SparklineData/SNAPDocs/wiki/Getting-data-into-SNAP#populating-the-qube)

   * [Launch SNAP on EC2 from GitLab](/SparklineData/SNAPDocs/wiki/Launching-EC2-cluster-from-GitLab#launch-snap-on-ec2-from-gitlab)
      * [Launch the desired cluster from a specified commit](/SparklineData/SNAPDocs/wiki/Launching-EC2-cluster-from-GitLab#launch-the-desired-cluster-from-a-specified-commit)
      * [What this will do:](/SparklineData/SNAPDocs/wiki/Launching-EC2-cluster-from-GitLab#what-this-will-do)
      * [Access the cluster remotely](/SparklineData/SNAPDocs/wiki/Launching-EC2-cluster-from-GitLab#access-the-cluster-remotely)
         * [1.  Go to the AWS EC2 console:](/SparklineData/SNAPDocs/wiki/Launching-EC2-cluster-from-GitLab#1--go-to-the-aws-ec2-console)
         * [2.  See the EC2 instances you just created:](/SparklineData/SNAPDocs/wiki/Launching-EC2-cluster-from-GitLab#2--see-the-ec2-instances-you-just-created)
         * [3.  Go to the flintrock security-group](/SparklineData/SNAPDocs/wiki/Launching-EC2-cluster-from-GitLab#3--go-to-the-flintrock-security-group)
         * [4.  Add a new rule for your IP address](/SparklineData/SNAPDocs/wiki/Launching-EC2-cluster-from-GitLab#4--add-a-new-rule-for-your-ip-address)
         * [5.  You can now access the cluster!](/SparklineData/SNAPDocs/wiki/Launching-EC2-cluster-from-GitLab#5--you-can-now-access-the-cluster)
         * [6.  Destroy the cluster](/SparklineData/SNAPDocs/wiki/Launching-EC2-cluster-from-GitLab#6--destroy-the-cluster)
      * [Limitations and Issues:](/SparklineData/SNAPDocs/wiki/Launching-EC2-cluster-from-GitLab#limitations-and-issues)
      * [How this works:](/SparklineData/SNAPDocs/wiki/Launching-EC2-cluster-from-GitLab#how-this-works)


   * [This notebook is based on sample data to illustrate metric binning](/SparklineData/SNAPDocs/wiki/Understanding-metric-binning#this-notebook-is-based-on-sample-data-to-illustrate-metric-binning)
      * [Connect to SNAP](/SparklineData/SNAPDocs/wiki/Understanding-metric-binning#connect-to-snap)
      * [Defining Bins when creating the SNAP Qube](/SparklineData/SNAPDocs/wiki/Understanding-metric-binning#defining-bins-when-creating-the-snap-qube)
         * [First lets refresh our memory on how metrics are defined in a standard Qube](/SparklineData/SNAPDocs/wiki/Understanding-metric-binning#first-lets-refresh-our-memory-on-how-metrics-are-defined-in-a-standard-qube)
         * [Next lets see how we define bins](/SparklineData/SNAPDocs/wiki/Understanding-metric-binning#next-lets-see-how-we-define-bins)
                  * [Structure of Bins](/SparklineData/SNAPDocs/wiki/Understanding-metric-binning#structure-of-bins)
               * [ Dimensions as binned metric ](/SparklineData/SNAPDocs/wiki/Understanding-metric-binning#-dimensions-as-binned-metric-)
               * [ Measures as binned metric ](/SparklineData/SNAPDocs/wiki/Understanding-metric-binning#-measures-as-binned-metric-)
            * [ Putting it all together ](/SparklineData/SNAPDocs/wiki/Understanding-metric-binning#-putting-it-all-together-)
      * [The full OLAP Index command with Binning](/SparklineData/SNAPDocs/wiki/Understanding-metric-binning#the-full-olap-index-command-with-binning)

   * [ivy](/SparklineData/SNAPDocs/wiki/useful-aliases#ivy)
   * [snap](/SparklineData/SNAPDocs/wiki/useful-aliases#snap)

Table of Contents created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc)