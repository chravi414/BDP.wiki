# Spark Data Frame and SQL

In this ICP, we worked on reading data as Data frames in spark(PySpark) and executing different queries on the data frames using SPARK SQL.

We created a Spark Session by importing `the SparkSession library from pyspark and defined the App name, Configuration and created the  Spark context.

## Task 1: 

Using the spark context created, we read the input data file as data frame and executed different queries on the data like writing the entire dataframe to a separate file, removing the duplicate records.

      # Import the dataset and create data framesdirectly on import
      df = spark.read.csv("survey.csv", header=True)
      df.show(5)

      # Save data to file
      df.write.format("csv").option("header", "false").save("result")


      # Duplicate Records count and dropping
      print(df.dropDuplicates().count())

      df.groupBy(df.columns)\
           .count()\
           .where(fun.col('count') > 1)\
           .select(fun.sum('count'))\
           .show()

![1](https://github.com/chravi414/BDP/blob/master/ICP10/Images/Screenshot%20(159).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP10/Images/Screenshot%20(160).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP10/Images/Screenshot%20(161).png)

### Union of Dataframes:

We divided the given dataset into two different dataframes based on Gender and created them as temporary tables as Gender_Male and Gender_Female. Later we performed the union operation on those tables.

       df.createOrReplaceTempView("Survey")
       spark.sql("select * from Survey where Gender = 'Male' or Gender = 'M' or Gender='male'").createTempView("Gender_Male")
       spark.sql("select * from Survey where Gender = 'Female' or Gender = 'female'").createTempView("Gender_Female")
       spark.sql("select * from Gender_Male UNION select * from Gender_Female order by Country").show()

![1](https://github.com/chravi414/BDP/blob/master/ICP10/Images/Screenshot%20(162).png)

### Group By Treatment:

We executed the group by query on the Treatment column.

       # Group By Query on Treatment
       spark.sql("select treatment,count(*) as count from Survey group by treatment").show()


![1](https://github.com/chravi414/BDP/blob/master/ICP10/Images/Screenshot%20(163).png)

## Task 2:

### Join Query and Aggregation:

We performed the join query on the created temporary tables Gender Male and Gender Female based on Country value.

We calculated the Average of Ages and Count of people from each country in the dataset.

       spark.sql("select m.age,m.Country,m.Gender, m.treatment,f.Gender,f.treatment from Gender_Male m join Gender_Female f on m.Country = f.Country").show()
       spark.sql("select Country ,count(*) as COUNTRY_COUNT from Survey group by Country").show()

![1](https://github.com/chravi414/BDP/blob/master/ICP10/Images/Screenshot%20(164).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP10/Images/Screenshot%20(165).png)

### Fetch 13 Row in Dataset

In order to fetch the 13th row, first we created a temporary view for the top 13 rows by ordering the records with Timestamp and limiting the records to 13. Then we limited the records to 1 by sorting Timestamp in Descending order.

       spark.sql("select * from Survey ORDER BY Timestamp limit 13").createTempView("Top13")
       spark.sql("select * from Top13 order by Timestamp desc limit 1").show()

![1](https://github.com/chravi414/BDP/blob/master/ICP10/Images/Screenshot%20(166).png)


