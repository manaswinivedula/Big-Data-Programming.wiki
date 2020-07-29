## Task 1- Classification

### Naive Bayes

* It is a classification technique based on Bayes’ Theorem with an assumption of independence among predictors. In simple terms, a Naive Bayes classifier assumes that the presence of a particular feature in a class is unrelated to the presence of any other feature.

* Initially the dataset has been read and the few columns are label encoded and their name is being changed

* Then input columns are selected and the data is splitter into training and testing data into 70:30 ratio 

* The training data is trained on the Naive Bayes algorithm and the test data will be tested on the trained model.

* finally the essential metrics are calculated.

The following is the source code for Naive Bayes


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/q1.PNG)

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/q2.PNG)



The following are the schemas and the features that are considered for all the classification models.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/o1.PNG)

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/o2.PNG)



The following are the calculated metrics for the Naive Bayes classification.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/o3.PNG)


### Decision Tree

* Decision Tree algorithm belongs to the family of supervised learning algorithms. Unlike other supervised learning algorithms, the decision tree algorithm can be used for solving regression and classification problems too.

* Initially the dataset has been read and the few columns are label encoded and their name is being changed

* Then input columns are selected and the data is splitter into training and testing data into 70:30 ratio 

* The training data is trained on the Decision tree algorithm and the test data will be tested on the trained model.

* finally the essential metrics are calculated.

The following is the source code for the Decision tree.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/q3.PNG)

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/q4.PNG)


The following are the calculated metrics for the Decision tree.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/o4.PNG)


### Random Forest

* Random forest is a supervised learning algorithm. The "forest" it builds, is an ensemble of decision trees, usually trained with the “bagging” method. The general idea of the bagging method is that a combination of learning models increases the overall result.

* Initially the dataset has been read and the few columns are label encoded and their name is being changed

* Then input columns are selected and the data is splitter into training and testing data into 70:30 ratio 

* The training data is trained on the Decision tree algorithm and the test data will be tested on the trained model.

* finally the essential metrics are calculated.

The following is the source code for the Random Forest.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/q5.PNG)

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/q6.PNG)


The following are the calculated metrics for the Random Forest.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/o5.PNG)


### Clustering

### K Means
* Kmeans algorithm is an iterative algorithm that tries to partition the dataset into Kpre-defined distinct non-overlapping subgroups (clusters) where each data point belongs to only one group. It tries to make the intra-cluster data points as similar as possible while also keeping the clusters as different (far) as possible. It assigns data points to a cluster such that the sum of the squared distance between the data points and the cluster’s centroid (arithmetic mean of all the data points that belong to that cluster) is at the minimum. The less variation we have within clusters, the more homogeneous (similar) the data points are within the same cluster.

* Initially the dataset has been read and the few columns are label encoded and their name is being changed

* Then input columns are selected and the data is splitter into training and testing data into 70:30 ratio 

* The training data is trained on the  K Means algorithm and the test data will be tested on the trained model.

* finally the essential metrics are calculated.

The following is the source code for the  K Means.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/q7.PNG)



The following are the schemas and the features that are considered for all the clustering model.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/o6.PNG)


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/o7.PNG)


The following are the calculated centers for the  K Means.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/o8.PNG)


### Regression
### Linear regression

*  linear Regression is a supervised machine learning algorithm where the predicted output is continuous and has a constant slope. It's used to predict values within a continuous range, (e.g. sales, price) rather than trying to classify them into categories.

* Initially the dataset has been read and the few columns are label encoded and their name is being changed

* Then input columns are selected and the data is splitter into training and testing data into 70:30 ratio 

* The training data is trained on the Linear Regression algorithm and the test data will be tested on the trained model.

* finally the essential metrics are calculated.

The following is the source code for the  Linear regression.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/q8.PNG)

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/q9.PNG)


The following are the schemas and the features that are considered for all the Regression models.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/o10.PNG)

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/o11.PNG)

The following is the output of linear Regression.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/o12.PNG)

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/o13.PNG)


###  Logistic Regression

* Logistic Regression is a Machine Learning algorithm which is used for the classification problems, it is a predictive analysis algorithm and based on the concept of probability.

* Initially the dataset has been read and the few columns are label encoded and their name is being changed

* Then input columns are selected and the data is splitter into training and testing data into 70:30 ratio 

* The training data is trained on the logistic regression algorithm and the test data will be tested on the trained model.

* finally the essential metrics are calculated.

The following is the source code for the logistic regression.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/q10.PNG)

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/q11.PNG)


The following is the output of logistic regression.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-14/Documentation/o14.PNG)

### Referneces 

1. http://spark.apache.org/docs/1.4.1/mllib-guide.html

2. http://www.slideshare.net/jeykottalam/mllib

3. http://www.slideshare.net/Hadoop_Summit


