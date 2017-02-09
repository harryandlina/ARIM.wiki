# Setting up Spark
Installation and Configuration of Software 
## 1 Setting up Hadoop 
1. Prerequisites   
Java JDK: version 1.8 or later  
 Hadoop: we recommend version 2.7.3, which was used and tested in our environment. 
2. Download Hadoop 
Download [[hadoop-2.7.3.tar.gz](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/hadoop-2.7.3.tar.gz)](／)
3. Configure Hadoop 
Decompress the Hadoop package.   
`$ tar -zxvf hadoop-2.7.3.tar.gz`   
Edit the configuration file:   
`$ cd hadoop-1.2.1/conf`  
In hadoop-env.sh, Add:   
export JAVA_HOME=/path/to/java_home  
 In core-site.xml:, Add:  
` <configuration> <property> <name>fs.default.name</name> <value>hdfs://master_node_hostname:9100</value></property>`
`<property> <name>fs.defaultFS</name><value>hdfs://localhost:9000</value></property> </configuration>`  
In hdfs-site.xml:, Add:  
 `<configuration> <property> <name>dfs.namenode.name.dir</name><value>/path/to/store/metadata</value><description></description></property> <property> <name>dfs.datanode.data.dir</name><value>/path/to/store/hdfs_data</value><description></description> </property> <property> <name>dfs.replication</name><value>replication_num</value> </property> </configuration>`  
4. Start Hadoop  
Format the HDFS:   
`$ ./bin/hdfs namenode -format`  
Start Hadoop:    
`$ ./sbin/start-all.sh `
5. Make sure Hadoop is running  
`$ jps `  
you will see SecondaryNameNode,Namenode and DataNode are running 
6. Add Hadoop path to /etc/profile    
In /etc/profile, Add:    
export HADOOP_HOME=your_hadoop_home_path    
`$ source /etc/profile `   
7. Stop Hadoop     
`$ ./sbin/stop-all.sh` 

## 2 Setting up Spark
1. Prerequisites 
Java JDK: version 1.8 or later  
Scala: version 2.11.7 or later   
Hadoop: version 2.7.3 
2. Download Spark 
Download [[spark-2.0.0-bin-hadoop2.7.tar](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/spark-2.0.0-bin-hadoop2.7.tar)](/)
3. Configure Spark Decompress the Spark package. $ tar spark-2.0.0-bin-hadoop2.7.tar 
Edit the configuration file:   
In ./conf/spark-env.sh , Add:  
 export SPARK_DIST_CLASSPATH=$(hadoop classpath)  
 Add the Spark home path to the environment variable of the system.   
In /etc/profile , Add:   
export SPARK_HOME=/path/to/spark export PATH=$PATH:$SPARK_HOME  
export PATH = $PATH:$SPARK_HOME/bin  
`$ source /etc/profile`  
  
## 3 Setting up Redis
1. Download Redis
Download [[redis-3.2.3](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/redis.tar.gz)](/)  
2. Startup Redis  
`$ ./src/redis-server `
