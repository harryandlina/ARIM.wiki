# Setting up Spark
Installation and Configuration of the Spark software stack.
 
## 1. Setting up Hadoop 
### Prerequisites   
Java JDK: version 1.8 or later  
 Hadoop: we recommend version 2.7.3, which was used and tested in our environment. 

### Download Hadoop 
[[hadoop-2.7.3.tar.gz](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/hadoop-2.7.3.tar.gz)](／)

### Configure Hadoop 
1. Decompress the Hadoop package.   
`$ tar -zxvf hadoop-2.7.3.tar.gz`   

2. Edit the configuration file:   
`$ cd hadoop-1.2.1/conf`  

3. In _hadoop-env.sh_, Add:   
`export JAVA_HOME=/path/to/java_home`

4.  In _core-site.xml_, Add:  
` <configuration> <property> <name>fs.default.name</name> <value>hdfs://master_node_hostname:9100</value></property>`
`<property> <name>fs.defaultFS</name><value>hdfs://localhost:9000</value></property> </configuration>`  

5. In _hdfs-site.xml_, Add:  
 `<configuration> <property> <name>dfs.namenode.name.dir</name><value>/path/to/store/metadata</value><description></description></property> <property> <name>dfs.datanode.data.dir</name><value>/path/to/store/hdfs_data</value><description></description> </property> <property> <name>dfs.replication</name><value>replication_num</value> </property> </configuration>`  

### Start Hadoop  
1. Format the HDFS:   
`$ ./bin/hdfs namenode -format`  

3. Start Hadoop:    
`$ ./sbin/start-all.sh`

### Make sure Hadoop is running  
`$ jps `  

Note: You will see _SecondaryNameNode_, _Namenode_ and _DataNode_ are running 

### Add Hadoop path to /etc/profile    
In _/etc/profile_, Add:    
`export HADOOP_HOME=your_hadoop_home_path`   

Then,
`$ source /etc/profile `   

### Stop Hadoop     
`$ ./sbin/stop-all.sh` 

## 2. Setting up Spark

### Prerequisites 
Java JDK: version 1.8 or later  
Scala: version 2.11.7 or later   
Hadoop: version 2.7.3 

### Download Spark 
[[spark-2.0.0-bin-hadoop2.7.tar](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/spark-2.0.0-bin-hadoop2.7.tar)](/)

### Configure Spark

1. Decompress the Spark package.
`  $ tar spark-2.0.0-bin-hadoop2.7.tar`

2. Edit the configuration file:   
In _./conf/spark-env.sh_ , add:  
` export SPARK_DIST_CLASSPATH=$(hadoop classpath)`

3. Add the Spark home path to the environment variable of the system.   
In _/etc/profile_ , add:   
`export SPARK_HOME=/path/to/spark export PATH=$PATH:$SPARK_HOME  
export PATH = $PATH:$SPARK_HOME/bin`

Then,

`$ source /etc/profile`  
  
## 3. Setting up Redis
### Download Redis
[[redis-3.2.3](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/redis.tar.gz)](/)  

### Startup Redis  
`$ ./src/redis-server `
