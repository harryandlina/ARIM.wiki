# AccurateML
## Accurate and Fast Machine Learning on Spark
## Overview 
The following Figure shows an example of applying AccurateML with two components. In _similarity-preserving data aggregation component_, step 1 transforms a $6\times 5$ input data into a $6\times 1$ reduced data set; step 2 divides the six data points into two parts; and step 3 generates two aggregated data points $ad^{(1)}$ and $ad^{(2)}$. In \emph{accuracy-aware approximate process}, part 1 and 2 are ranked according to the correlations of $ad^{(1)}$ and $ad^{(2)}$. Suppose part 2 is ranked first, the original data points in this part ($d^{(4)}$ to $d^{(6)}$) are processed because they are expected to have higher correlations to result accuracy.

![An example process of using AccurateML](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/ExampleAccurateML.jpg)

## Download AccurateML
**Project**

1. [Executable jar file](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/AccurateML.tar)
2. The whole project

**Datasets**

1.  Regression dataset: _Greenhouse Gas Observing (GHG) Network Data Set_ [[Source](https://archive.ics.uci.edu/ml/datasets/Greenhouse+Gas+Observing+Network)], [[File: Training set](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/GHG.train_.tar.gz)], [[File: Test set](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/GHG.test_.tar.gz)]
2.  SVM dataset: _Reuters Corpus Volume 1 (rcv1) Data Set_ [[Source](http://trec.nist.gov/data/reuters/reuters.html)], [[File: Training set](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/rcv1.train_.tar.gz)], [[File: Test set](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/rcv1.test_.tar.gz)]
3.  k-means dataset (Dense): _Daily and Sports Activities (DSA) Data Set_ [[Source](https://archive.ics.uci.edu/ml/datasets/Daily+and+Sports+Activities)], [[File](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/DSA.tar.gz)]
4.  k-means dataset (Sparse): _Enron Data Set_ [[Source](http://archive.ics.uci.edu/ml/datasets/Bag+of+Words)], [[File](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/Enron.tar.gz)]

## Using AccurateML
**Setting up Spark**: https://github.com/harryandlina/AccurateML/wiki/Setting-up-Spark

## License
AccurateML is available for researchers interested in machine learning on Spark. The project is open-source under the Apache License, Version 2.0. Please use all files in compliance with the License. Software developed externally (not by AccurateML group)

* Spark: http://spark.incubator.apache.org/
* Hadoop: http://www.apache.org/licenses/LICENSE-2.0
* Scala: http://www.scala-lang.org/download/2.9.3.html
* MLLib: http://spark.apache.org/mllib/
* LibSVM: http://www.csie.ntu.edu.tw/~cjlin/libsvm/
* UCI machine learning repository: https://archive.ics.uci.edu/ml/datasets.html

## Acknowledgements
We thank the our industry partners including Costas Voglis at Nodalpoint LTD, Greece, and experts at Huawei Technologies Co. LTD, China for their support and comments on the AccurateML.

We also thank all the members (Fan Zhang, Yishun Dou, Fengming Ge, Siguang Huang, Zan Zong, and Jianfeng Zhan) at ICT, Chinese Academy of Sciences for contributing the improvements.

Contacter: Rui Han (hanrui@ict.ac.cn), Fan Zhang (zhangfan@ict.ac.cn)