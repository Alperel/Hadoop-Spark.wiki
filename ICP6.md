## 1) Execute 5 Queries on Solr Using Film Dataset

[Films.csv dataset](https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv)

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/10.png)

### Query 1) Search using the operator "OR"

From top 750 records, print movie name, director and release date where genre is "bollywood" or "thriller" in ascending order by name.

**Output Type: json**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/12.png)

**Output Type: Csv**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/13.png)

### Query 2) Range Search

Select the movie name, director and release date which were released before 2006-11-30.

**Output Type: json**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/14.png)

**Output Type: Csv**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/15.png)

### Query 3) Boost Search

Giving a specific phrase a higher relevance is called boosting.
To select the movie name, director and release date from top 650 records where series contains "Lee".

**Output Type: json**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/16.png)

**Output Type: Csv**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/17.png)

### Query 4) Fuzzy Search

Fuzzy query matches terms "close" to a specified base term. You specify an allowed maximum edit distance, and any terms within that edit distance from the base term are matched.

**Test with an irrelevant word**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/18.png)

**Trying to find the name "Earnhardt"**

**Output Type: json**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/19.png)

**Output Type: Csv**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/20.png)

### Query 5) Proximity Search

A proximity search looks for documents where two or more separately matching term occurrences are within a specified distance

**Test with a narrow scope**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/21.png)

**Range: 10 words**

**Output Type: json**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/22.png)

**Output Type: Csv**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/23.png)

## 2) Execute 5 Queries on Solr Using Books Dataset:



### References

[http://blog.mikemccandless.com/2011/03/lucenes-fuzzyquery-is-100-times-faster.html](http://blog.mikemccandless.com/2011/03/lucenes-fuzzyquery-is-100-times-faster.html)

















