# Sqoop Transfers between Hive and Mysql
## Task1
**1. Opened an SQL shell, created a database named db2 and table named employees.**

`sudo service mysqld start`
`mysql -u root -pcloudera`
`show db;`
`create database db2;`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t1.PNG)

**2. Inserted records into the employees table using the below commands.**

`create table employees(name VARCHAR(100), salary FLOAT, id INT);`
`insert into employees values('Manaswini',23456, 1),('mike',2345,2),('jhon',3456,3);`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t2.PNG)

**3. Now, importing the Mysql table employees into the hive warehouse using sqoop import command,**

`sqoop import --connect jdbc:mysql://localhost/db2 --username root --password cloudera --table employees --m 1`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t3.PNG)

**4.checking the imported records using the below command.**

`hadoop fs -ls employees/`
`hadoop fs -cat employees/*`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t4.PNG)

**5. Now importing the Mysql table into the hive warehouse to a specific directory result2.**

`sqoop import --connect jdbc:mysql://localhost/db2 --username root --password cloudera --table employees --m 1 --target-dir result2`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t5.PNG)

**6. Checking the imported records using the below command**

`hadoop fs -cat result2/part-m-*`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t6.PNG)

**7.creating a new table named e in MySQL database.**

`create table e(name VARCHAR(100), salary FLOAT, id INT);`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t7.PNG)

**8.Now, using the sqoop export command exporting the table in the result2 directory of hive to the table e to the database db2 of Msql.**

`sqoop export --connect jdbc:mysql://localhost/db2 --username root --password cloudera--table e --export-dir result2/part-m-00000`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t8.PNG)

**9. checking the exported result in MySql.**

`select * from e;`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t9.PNG)

## Task2
**1. The file tables-schemas.hql will create a table in hive data warehouse and load the local data to the hive table.**

`hive -f tables-schemas.hql`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t10.PNG)

**2. created a table named emp1 in Mysql**

`create table emp1(name VARCHAR(100), salary FLOAT, id INT);`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t11.PNG)

**3. Now, using the sqoop export command exporting the table in the new directory of the hive to the table emp1 to the database db1 of Msql.**

`sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera--table emp1 --export-dir /user/hive/warehouse/new -m 1`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t12.PNG)

**4. Checking the exported records in SQL**

`select * from emp1;`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t13.PNG)

## Task3

**1. Creating a table stocks1 with the required columns and data types using the below command**

`create table stocks1(dt date, val1 float,val2 float, val3 float, val4 float, val5 bigint, val6 float) row format delimited fields terminated by ',' stored as textfile;`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t14.PNG)

**2.loading the stocks, CSV from local to the stocks1 table in the hive warehouse**

`load data local inpath '/home/cloudera/Downloads/stocks.csv' into table stocks1;`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t15.PNG)

**3. Created a new table named stocks1 in MYSQL.**

`create table stocks1(dt DATE,val1 FLOAT, val2 FLOAT, val3 FLOAT, val4 FLOAT,val5 BIGINT, val6 FLOAT);`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t16.PNG)

**4. Now, using the sqoop export command exporting the table in the stocks1 directory of the hive to the table stocks1 in the database db2 of Msql.**

`sqoop export --connect jdbc:mysql://localhost/db2 --username root --password cloudera --table stocks1 --export-dir /user/hive/warehouse/stocks1/stocks.csv -m 1`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t25.PNG)

**5.Checking the exported records in SQL**

`select * from stocks1 limit 10;`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t17.PNG)

**6.To analyze the statistics of stocks1 table.**

`analyze table stocks1 compute statistics;`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t18.PNG)


**Output:**


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t19.PNG)

**7. To count the same number of day, month or year from the stocks1 and ordering them their numbers.**

`select word,count(1) as count from (select explode(split(dt,'-')) as word from stocks1)w group by word order by word;`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t20.PNG)

**Output:**


![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t21.PNG)

**8. To observe the differences between stocks at the start of the day to the end of the day. If it is <2 that means it is the loss of share value on that particular day**


`select dt,(val4-val1) from stocks1 where val4-val1<2 limit 10;`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t22.PNG)

**9. To calculate the top 5 dates on which stocks have the highest prices.**

`select dt,val5 from stocks order by val5 DESC limit 5;`

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t23.PNG)

**output:**

![](https://github.com/manaswinivedula/Big-Data-Programming/blob/master/ICP-5/Documentation/t24.PNG)

### References
1. https://www.tutorialspoint.com/sqoop/index.htm
2. https://hortonworks.com/apache/sqoop/#section_1