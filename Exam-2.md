# CSEE5590/CS490: Big Data Programming 

## Project-based Exam #2

**Name : Ravindra Reddy Chennapareddy**

**Student Id : 16296266**

**Team : 2**

**Class Id : 10**

## 1. Hadoop MapReduce Algorithm - Apache Spark

a) Implement MapReduce algorithm for finding Facebook common friends' problem and run the MapReduce job on Apache Spark. 

### Formatting Input

The input was given in the format of user and friend of the user separated by a space, we formatted the input to have the list of all friends of the user in the same line.

   **Input**

    A B
    A C
    A D
    B A
    B C
    B D
    B E
    C A
    C B
    C D
    C E
    D A
    D B
    D C
    D E
    E B
    E C
    E D    

**Formatted Input**

    ('A', ['B', 'C', 'D'])
    ('B', ['A', 'C', 'D', 'E'])
    ('C', ['A', 'B', 'D', 'E'])
    ('D', ['A', 'B', 'C', 'E'])
    ('E', ['B', 'C', 'D'])

![1](https://github.com/chravi414/BDP/blob/master/Exam2/Documentation/Task%201/Screenshot%20(259).png)

![1](https://github.com/chravi414/BDP/blob/master/Exam2/Documentation/Task%201/Screenshot%20(260).png)

![1](https://github.com/chravi414/BDP/blob/master/Exam2/Documentation/Task%201/Screenshot%20(262).png)

![1](https://github.com/chravi414/BDP/blob/master/Exam2/Documentation/Task%201/Screenshot%20(263).png)


### Mapper Phase

The each line of formatted input is provided as an argument to the mapper. 

For each friend in the list of user friends, we generate a key value pair with key as user and one of friend from the list of friends, and the value will be list of friends.

The key is sorted so that all the pairs of friends will be given to same reducer.

The output of mapper will look like below:

**Output of Mapper for (A -> B C D)**

    (A B) -> B C D
    (A C) -> B C D
    (A D) -> B C D

### Reducer Phase

The output of mapper will be given to the Reducer and in the reducer, we combine the values based on the key and then find the common values of those lists which gives us the common friends of the pair.

**Intermediate output of Reducer**

    (A B) -> (A C D E) (B C D)
    (A C) -> (A B D E) (B C D)
    (A D) -> (A B C E) (B C D)
    (B C) -> (A B D E) (A C D E)
    (B D) -> (A B C E) (A C D E)
    (B E) -> (A C D E) (B C D)
    (C D) -> (A B C E) (A B D E)
    (C E) -> (A B D E) (B C D)
    (D E) -> (A B C E) (B C D)

**Output of Reducer**

    (A B) -> (C D)
    (A C) -> (B D)
    (A D) -> (B C)
    (B C) -> (A D E)
    (B D) -> (A C E)
    (B E) -> (C D)
    (C D) -> (A B E)
    (C E) -> (B D)
    (D E) -> (B C)

![1](https://github.com/chravi414/BDP/blob/master/Exam2/Documentation/Task%201/Screenshot%20(261).png)

![1](https://github.com/chravi414/BDP/blob/master/Exam2/Documentation/Task%201/Screenshot%20(264).png)

### Source Code

![1](https://github.com/chravi414/BDP/blob/master/Exam2/Documentation/Task%201/Screenshot%20(310).png)

![1](https://github.com/chravi414/BDP/blob/master/Exam2/Documentation/Task%201/Screenshot%20(311).png)


## Remaining Part of Project 

Please find the contributions of other team members from these links

[Pranathi Nalluri - Class Id :5](https://github.com/Pranathi-07/BDP-ICP1/wiki/Exam2)

[Sowmya Reddy Katukuri - Class Id: 2](https://github.com/sowmyareddy14/BDP-EXAM-2/wiki/Exam-2)

[Anmisha Brahmadevara- Class Id: 14](https://github.com/anmisha25/bdpexam2/wiki)


[Source Code Link](https://github.com/chravi414/BDP/tree/master/Exam2)

## Part 5

### Idea of Project:

The basic idea of project is to implement the Hadoop Mapreduce algorithm for finding out the Mutual friends of Facebook using Spark, Executing different queries on the Spark Dataframes, Spark RDD's and Streaming the Twitter Data & finding the word count on the tweet data, Performing the algorithms like Page Rank on the given dataset.
 
### Usage of Project:

By Implementing the Mapreduce algorithm on Facebook friends, we can reduce the effort of calculating it every time when a user visit the profile of another user.

### Part of Project I worked on:

I worked on implementing the Mapreduce algorithm for finding out the Mutual friends of Facebook using the Spark.

One common processing request in facebook is the showing the count of Mutual friends when we visit someone's profile which will be a constant value and implementing it once and storing the result will reduce time to calculate everytime.

### Challenges Faced:

There are no much challenges faced during this implementation. One thing it took more time is implementing the mapper where we need to combine the current user with every friend in the list and remaining friends as the value.

### Integrations:

We didn't face the problems of integration as we worked on individual tasks.
