##Spark Graph Frames and Graph X

###Initial installations of libraries

* Initially downloaded the graph frame package using the spark-shell as shown below

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/s1.PNG)

* Then adding these libraries in build.sbt file

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/s2.PNG)

### Task1

**1.Import the dataset as a CSV file and create data frames directly on import and creating a graph out of the data frame created.**

* The following is the source code

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/q1.PNG)

* The following is the output of the data frames.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/o1.PNG)

**2.Concatenate chunks latitude and longitudes into list & converting them  into a single Data Frame.**

* The following is the source code

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/q2.PNG)

* The following is the output of the concatenated data frames
![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/o2.PNG)

**3.Remove duplicates from the data frames.**

* The following is the source code

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/q3.PNG)

**4. Naming the column names of the trip data frame**

* The following is the source code

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/q4.PNG)

**5.Displaying the Output Data Frame.**

* The following is the source code

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/q5.PNG)

* The following is the output of the removed duplicates, changed column names, and finally displaying them as output.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/o.3.4.5.PNG)

**6. Creating vertices, edges and finally using graph framework creating a graph g using the vertices, edges  **

* The following is the source code

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/q6.PNG)

* The following is the output of the vertices

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/o6.PNG) 

**7.Displaying some vertices from graph g.**

* The following is the source code
![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/q7.PNG)

* The following is the output of the vertices

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/o7.PNG)

**8.Displaying some edges from graph g.**

* The following is the source code

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/q8.PNG)

* The following is the output of the edges

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/o8.PNG)

**9. Displaying vertex in Degree from graph g.**

* The following is the source code

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/q9.PNG)

* The following is the output of the vertex in Degree

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/o9.PNG)

**10.Displaying vertex out-degree from graph g.**

* The following is the source code

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/q10.PNG)

* The following is the output of the edges

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/o10.PNG)

**11.Applying motif findings on graph g. That means finding the repetitive subgraph from the main graph. **

* The following is the source code
![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/q11.PNG)

* The following is the output of the motif findings.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/o11.PNG)

### Bonus
**1. Finding the Vertex degree**

* The following is the source code

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/q12.PNG)

* The following is the output of the vertex degree

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/o12.PNG)

**2. Finding the most common destinations in the dataset from location to location**

* The following is the source code

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/q13.PNG)

* The following is the output of the most common destinations

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/o13.PNG)

**3. Finding the station with the highest ratio of in degrees but fewest out degrees.**

* The following is the source code

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/q14.PNG)

* The following is the output of the station with the highest ratio in degrees.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/o14.PNG)

**4. Saving the graph to the output file.**

* The following is the source code

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/q15.PNG)

* The following are the generated output files for vertices and edges.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-12/Documentation/o15.PNG)

### References:
1. https://spark.apache.org/docs/latest/graphx-programming-guide.html
2. https://www.edureka.co/blog/spark-graphx/
3. https://graphframes.github.io/user-guide.html










