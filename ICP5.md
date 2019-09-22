## 1. Using Sqoop to Import and Export MySQL Tables to HDFS.

1) See the databases that are already in MySQL.
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP5/1.PNG)

2) Create a new database "db1", set it as your current, and create a new table "my_table". Insert values to the table. Print table to check if the values are inserted.
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP5/2.PNG)

3) Now, we have the table in MySQL and we have to push it to the HDFS using sqoop:
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP5/3.PNG)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP5/4.PNG)

4) Create "my_table2" in MySQL and export data from HDFS to that table using sqoop. Check if the data was transferred successfully.
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP5/5.PNG)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP5/6.PNG)

### 2. Create Hive Tables, Import and Export Tables to Relational Databases Using Sqoop

1) Create table "my_stocks" on Hive and load the provided "stocks" data set. Verify that it was loaded correct.
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP5/7.PNG)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP5/8.PNG)

2) Check the Hive warehouse to verify the table.
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP5/9.PNG)

3) Create a table in MySQL, export the data from Hive into that table and check if the transfer was successful. 
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP5/10.PNG)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP5/11.PNG)

### 3. Perform three queries from database.

1)Perform Statistics. Select the entries on "2010-02-08" where the first value is greater than 15. 
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP5/12.PNG)

2)Find the sum of the first values where val1 is greater than 10 on a specified time period.
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP5/13.PNG)

3)Show all the values on a specific time interval.
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP5/14.PNG)
