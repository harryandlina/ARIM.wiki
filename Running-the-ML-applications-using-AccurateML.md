This page introduces how to run the three approaches of AccurateML on three applications: regression, SVM classifier, and k-means clustering.

## Step 1. Required Environment and Software Stacks
**Recommended OS**: Centos 6.0 or later.

**Libraries**

* JDK 1.6 or later
* C compiler, such as gcc
* C++ compiler, such as g++
* OpenSSH

**Software Stacks**

* Hadoop
* Spark
* Redis

## Step 2. Get the software package
Download the AccurateML software package [[Executable jar file](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/AccurateML.tar)]

Decompress the package
<pre>  $ tar -xvf AccurateML.tar
</pre>

## Step 3. Download the running scripts
We take the **regression** application as example to explain Step 3 to 5. The running of the other applications can be conducted in a similar way.

1. The sampling based approximate approach: [Sampling.sh](https://github.com/harryandlina/AccurateML/blob/master/scripts/regression/GHG/Sampling.sh)  
2. The approach based on ranking all the original data points according to their correlations to model accuracy: [RankingWithOriginalDataPoints.sh](https://github.com/harryandlina/AccurateML/blob/master/scripts/regression/GHG/RankingWithOriginalDataPoints.sh)  
3. The AccurateML approach: [AccurateML.sh](https://github.com/harryandlina/AccurateML/blob/master/scripts/regression/GHG/AccurateML.sh) 

For the **SVM** and **k-means** applications, the corresponding running scripts can be downloads from: https://github.com/harryandlina/AccurateML/tree/master/scripts

## Step 4. Download the input data sets
Download the input data sets, e.g. the Greenhouse Gas Observing (GHG) Network Data Set from [the project homepage](https://github.com/harryandlina/AccurateML/wiki#download) for the **regression** application.

Upload the training and test sets into HDFS, e.g. <code>hdfs:/GHG.test</code> and <code>hdfs:/GHG.train</code> 

For the **SVM** and **k-means** applications, the example data sets can also be downloaded from [the project homepage](https://github.com/harryandlina/AccurateML/wiki#download).

## Step 5. Run the workload
1. The sampling based approximate approach:

<pre>  $ ./Sampling.sh</pre>

2. The approach based on ranking all the original data points according to their correlations to model accuracy: 

<pre>  $ ./RankingWithOriginalDataPoints.sh</pre>
 
3. The AccurateML approach: 

<pre>  $ ./AccurateML.sh</pre>

_Please note that both the AccurateML.tar and the running script are in the same fold._