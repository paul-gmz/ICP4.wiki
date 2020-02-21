# ICP4 - Hive
## Introduction
Hive is a data warehousing system to store structured data in HDFS. We are able to perform queries on the data using HiveSQL. In this in-class activity, we perform different queries using HiveSQL language. We have five different data sets that we load into Hive and perform various queries to get useful information out of the structured data.  

### Input
petrol data set
* `create database petroldb;` Creating petroldb database
* `create table petroldb.petrol(distributor_id string, distributor_name string, amt_IN string,  amy_OUT string, vol_IN int, vol_OUT int, year int) row format delimited fields terminated by ',' stored as textfile;` creating table petrol in petroldb databse with the above columns.
* `load data local inpath '/home/cloudera/Documents/Inclass/ICP4/petrol.txt' into table petroldb.petrol;` Loading data into the table
* `select distributor_id, year, vol_in - vol_out from petroldb.petrol where (vol_in - vol_out)>500;` performing query to get useful information. Here I am selecting distributor_id, year, (vol_in -vol_out) when that is greater than 500
![](https://github.com/paul-gmz/ICP4/blob/master/Documentation/2_1.PNG)

Olympic data set

* `create database olympicdb;` creating database olympicdb
* `create table olympicdb.olympic(athelete string, age int, country string, year string, closing string, sport string, gold int, silver int, bronze int, total int) row format delimited fields terminated by '\t' stored as textfile;` creating table olympic table in olympicdb with the above columns that have predefined datatypes.
* `load data local inpath '/home/cloudera/Documents/Inclass/ICP4/olympic_data.csv' into table olympicdc.olympic;` loading the data into olympic table.
* `select year, country, total from olympicdb.olympic where sport='Shooting' group by year, country, total;` Performing a query that selects year, country and total where sport equals shooting and groups by year, country and total.
![](https://github.com/paul-gmz/ICP4/blob/master/Documentation/1_1.PNG)
Movie, rating, user dataset

* `create database moviedb;` creating a database moviedb
* `create table moviedb.movie(movieId string, title string, genres array<string>) row format delimited fields terminated by ',' collection items terminated by '|';` creating a table movie in moviedb database with predefined datatypes. This table has a complex data type array of string.
* `load data local inpath '/home/cloudera/Documents/Inclass/ICP4/movies.csv' into table moviedb.movie;` Loads the data into the movie table.
![](https://github.com/paul-gmz/ICP4/blob/master/Documentation/3_1.PNG)

* `create database ratingdb;` creating a ratingdb database
* `create table ratingdb.rating(userId string, movieId string, rating double, timestamp int) row format delimited fields terminated by ',';` creating a table rating in ratingdb database with above schema.
* `load data local inpath '/home/cloudera/Documents/Inclass/ICP4/ratings.csv' into table ratingdb.rating;`
`select * from ratingdb.rating limit 5;` Loading the data into the table
![](https://github.com/paul-gmz/ICP4/blob/master/Documentation/3_2.PNG)

* `create database userdb;` creating userdb database
* `create table userdb.user(userId string, gender string, occupation string, zipCode string) row format delimited fields terminated by ',';` creating a table user in userdb database with the above schema
* `load data local inpath '/home/cloudera/Documents/Inclass/ICP4/users.txt' into table userdb.user;`
`select * from userdb.user limit 5;` loading the database into the table
![](https://github.com/paul-gmz/ICP4/blob/master/Documentation/3_3.PNG)

* `select title, genres from moviedb.movie where array_contains(genres, 'Action') and array_contains(genres, 'Drama');` Performing a query on movie table which gets the title and genres when genre column which contains array of genres includes 'Action' and 'Drama'.
![](https://github.com/paul-gmz/ICP4/blob/master/Documentation/3_4.PNG)
* `select movieId, rating from ratingdb.rating where rating == '5.0' limit 20;` getting movieId and rating from rating table where rating is equals to 5.0
![](https://github.com/paul-gmz/ICP4/blob/master/Documentation/3_5.PNG)
* `select m.title, m.genres, r.rating from moviedb.movie as m join ratingdb.rating as r on m.movieId = r.movieId where array_contains(genres, 'Action') and r.rating > 3.5 order by r.rating desc limit 20;` Here I am joining movie and rating table and getting title, genres, rating where genres contains action and rating is greater than 3.5.
![](https://github.com/paul-gmz/ICP4/blob/master/Documentation/3_6.PNG)
Bonus question 
* `select m.title, m.genres, r.rating, u.gender from moviedb.movie as m join ratingdb.rating as r on m.movieId = r.movieId join userdb.user as u on r.userId= u.userId where (array_contains(m.genres, "Action") and array_contains(m.genres, "Drama")) and (r.rating > 4.4 and r.rating < 4.9) and u.gender = 'M';` Here I am joining movie, rating, user table. Selecting title, genres, rating, gender when genres contains action and drama and rating is in between 4.4 and 4.9 and gender is male. 
![](https://github.com/paul-gmz/ICP4/blob/master/Documentation/bonus_1.PNG)



## Output
* petrol output
![](https://github.com/paul-gmz/ICP4/blob/master/Documentation/2_2.PNG)
* Olympic output
![](https://github.com/paul-gmz/ICP4/blob/master/Documentation/1_2.PNG)
* #3 query output
![](https://github.com/paul-gmz/ICP4/blob/master/Documentation/3_7.PNG)
* Bonus output
![](https://github.com/paul-gmz/ICP4/blob/master/Documentation/bonus_2.PNG)
## Limitation/Issues
I was facing issues with loading the complex datatypes, but after looking at complex datatypes I was able to do it.
## References
https://acadgild.com/blog/hive-complex-data-types-with-examples