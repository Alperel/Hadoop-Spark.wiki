### 1. Using the Provided Data Set "Petrol", Perform Queries.

1) Get into HIVE, create a table named "petrol", specify variables and types. Then load the data with the provided data set.

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/2.PNG)

2) Executing Queries: In real life what is the total amount  of petrol in volume  sold by every distributor?

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/3.PNG)

3) Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?

SELECT distributer_id,vol_OUT FROM petrol order by vol_OUT desc limit 10;

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/4.PNG)

4) Find real life 10 distributor name who sold petrol in the least amount.

SELECT distributer_id,vol_OUT FROM petrol order by vol_OUT limit 10;

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/5.PNG)

5) List all distributors who have 400 as difference, along with the year and the difference which they have in that year.

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/6.PNG)

### 2. Using the Provided Data Set "Olympics", Perform Queries.

1) Get into HIVE, create a table named "olympic", specify variables and types. Then load the data with the provided data set.

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/11.PNG)

2) Using the dataset, list the total number of medals won by each country in swimming.

select country,SUM(total) from olympic where sport = “Swimming” GROUP BY country;

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/12.PNG)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/13.PNG)

3) Display real life number of medals India won year wise.

select year,SUM(total) from olympic where country = “India” GROUP BY year;

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/14.PNG)

4) Find the total number of medals each country won display the name along with total medals.

select country,SUM(total) from olympic GROUP BY country;

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/15.PNG)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/16.PNG)

5) Find the real life number of gold medals each country won.

select country,SUM(gold) from olympic GROUP BY country;

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/17.PNG)

6) Which country got medals for Shooting, year wise classification?

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/18.PNG)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/19.PNG)

### 3. Using the Provided Data Sets "Movies", "Ratings", and "Users", perform queries.

1. Create 3 tables called movies, ratings and users. Load the data into tables.

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/20.PNG)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/21.PNG)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/22.PNG)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/23.PNG)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/24.PNG)

2. For movies table: List all movies with genre of movie is “Action” and “Drama”

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/27.PNG)

3. For Ratings table: List movie ids of all movies with rating equal to 5.

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/28.PNG)

4. Find top 11 average rated "Action" movies with descending order of rating.

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/29.PNG)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/30.PNG)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/31.PNG)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/32.PNG)

### BONUS

List all the movies with its genre where the movie genre is Action or Drama and the average movie rating is in between 4.4 -4.9 and only the male users rate the movie.
select * from (select title,avg(rating) as average from movies,ratings,users where ratings.userId=users.user_id and users.gender='M' and movies.movieId=ratings.movieId and (genres like '%Action%' or genres like '%Drama%') group by title) as filtered where filtered.average between 4.4 AND 4.9 order by filtered.average desc;

![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/33.png)
![](https://github.com/Alperel/Hadoop-Spark/blob/master/ICP4/34.png)

### References

1. Hadoop 2009: http://www.slideshare.net/cloudera/hw09-hadoop-development-at-facebook-hive-and-hdfs

2. Facebook Data Team: http://www.slideshare.net/zshao/hive-data-warehousing-analytics-on-hadoop-presentation

3. Hive Examples: https://umkc.box.com/s/1dcugk08caqzitgqvrthiqe5n6sgznd5





