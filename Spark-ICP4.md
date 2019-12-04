## Using Log File Generator, Create Spark Streaming 

### a. Log File Generator

#### Step 1) Import the Needed Files 

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/1.png)

#### Step 2) Create log files out of "lorem.txt" and write them within logs folder
 
![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/2.png)

#### Step 3) Below is the output of logs folder

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/3.png)

###  b. Creating the Spark Streaming from Log Files

#### Step 1) Import the Needed Libraries

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/5.png)

#### Step 2) Create Spark Streaming Context and Spark Context

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/6.png)

#### Step 3) Read the log files inside "logs" folder to spark streaming context

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/7.png)

#### Step 4) Split each line by space and map them as (x,1). Then, reduce all the map and keys by adding
 
![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/8.png)

#### Step 5) Print the reduced data

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/9.png)

#### Step 6) Below is the output

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/10.png)

## Spark Streaming for TCP Socket

### a. Creating TCP Streaming

#### Step 1) Importing needed libraries

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/11.png)

#### Step 2) Setting up the TCP connection on port number "5555"

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/12.png)

#### Step 3) Read "lorem.txt" and send the read data to TCP connection

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/13.png)

### b. Creating TCP Streaming

#### Step 1) Import needed libraries

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/14.png)

#### Step 2) Create spark context and spark streaming context. Listen to port number "5555".

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/15.png)

#### Step 3) Split words by space, map to (x,1), reduce by key, take the lengths and lastly group by key

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/16.png)

### Bonus: Spark Streaming for Character Frequency using TCP Socket

#### Step 1) Import needed libraries

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/17.png)

#### Step 2) Create spark context and spark streaming context

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/18.png)

#### Step 3) Read the log files from the "logs" folder to spark streaming context.

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/19.png)

#### Step 4) Split words by space, take the lengths and lastly group by key

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/20.png)

#### Step 5) Print the reduced data

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/21.png)

#### Step 6) Below is the output

![](https://github.com/Alperel/Hadoop-Spark/blob/master/Spark%20ICP-4/22.png)




