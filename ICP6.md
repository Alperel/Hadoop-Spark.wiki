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

### Books Dataset

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/11.png)

### Query 1) Search using the operator "AND"

To print book name, author name, genre, and price of fantasy books written by George R. R. Martin in ascending order from the first 5 records.

**Output Type: json**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/24.png)

**Output Type: Csv**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/25.png)

### Query 2) Range Search

To select the book name, price, and author where the books is priced between 5$ and 7$.

**Output Type: json**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/26.png)

**Output Type: Csv**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/27.png)

### Query 3) Boost Search

Giving a specific phrase a higher relevance is called boosting.
Select books from top 10 records where series contains "Chronicles".

**Output Type: json**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/28.png)

**Output Type: Csv**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/29.png)

### Query 4) Fuzzy Search

Fuzzy query matches terms "close" to a specified base term. You specify an allowed maximum edit distance, and any terms within that edit distance from the base term are matched.

**Test with an irrelevant word**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/30.png)

**Trying to find the name "George"**

**Output Type: json**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/31.png)

**Output Type: Csv**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/32.png)

### Query 5) Proximity Search

A proximity search looks for documents where two or more separately matching term occurrences are within a specified distance

**Test with a narrow scope**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/33.png)

**Range: 10 words**

**Output Type: json**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/34.png)

**Output Type: Csv**

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP6/35.png)




### References

1.[http://blog.mikemccandless.com/2011/03/lucenes-fuzzyquery-is-100-times-faster.html](http://blog.mikemccandless.com/2011/03/lucenes-fuzzyquery-is-100-times-faster.html)

2.[https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html](https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html)

3.[http://www.lucenetutorial.com/lucene-vs-solr.html](http://www.lucenetutorial.com/lucene-vs-solr.html)

4.[https://lucene.apache.org/solr/](https://lucene.apache.org/solr/)














