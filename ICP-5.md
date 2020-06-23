### SQOOP
## 1) Importing and Exporting Data to/from Mysql from/to Hadoop:

### Staring Mysql shell, Creating table and Inserting values

     sudo service mysqld start
     mysql -u root - pcloudera
     create database icp5
     use icp5
     create table employees(empId INT NOT NULL AUTO_INCREMENT, emp_name varchar(100), emp_sal INT PRINARY KEY (empId));
     Insert into employees(1, “Ravi”, 10000), (2, “Ajay”, 20000)

![1_1](https://github.com/chravi414/BDP/blob/master/ICP5/Images/1/1.png)
![1_2](https://github.com/chravi414/BDP/blob/master/ICP5/Images/1/2.png)
![1_3](https://github.com/chravi414/BDP/blob/master/ICP5/Images/1/3.png)

### Importing data from Mysql to Hadoop

    sqoop import --connect jdbc:mysql://localhost/icp5 --username root --password cloudera --table employees --m 1;
    
    sqoop import --connect jdbc:mysql://localhost/icp5 --username root --password cloudera --table employees –m 1 --target-dir queryResult;

![1_4](https://github.com/chravi414/BDP/blob/master/ICP5/Images/1/5.png)
![1_5](https://github.com/chravi414/BDP/blob/master/ICP5/Images/1/6.png)
![1_6](https://github.com/chravi414/BDP/blob/master/ICP5/Images/1/7.png)
![1_7](https://github.com/chravi414/BDP/blob/master/ICP5/Images/1/8.png)

### Importing Data to Mysql from Hadoop

    create table persons(id int NOT NULL AUTO_INCREMENT, name varchar(100), salary INT, primary key (id));

    sqoop export --connect jdbc:mysql://localhost/icp5 --username root --password cloudera --table persons --export-dir queryResult/part-m-00000


![1_8](https://github.com/chravi414/BDP/blob/master/ICP5/Images/1/9.png)
![1_9](https://github.com/chravi414/BDP/blob/master/ICP5/Images/1/10.png)

## Importing and Exporting from/to Hive

### Creating table in Hive and Loading Data

    create table emp(empId INT, emp_name STRING) row format delimited fields terminated by ‘,’ lines terminated by ‘\n’ stored as textfile;
    load data inpath ‘employees’ into table emp;

![2_1](https://github.com/chravi414/BDP/blob/master/ICP5/Images/2/2.png)

![2_2](https://github.com/chravi414/BDP/blob/master/ICP5/Images/2/3.png)

### Exporting Data from Hive to MySql
    
    create table emp_hive (id INT NOT NULL AUTO_INCREMENT, name VARCHAR(100), primary key(id));

    sqoop export –connect jdbc:mysql://localhost/icp5 --username root --password cloudera –table emp_hive --export-dir /user/hive/warehouse/emp/ -m 1

![2_3](https://github.com/chravi414/BDP/blob/master/ICP5/Images/2/4.png)

![2_4](https://github.com/chravi414/BDP/blob/master/ICP5/Images/2/5.png)

![2_5](https://github.com/chravi414/BDP/blob/master/ICP5/Images/2/6.png)

### Import Data from Mysql to Hive

    create table companies (id INT NOT NULL AUTO_INCREMENT, name VARCHAR(100), place VARCHAR(100), primary key(id));

    insert into companies (1, “Google”, “USA”), (1, “Facebook”, “USA”), (1, “Amazon”, “USA”)

    sqoop import --connect jdbc:mysql://localhost/icp5 --username root --password cloudera --table comapnies --target-dir /companies --hive-import --create-hive-table --hive-table default.CompaniesHive -m 1

![2_6](https://github.com/chravi414/BDP/blob/master/ICP5/Images/2/7.png)

![2_7](https://github.com/chravi414/BDP/blob/master/ICP5/Images/2/8.png)

![2_8](https://github.com/chravi414/BDP/blob/master/ICP5/Images/2/9.png)


## Queries on Hive

### Creating hive table and loading data

    create table dividends(date DATETIME, dividend float) row format delimited fields terminated by ‘,’ lines terminated by ‘\n’ stored as textfile;
    
    load data local inpath ‘/home/cloudera/Downloads/dividends.csv’ into table dividends;

![3_1](https://github.com/chravi414/BDP/blob/master/ICP5/Images/3/1.png)

### Exporting the data from Hive to MySql

    create table dividends (date DATETIME, dividend float);

    sqoop export –connect jdbc:mysql://localhost/icp5 --username root --password cloudera –table dividends --export-dir /user/hive/warehouse/dividends -m 1

![3_2](https://github.com/chravi414/BDP/blob/master/ICP5/Images/3/2.png)

![3_3](https://github.com/chravi414/BDP/blob/master/ICP5/Images/3/3.png)

### Queries performed on Dataset

1) Analyze the statistics of table

    analyze table dividends compute statistics;

![3_4](https://github.com/chravi414/BDP/blob/master/ICP5/Images/3/4.png)

2) Get Count of Dividends in each month

    select date_format(date, “MMM”), count(*) from dividends group by date_format(date, “MMM”);

![3_5](https://github.com/chravi414/BDP/blob/master/ICP5/Images/3/5.png)

3) Get count of dividends in each month with dividend less than 0.01

    select date_format(date, “MMM”), count(*) from dividends where dividend <=0.01 group by date_format(date, “MMM”);

![3_6](https://github.com/chravi414/BDP/blob/master/ICP5/Images/3/6.png)
  
