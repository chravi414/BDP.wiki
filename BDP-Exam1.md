# BDP Project Based Exam 

**Name : Ravindra Reddy Chennapareddy**

**Student Id : 16296266**

**Team : 2**

**Class Id : 10**

## 1.HadoopMapReduce Algorithm:

Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop.

**Implementation Algorithm:

![1](https://github.com/chravi414/BDP/blob/master/Project/Images/Screenshot%20(60).png)

### Finding  Facebook  common  friends:

The input for the Mapper is provided as following:

**Current User -> Firends List**

    A -> B C D

    B -> A C D E

    C -> A B D E

    D -> A B C E

    E -> B C D

The input file was copied to the HDFS using the put command

      hdfs dfs -put /home/coludera/Desktop/Friendsinput Exam/

![2](https://github.com/chravi414/BDP/blob/master/Project/Images/2.png)

![3](https://github.com/chravi414/BDP/blob/master/Project/Images/3.png)

### Mapper Implementation:

We read each line into an string array. For each friend we convert the array into array list and loop the list and sort the keys so the friends are in order. Append the friends values to list and set the key, values as friends pair and their list .

![4](https://github.com/chravi414/BDP/blob/master/Project/Images/4.png)


**Mapper Output format:** The output of mapper will look as following

For map(A -> B C D) :

    (A B) -> C D

    (A C) -> B D
 
    (A D) -> B C

For map(B -> A C D E) : 

    (A B) -> C D E

    (B C) -> A D E

    (B D) -> A C E

    (B E) -> A C D


## Reducer Implementation:

The output of mapper is provided as input to Reducer and loop through the friends list and will find the common friends and append if friend already exists.

![5](https://github.com/chravi414/BDP/blob/master/Project/Images/5.png)

**Reducer Output**

    (A B) -> (C D)

    (A C) -> (B D)

    (A D) -> (B C)

    (B C) -> (A D E)

    (B D) -> (A C E)

    (B E) -> (C D)

Driver Class:

In this we define the configuration, job, Mapper & Reducer classes and  also the format of the input and output classes.

![6](https://github.com/chravi414/BDP/blob/master/Project/Images/6.png)

Finally we build the Jar file for the algorithm and execute it using the Hadoop jar command by passing the input & output file paths.

      hadoop jar /home/cloudera/MutualFriendsFInder.jar MutualFriendsfinder Exam/Friendsinput.txt Exam/MutualFriendsOutput

![7](https://github.com/chravi414/BDP/blob/master/Project/Images/7.png)

## Output 

![8](https://github.com/chravi414/BDP/blob/master/Project/Images/8.png)


## Remaining Part of Project 

Please find the contributions of other team members from these links

[Pranathi Nalluri - Class Id :5](https://github.com/Pranathi-07/BDP-ICP1/wiki/Exam1)

[Sowmya Reddy Katukuri - Class Id: 2](https://github.com/Pranathi-07/BDP-ICP1/wiki/Exam1)

[Anmisha Brahmadevara- Class Id: 14](https://github.com/Pranathi-07/BDP-ICP1/wiki/Exam1)


[Source Code Link](https://github.com/Pranathi-07/BDP-Exam)

## Part 4

### Idea of Project:

The basic idea of project is to implement the Hadoop Mapreduce algorithm for finding out the Mutual friends of Facebook, Analysis of youtube Dataset, Executing the HIVE & SOLR queries in the Zomato Dataset.

### Usage of Project:

By Implementing the Mapreduce algorithm on Facebbok friends, we can reduce the effort of calcluating it every time when a user visit the profile of another user.And we can analyze the data of youtube from which we can get the insights of Top categories and tap rated videos and using this analysis we can provide the recommendations.

### Part of Project I worked on:

I worked on implementing the Mapreduce algorithm for finding out the Mutual friends of Facebook.

One common processing request in facebook is the showing the count of Mutual friends when we visit someone's profile which will be a constant value and implementing it once and storing the result will reduce time to calculate everytime.

### Challenges Faced:

There are no much challenges faced during this implementation. One thing it took more time is implementing the mapper where we need to combine the current user with every friend in the list and remaining friends as the value.

### Integrations:

As we worked on the individual tasks of the project we didn't get the problem of integration.

