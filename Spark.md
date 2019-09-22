- [Hadoop shortcomings](#hadoop-shortcomings)
- [Spark Compared to Hadoop](#spark-compared-to-hadoop)
- [Contributors](#contributors)
- [Not Suited](#not-suited)
- [Components](#components)
  - [Core](#core)
  - [Streaming](#streaming)
  - [SQL](#sql)
  - [GraphX](#graphx)
  - [MLib](#mlib)
- [RunTime Components](#runtime-components)
- [RDD](#rdd)
  - [Operations](#operations)
    - [Transform](#transform)
    - [Action](#action)
- [DataFrame](#dataframe)
- [DataSet](#dataset)
- [Tungsten](#tungsten)
- [Catalyst](#catalyst)
- [Job](#job)
- [Task](#task)
- [Spark Session](#spark-session)
- [Broadcast Variable](#broadcast-variable)
- [Concepts](#concepts)
- [How](#how)
- [Terms](#terms)
- [References](#references)


## Hadoop shortcomings
- MapReduce had to store the results in HDFS, which makes it slow for iterative processing.
- Not every problem might fit into Map and Reduce steps, which are low level apis. Many tools have sprung up around them increasing the complexity.

## Spark Compared to Hadoop
- Stores results in memory which makes it 100 times faster than Hadoop.
- APIs are simple compared to MapReduce.

## Contributors
- Cloudera and Databricks are the major contributors to Apache Spark.

## Not Suited
- Not for OLTP, only for batch.

## Components
### Core
- Consists of basic functionalities required for other components and required for running jobs.
- RDD (Resilient Distributed DataSet) - basic building block of data
- Accessing various file systems
- Means of sharing information between nodes
- Networking, Security, Scheduling, Data Shuffling, ...


### Streaming
- Batch Analytics applied to data in a time window.
- Ingesting realm time streaming data
- Sources - HDFS, Kafka, Flume, Twitter, ZeroMQ and custom
- Automatic recovery of processes
- *DStreams(Descritized Streams)* - Data representation in steams -> RDDs

### SQL
- Manipulating large sets of distributed, structured data using SQL Subet of Spark and Hive SQL.
- JSON and Parquet files also, RDMS, Hive,..
- *Catalyst* framework for optimizations, customizable.
- Includes Thrift

### GraphX
- Building graphs and graph processing algorithms like Shortest Path, Page Rank...

### MLib
- Library of Machine Learning algorithms
- Handles data sets via RDDs or DataFrames.

## RunTime Components

- Spark applications run as independent sets of processes on a cluster, coordinated by the SparkContext object in your main program (called the driver program).
- Spark Context connects to several types of **cluster managers**
- Spark acquires processes called **executors**, which store data and perform computations.
- Application code is sent to executors
- SparkContext sends tasks to executors to execute
- The driver program must listen for and accept incoming connections from its executors throughout its lifetime (Check [Cluster Overview](#references))

![Spark Execution Flow](images/spark-components-flow.png)

## RDD

- Is fundamental abstraction in spark.
- Immutable
  - Cannot be changed
  - Creates a new RDD out of transformation
- Resilient
  - Not the data set is not replicated but transformations are logged
- Distributed
- Processes and ordering are referred to as *Lineage*
### Operations
#### Transform
- produce a new RDD applying same manipulation like filter and map
- Two Types
  - Narrow Dependencies
    - Each input partition will contribute to one o/p partition

    ![Narrow Transformations](images/spark_narrow_transformations.png)

  - Wide Depndencies    
    - input partitions contribute to many o/p partitions.
    - Shuffle

    ![Wide Transformations](images/spark_wide_transformations.png)
#### Action
- trigger a computation and return result to caller or perform actions on RDD elements.

## DataFrame
- Data From is a [RDD](#rdd) with a schema.

## DataSet

## Tungsten
- Efficient Memory management for data access.
- For Performance.

## Catalyst
- Optimizer for Data access. 

## Job
- Job could mean any action submitted like map, collect...

## Task
- A task is an individual granular work to be done.
- A Job could trigger multiple tasks.

## Spark Session
- Is the way spark executes User Defined Functions across cluster.
- One-One correspondance between spark application and spark session.

## Broadcast Variable
- Creating broadcast variables is only useful when tasks across multiple stages need the same data or when caching the data in deserialized form is important.

## Concepts
- all core data structures are immutable

## How
1. How is the performance better.
   - Because of cache
2. Can Spark replace Hadoop infrastructure and Management tools. Oozie, Zookeeper, HBase(!!!)
   1. No
3. How does spark distributed data
   1. Can parallelize the input data (in this case data is expected to be available at all worked nodes)
   2. External sources (Like HDFS), rdd is split across nodes
4. Is variable in Main Application program updated when program is executed in Worked nodes
   1. Check Documentation on closures.
   2. Can use accumulator or collect.
5. Where does driver process run
   1. *deploy-mode* of *spark-submit*, mentions whether to deploy driver on the worker nodes or locally as an external client 
6. Where does Spark UI run
   1. Spark UI runs on driver node
7. How to see lineage
   1. Call explain on DataFrame.




## Terms

- Predicate Pushdown
- Schema Inference



## References
- [Sample Data - Github archives](https://data.gharchive.org/)
- [Command Line Tool for JSON formatting highlighting](https://stedolan.github.io/jq/)
- [Gossip Protocol](https://en.wikipedia.org/wiki/Gossip_protocol)
- [Apache Gossip Blog](https://medium.com/@mirage20/data-replication-control-in-apache-gossip-35777771e2bb)
- [Apache Parquet](https://en.wikipedia.org/wiki/Apache_Parquet)
- [Apache Parque video](https://youtu.be/MZNjmfx4LMc)
- [Command shell to connect to Hive - Beeline](https://cwiki.apache.org/confluence/display/Hive/HiveServer2+Clients)
- [Bloom Filter - Probabilistic Data Structure](https://en.wikipedia.org/wiki/Bloom_filter)
- [BigData File Formats - Blog](https://www.datanami.com/2018/05/16/big-data-file-formats-demystified/)
- [Spark Example - Github](https://github.com/apache/spark/tree/v2.4.4)
- [Spark 1 Velcano ITerator model - blog](https://medium.com/@tilakpatidar/vectorized-and-compiled-queries-part-1-37794c3860cc)
- [What are Spark Applications - Databrocks Blog](https://databricks.com/glossary/what-are-spark-applications)
- [Project Tungsten - Databricks blog](https://databricks.com/blog/2015/04/28/project-tungsten-bringing-spark-closer-to-bare-metal.html)
- [Partioning Under the hood - blog](https://medium.com/@thejasbabu/spark-under-the-hood-partition-d386aaaa26b7)
- [SQL Catalyst Optimizer](https://databricks.com/blog/2015/04/13/deep-dive-into-spark-sqls-catalyst-optimizer.html)
- [Spark - How do workers get data distributed](https://stackoverflow.com/questions/55084510/apache-spark-how-data-is-loaded-in-spark-application)
- [Spark - Accumulate results from Tasks/executors](https://www.linkedin.com/pulse/using-broadcast-accumulators-apache-spark-shahzad-aslam/)
- [Spark - Cluster Overview](https://spark.apache.org/docs/2.2.0/cluster-overview.html)
- [Shuffling Problems](https://medium.com/@foundev/you-won-t-believe-how-spark-shuffling-will-probably-bite-you-also-windowing-e39d07bf754e)