# ARIM
## Real-time and Accurate Iterative ML on Spark
## Overview 
In the era of Big Data (data velocity), real-time and accurate machine learning tasks are needed is necessary in many practical scenarios:

1. Stock trend prediction, the regression model must be built fast enough to catch the trends;
2. Astronomical observation, the image data is collected periodically (e.g. 10 minutes) and the classifier of the data should be constructed quickly to send out the detected new objects in real time;
3. Recommendation systems, its factorization model should be re-created periodically and short re-creation period is crucial for better recommendation;
4. Object recognition in video streams, online classifier training is needed for real-time visual tracking;
5. Topic detection in social media, fast clustering of streaming data is needed.

However, the model training process can be very computational expensive and long due to the _massive instance_ of the input data. ARIM is developed to address the challenge of real-time model training using small proportions of input data, while still maintaining small model accuracy losses (compared to that of _exact result_ produced using the entire input data). The basic idea of ARIM is to quickly identify the most accuracy-related parts of input data and then use these parts in model training.

The following Figure shows an example of applying ARIM with two _components_. The _similarity-preserving data aggregation_ component first transforms the 5-dimensional input data into a 1-dimensional reduced data set. It then divides the six data points into two parts, and generates two aggregated data points ad^(1) and ad^(2). Using the _Accuracy-aware processing per iteration_ component, parts 1 and 2 are ranked according to the correlations of ad^(1) and ad^(2). Suppose part 2 is ranked first, the original data points in this part (that is, d^(4) to d^(6)) are processed because they are expected to have higher correlations to result accuracy.

![An example process of using ARIM](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/ExampleAccurateML.jpg)

ARIM is implemented in Scala and it current supports three popular machine learning applications on Spark:

1. Neural network based non-linear regression [[source](http://www.nodalpoint.com/nonlinear-regression-using-spark-part-1-nonlinear-models/)]
2. Sequential minimal optimization (SMO) based support vector machine (SVM) classifier [[source](https://github.com/harryandlina/ARIM/tree/master/project/svm/shun)]
3. k-means clustering [[source](http://spark.apache.org/docs/latest/ml-clustering.html#k-means)]

## Download 
**ARIM Software package** [[Executable jar file](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/AccurateML.tar)]

**Datasets**

1.  Regression dataset: _Greenhouse Gas Observing (GHG) Network Data Set_ [[Source](https://archive.ics.uci.edu/ml/datasets/Greenhouse+Gas+Observing+Network)], [[File: Training set](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/GHG.train_.tar.gz)], [[File: Test set](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/GHG.test_.tar.gz)]
2.  SVM dataset: _Reuters Corpus Volume 1 (rcv1) Data Set_ [[Source](http://trec.nist.gov/data/reuters/reuters.html)], [[File: Training set](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/rcv1.train_.tar.gz)], [[File: Test set](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/rcv1.test_.tar.gz)]
3.  k-means dataset (Dense): _Daily and Sports Activities (DSA) Data Set_ [[Source](https://archive.ics.uci.edu/ml/datasets/Daily+and+Sports+Activities)], [[File](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/DSA.tar.gz)]
4.  k-means dataset (Sparse): _Enron Data Set_ [[Source](http://archive.ics.uci.edu/ml/datasets/Bag+of+Words)], [[File](http://prof.ict.ac.cn/BigDataBench/wp-content/uploads/2017/02/Enron.tar.gz)]

## Using ARIM
[Setting up Spark](https://github.com/harryandlina/ARIM/wiki/Setting-up-Spark)

[Running the ML applications using ARIM](https://github.com/harryandlina/ARIM/wiki/Running-the-ML-applications-using-ARIM) 

[Configuring ARIM](https://github.com/harryandlina/ARIM/wiki/Configuring-ARIM)

## License
ARIM is available for researchers interested in machine learning on Spark. The project is open-source under the Apache License, Version 2.0. Please use all files in compliance with the License. Software developed externally (not by ARIM group)

* Spark: http://spark.incubator.apache.org/
* Hadoop: http://www.apache.org/licenses/LICENSE-2.0
* Scala: http://www.scala-lang.org/download/2.9.3.html
* MLLib: http://spark.apache.org/mllib/
* LibSVM: http://www.csie.ntu.edu.tw/~cjlin/libsvm/
* UCI machine learning repository: https://archive.ics.uci.edu/ml/datasets.html

## Acknowledgements
We thank the our collaborator [Costas Voglis](https://scholar.google.com/citations?user=a9W0EPUAAAAJ&hl=en&oi=ao), data scientist at [Nodalpoint LTD](http://www.nodalpoint.com/), Greece; and our industry partners: the system experts at Huawei Technologies Co. LTD, China for their support and comments on the ARIM.

We also thank all the members (Lydia Y. Chen at IBM Research Zurich and Fan Zhang, Yishun Dou, Fengming Ge, Siguang Huang, Zan Zong, Xin Chen, Zihan Jiang, and Jianfeng Zhan at ICT, Chinese Academy of Sciences) for contributing the implementation.

Contacter: Rui Han (hanrui@ict.ac.cn), Fan Zhang (zhangfan@ict.ac.cn)