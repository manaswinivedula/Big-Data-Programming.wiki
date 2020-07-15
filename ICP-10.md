### Updated dependencies
* These are the updated dependencies in the build.sbt file

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/b.PNG)

### Input file

The following is the input file that has been used for this ICP

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/i1.PNG)

### Task 1

1. Importing the dataset and create a data frame directly on import and displaying the 20 rows.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/q1.PNG)


The following is the output 


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/o1.PNG)


2. Saving the data into the directory output

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/q2.PNG)



The following is the output


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/o2.PNG)


3. Displaying the duplicate records. Initially checking the count of total records and distinct records and finally displaying the duplicate records if exists

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/q3.PNG)

The following is the output for the above query


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/o3.PNG)


4.divided the benefits column into two separate columns and then performing union on those columns and performing order by operation based on country column.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/q4.PNG)


The following is the output of the above query


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/o4.PNG)



5. performing group operation on the column treatment.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/q5.PNG)



The following is the output of the above query


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/o5.PNG)


### Task 2

1. Performing inner join operation on two columns according to their age.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/q6.PNG)



The following is the output of the above query.


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/o6.PNG)



1.1. Performing order by on country according to the age

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/q7.PNG)



The following is the output


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/o7.PNG)



1.2 performing the count on the column countries

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/q8.PNG)

The following is the output


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/o8.PNG)



1.3 performing the average age for each country

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/q9.PNG)



The following is the output


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/o9.PNG)



2. Displaying the 13th row in the dataset

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/q10.PNG)


The following is the output


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/o10.PNG)


### Bonus

1. Parsing the file with the help of "," operator using ParseLine method and displaying the output

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/q11.PNG)



The following is the output


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/o11.PNG)



2. Performing the label encoding on the column gender.

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/q12.PNG)


The following is the output


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/o12.PNG)



3. Performing correlation  on the age and label encoded gender column

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/q13.PNG)

The following is the output


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/o13.PNG)


4. Performing covariance  on the age and label encoded gender column

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/q14.PNG)


The following is the output

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-10/Documentation/o14.PNG)



### References:

1. http://spark.apache.org/docs/latest/sql-programming-guide.html

2.http://spark.apache.org/docs/1.6.3/api/java/org/apache/spark/sql/DataFrameStatFunctions.html

3.https://spark.apache.org/docs/0.9.1/scala-programming-guide.html




