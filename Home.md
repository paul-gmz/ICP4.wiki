# ICP4 - Hive
## Introduction
Hive is a data warehousing system to store structured data in HDFS. We are able to perform queries on the data using HiveSQL. In this in-class activity, we perform different queries using HiveSQL language. We have five different data sets that we load into Hive and perform various queries to get useful information out of the structured data.  

### Input
* petrol data set
`create database petroldb;
create table petroldb.petrol(distributor_id string, distributor_name string, amt_IN string,  amy_OUT string, vol_IN int, vol_OUT int, year int) row format delimited fields terminated by ',' stored as textfile;
create table petroldb.petrol(distributor_id string, distributor_name string, amt_IN string,  amy_OUT string, vol_IN int, vol_OUT int, year int) row format delimited fields terminated by ',' stored as textfile;
load data local inpath '/home/cloudera/Documents/Inclass/ICP4/petrol.txt' into table petroldb.petrol;
select distributor_id, year, vol_in - vol_out from petroldb.petrol where (vol_in - vol_out)>500;`

## Output
## Limitation/Issues
## References