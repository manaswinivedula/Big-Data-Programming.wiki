### Spark and spark-x frameworks

### Initial configurations

* Initially the following configurations are added to build.sbt file

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/b1.PNG)

### Task
**1. Reading the CSV files and creating the data frames**

* The following is the source code for creating and displaying the output

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/q1.PNG)

* The following is the output

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/o1.PNG)

**Creating Vertices and edges from the data frames and creating a graph from those vertices and edges.**

* The following is the source code for creating and displaying the vertices, edges, and graph

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/q2.PNG)

* The following is the output

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/o2.PNG)

**2.Calculating the Triangle count**

* First, Computes set of neighbors for each vertex. For each edge, it computes the intersection of sets and sends the count to both vertices. Then Compute the sum at each vertex and then we divide by two since each triangle is counted twice. In this below code, we have used triangle count.run() to remove if any duplicates or any self edges are there.

* The following is the source code of the Triangle count

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/q3.PNG)

* The following is the output


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/o3.PNG)

**3.Shortest Path**

* Here the shortest path is calculated using the Dijkstra's algorithm. from each id to the destination the weight of edges and vertices is shown.

* The following is the source code

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/q4.PNG)

* The following is the output

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/o4.PNG)

**4.Page rank**

* PageRank probability is given by counting the number and quality which determines the importance of the website.

* The following is the source code  page rank for the vertices and weights of edges

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/q5.PNG)

* The following is the output of vertices page rank


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/o5.1.PNG)

* The following is the output of weights of edges


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/o5.2.PNG)

**5. Saving the generated graph**

* The following is the source code for saving the graph.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/q6.PNG)

* The following is the output

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/f1.PNG)

### Bonus
**2. Label Propagation Algorithm**

* It is a semi-supervised Machine learning algorithm that is used to label the unlabeled dataset. Initially, some part of data is being labeled and the remaining data find labels from the labeled data labeled by dividing them into groups.

* The following is the source code


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/q7.PNG)

* The following is the output.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/o6.PNG)

**2. BFS algorithm**

* The BFS algorithm finds the shortest distance between the two nodes in a graph. It uses a stack data structure and looks at whether the adjacent nodes visited or not.

* The following is the source code for BFS 


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/q8.PNG)

* The following is the output


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-13/Documentation/o7.PNG)

### References
1.https://spark.apache.org/docs/latest/graphx-programming-guide.html

2.https://www.edureka.co/blog/spark-graphx/

3.https://databricks.com/blog/2016/03/03/introducing-graphframes.html




