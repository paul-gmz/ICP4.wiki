# ICP4 - Hive
## Introduction
Hive is a data warehousing system to store structured data in HDFS. We are able to perform queries on the data using HiveSQL. In this in-class activity, we perform different queries using HiveSQL language. We have five different data sets that we load into Hive and perform various queries to get useful information out of the structured data.  

### Input
petrol data set
* `create database petroldb;` Creating petroldb database
* `create table petroldb.petrol(distributor_id string, distributor_name string, amt_IN string,  amy_OUT string, vol_IN int, vol_OUT int, year int) row format delimited fields terminated by ',' stored as textfile;` creating table petrol in petroldb databse with the above columns.
* `load data local inpath '/home/cloudera/Documents/Inclass/ICP4/petrol.txt' into table petroldb.petrol;` Loading data into the table
* `select distributor_id, year, vol_in - vol_out from petroldb.petrol where (vol_in - vol_out)>500;` performing query to get useful information. Here I am selecting distributor_id, year, (vol_in -vol_out) when that is greater than 500

Olympic data set

* `create database olympicdb;` creating database olympicdb
* `create table olympicdb.olympic(athelete string, age int, country string, year string, closing string, sport string, gold int, silver int, bronze int, total int) row format delimited fields terminated by '\t' stored as textfile;` creating table olympic table in olympicdb with the above columns that have predefined datatypes.
* `load data local inpath '/home/cloudera/Documents/Inclass/ICP4/olympic_data.csv' into table olympicdc.olympic;` loading the data into olympic table.
* `select year, country, total from olympicdb.olympic where sport='Shooting' group by year, country, total;` Performing a query that selects year, country and total where sport equals shooting and groups by year, country and total.

## Output
## Limitation/Issues
## References