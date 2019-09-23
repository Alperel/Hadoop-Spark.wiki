## Creating a Map-Reduce Program to Perform Matrix Multiplication

### 1) Mapper

Map stage − The map or mapper’s job is to process the input data. Generally the input data is in the form of file or directory and is stored in the Hadoop file system (HDFS). The input file is passed to the mapper function line by line. The mapper processes the data and creates several small chunks of data.

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP3/1.png)

### 2) Reducer

Reduce stage − This stage is the combination of the Shuffle stage and the Reduce stage. The Reducer’s job is to process the data that comes from the mapper. After processing, it produces a new set of output, which will be stored in the HDFS.

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP3/2.png)

### 3) Job and Configuration Setup

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP3/3.png)

### 4) Run by Parameters

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP3/4.png)

### Output:

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP3/5.png)

### 5) Creating Jar File and Using HDFS

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP3/6.png)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP3/7.png)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP3/8.png)

### Output:

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP3/10.png)

### References

http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/CommandsManual.html




