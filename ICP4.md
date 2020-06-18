# Welcome to BPD ICP4 wiki!!!

## Using HIVEQL to analyze the Data:

## Petrol Dataset:

### 1) Creating Tables:
       
        create table petroldata (distributer_id STRING, distributer_name STRING, amt_IN STRING, amt_OUT STRING, vol_IN INT, vol_OUT INT,year INT) row format delimited fields terminated by ',' stored as textfile;

![1_1](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/1/1.png)
### 2) Load Data:

        load data local inpath '/home/cloudera/Desktop/BDP/ICP4/petrol.txt' into table petroldata;

![1_2](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/1/2.png)

### 3) List all distributors who have the difference between Vol-in & vol-out > 500, along with the year and the difference which they have in that year.

        select distributer_id,year,(vol_IN-vol_OUT) as difference from petroldata where (vol_IN-vol_OUT)>500;

![1_3](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/1/3.png)

        select distributer_id,year,(vol_IN-vol_OUT) as difference from petroldata where (vol_IN-vol_OUT)>500 order by distributer_id limit 20;

![1_4](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/1/4.png)

        select distributer_id,year,(vol_IN-vol_OUT) as difference from petroldata where (vol_IN-vol_OUT)>300 distribute by  distributer_id limit 20;

![1_10](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/1/10.png)

        select distributer_id,year,(vol_IN-vol_OUT) as difference from petroldata where (vol_IN-vol_OUT)>300 cluster by distributer_id limit 20;

![1_6](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/1/6.png)

![1_7](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/1/7.png)

        select distributer_id,year,(vol_IN-vol_OUT) as difference from petroldata where (vol_IN-vol_OUT)>300 sort by distributer_id limit 20;

![1_8](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/1/8.png)

![1_9](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/1/9.png)

## Olympic Dataset:

### 1) Creating Tables:

        create table olympicsdata (athelete STRING,age INT,country STRING,year STRING,closing STRING,sport STRING, gold INT, silver INT, bronze INT,total INT) row format delimited fields terminated by '\t' stored as textfile;

![2_1](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/2/1.png)

### 2) Load Data:

        load data local inpath '/home/cloudera/Desktop/BDP/ICP4/olympic_data.csv' into table olympicsdata;

![2_2](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/2/2.png)

### 3) Country got medals for shooting - Year wise:

        select country, year from olympicsdata where sport='Shooting' group by country, year order by year limit 10;

![2_3](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/2/3.png)

## Movie Dataset:

### 1) Creating Tables:
	
        Movie Table: create table movies(id int, title string,genre string) row format delimited fields terminated by ',' stored as textfile;

        Ratings Table: create table ratings (userId int, movieId int, rating int, timestamp string) row format delimited fields terminated by ',' stored as textfile;

        Users Table: create table users(userid int,gender string,id int,ratingsgiven int,zip string) row format delimited fields terminated by ',' stored as textfile;

![3_1](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/3/1.png)

### 2) Loading Data to Tables:

        load data local inpath '/home/cloudera/Desktop/BDP/ICP4/Movies/movies.csv' into table movies;

        load data local inpath '/home/cloudera/Desktop/BDP/ICP4/Movies/ratings.csv' into table ratings;
	
        load data local inpath '/home/cloudera/Desktop/BDP/ICP4/Movies/users.txt' into table users;

![3_2](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/3/2.png)

### 3) Selecting Movies with genre Action & Drama:
 
        select * from movies where genre like '%Action%' and genre like '%Drama%';

![3_3](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/3/3.png)

### 4) Selecting Ratings with a value equal to 5:

        select * from ratings where rating=5;

![3_4](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/3/4.png)

### 5) Top 11 average rated "Action" movies with descending order of rating:

        select m.id, m.title, avg(r.rating) as avg_rating from movies m join ratings r on (m.id=r.movieId) where m.genre like '%Action%' group by m.id, m.title order by avg_rating desc limit 11;

![3_5](https://github.com/chravi414/BDP/blob/master/ICP4/Screenshots/3/5.png)

