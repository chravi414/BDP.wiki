# Spark Programming

In this ICP we worked on implementing WordCount and Secondary Sorting using Spark.

## Task 1: WordCount using Spark

For this task we implemented normal wordcount by passing the data in a textfile and reading it using the Sparkcontext , applied few transformations like FlatMap and Map. Then we used the ReduceByKey action and printed the count of each word in the text.

![1](https://github.com/chravi414/BDP/blob/master/ICP8/Images/Screenshot%20(123).png)

We also applied other transformations to get the count of word that start with 's' using the FlatMap and Filter combination. Later we used the Reducer to get the count of each word that start with 's'.

![1](https://github.com/chravi414/BDP/blob/master/ICP8/Images/Screenshot%20(124).png)

### Input:

![1](https://github.com/chravi414/BDP/blob/master/ICP8/Images/Screenshot%20(127).png)


### Output:

![1](https://github.com/chravi414/BDP/blob/master/ICP8/Images/Screenshot%20(125).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP8/Images/Screenshot%20(126).png)

## Task 2: Secondary Sorting using Spark

We considered a data file which consists of 'First Name' and 'Last Name'. We sorted the data based on both fields using the secondary sorting in Spark.

![1](https://github.com/chravi414/BDP/blob/master/ICP8/Images/Screenshot%20(128).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP8/Images/Screenshot%20(129).png)


### Input:

![1](https://github.com/chravi414/BDP/blob/master/ICP8/Images/Screenshot%20(136).png)

### Output:

### Mapper Output

![1](https://github.com/chravi414/BDP/blob/master/ICP8/Images/Screenshot%20(130).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP8/Images/Screenshot%20(131).png)

### Grouping Output

![1](https://github.com/chravi414/BDP/blob/master/ICP8/Images/Screenshot%20(132).png)

### Reducer Output

![1](https://github.com/chravi414/BDP/blob/master/ICP8/Images/Screenshot%20(133).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP8/Images/Screenshot%20(134).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP8/Images/Screenshot%20(135).png)