Welcome to the SNAPDocs wiki!

Table of Contents
=================

   * [Approaching a SNAP project](SNAPDocs.wiki/Approaching-a-SNAP-project.md#approaching-a-snap-project)
      * [Overview](SNAPDocs.wiki/Approaching-a-SNAP-project.md#overview)
      * [Grammar](SNAPDocs.wiki/Export-Model.md#grammar)
      * [Description](SNAPDocs.wiki/Export-Model.md#description)
      * [Examples](SNAPDocs.wiki/Export-Model.md#examples)

   * [Connecting to SNAP](SNAPDocs.wiki/Getting-data-into-SNAP.md#connecting-to-snap)
      * [Defining external table to your datasets](SNAPDocs.wiki/Getting-data-into-SNAP.md#defining-external-table-to-your-datasets)
      * [Creating star schemas](SNAPDocs.wiki/Getting-data-into-SNAP.md#creating-star-schemas)
      * [Creating an OLAP Index](SNAPDocs.wiki/Getting-data-into-SNAP.md#creating-an-olap-index)
      * [Populating the Qube.](SNAPDocs.wiki/Getting-data-into-SNAP.md#populating-the-qube)

   * [Launch SNAP on EC2 from GitLab](SNAPDocs.wiki/Launching-EC2-cluster-from-GitLab.md#launch-snap-on-ec2-from-gitlab)
      * [Launch the desired cluster from a specified commit](SNAPDocs.wiki/Launching-EC2-cluster-from-GitLab.md#launch-the-desired-cluster-from-a-specified-commit)
      * [What this will do:](SNAPDocs.wiki/Launching-EC2-cluster-from-GitLab.md#what-this-will-do)
      * [Access the cluster remotely](SNAPDocs.wiki/Launching-EC2-cluster-from-GitLab.md#access-the-cluster-remotely)
         * [1.  Go to the AWS EC2 console:](SNAPDocs.wiki/Launching-EC2-cluster-from-GitLab.md#1--go-to-the-aws-ec2-console)
         * [2.  See the EC2 instances you just created:](SNAPDocs.wiki/Launching-EC2-cluster-from-GitLab.md#2--see-the-ec2-instances-you-just-created)
         * [3.  Go to the flintrock security-group](SNAPDocs.wiki/Launching-EC2-cluster-from-GitLab.md#3--go-to-the-flintrock-security-group)
         * [4.  Add a new rule for your IP address](SNAPDocs.wiki/Launching-EC2-cluster-from-GitLab.md#4--add-a-new-rule-for-your-ip-address)
         * [5.  You can now access the cluster!](SNAPDocs.wiki/Launching-EC2-cluster-from-GitLab.md#5--you-can-now-access-the-cluster)
         * [6.  Destroy the cluster](SNAPDocs.wiki/Launching-EC2-cluster-from-GitLab.md#6--destroy-the-cluster)
      * [Limitations and Issues:](SNAPDocs.wiki/Launching-EC2-cluster-from-GitLab.md#limitations-and-issues)
      * [How this works:](SNAPDocs.wiki/Launching-EC2-cluster-from-GitLab.md#how-this-works)


   * [This notebook is based on sample data to illustrate metric binning](SNAPDocs.wiki/Understanding-metric-binning.md#this-notebook-is-based-on-sample-data-to-illustrate-metric-binning)
      * [Connect to SNAP](SNAPDocs.wiki/Understanding-metric-binning.md#connect-to-snap)
      * [Defining Bins when creating the SNAP Qube](SNAPDocs.wiki/Understanding-metric-binning.md#defining-bins-when-creating-the-snap-qube)
         * [First lets refresh our memory on how metrics are defined in a standard Qube](SNAPDocs.wiki/Understanding-metric-binning.md#first-lets-refresh-our-memory-on-how-metrics-are-defined-in-a-standard-qube)
         * [Next lets see how we define bins](SNAPDocs.wiki/Understanding-metric-binning.md#next-lets-see-how-we-define-bins)
                  * [Structure of Bins](SNAPDocs.wiki/Understanding-metric-binning.md#structure-of-bins)
               * [ Dimensions as binned metric ](SNAPDocs.wiki/Understanding-metric-binning.md#-dimensions-as-binned-metric-)
               * [ Measures as binned metric ](SNAPDocs.wiki/Understanding-metric-binning.md#-measures-as-binned-metric-)
            * [ Putting it all together ](SNAPDocs.wiki/Understanding-metric-binning.md#-putting-it-all-together-)
      * [The full OLAP Index command with Binning](SNAPDocs.wiki/Understanding-metric-binning.md#the-full-olap-index-command-with-binning)

   * [ivy](SNAPDocs.wiki/useful-aliases.md#ivy)
   * [snap](SNAPDocs.wiki/useful-aliases.md#snap)

Table of Contents created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc)
