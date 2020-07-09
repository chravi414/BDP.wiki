# Apache Spark II

In this ICP we worked on analyzing the KMeans clustering algorithm and implementing the Merge Sort, Depth First Search algorithms using Spark.

## Task 1: KMeans Clustering

Initially we generated the Random Data using the Dense Vectors provided by the Breeze which is a numerical library of Spark. From the data generated, we choosen the initial centers for all the clusters.

![1](https://github.com/chravi414/BDP/blob/master/ICP9/Images/Screenshot%20(137).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP9/Images/Screenshot%20(138).png)

Once the initial centers are choosen, we find the closet cluster that each point in the data belongs to and then we calculate the distance for each point from all the centers and remap the clusters based on the distance and repeat the same procedure until the centers are not changed.

![1](https://github.com/chravi414/BDP/blob/master/ICP9/Images/Screenshot%20(139).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP9/Images/Screenshot%20(140).png)

### Output

![1](https://github.com/chravi414/BDP/blob/master/ICP9/Images/Screenshot%20(141).png)

## Task 2: Merge Sorting using Spark

### A. Using SortByKey

We implemented the Merge sort using the inbuilt sort by key method.For this we mapped the numbers in list and then we can get the result with sorted by key using the SortByKey method.

![1](https://github.com/chravi414/BDP/blob/master/ICP9/Images/Screenshot%20(143).png)

Then we can get the keys alone using the keys.collect method on the result data.

![1](https://github.com/chravi414/BDP/blob/master/ICP9/Images/Screenshot%20(144).png)

### B. User Defined Function

We defined the Mergesort method which divides the given list into two halves until the list size becomes 1 and then we perform merge operation in which we sort the values and joins all the lists.

![1](https://github.com/chravi414/BDP/blob/master/ICP9/Images/Screenshot%20(145).png)

### Output

![1](https://github.com/chravi414/BDP/blob/master/ICP9/Images/Screenshot%20(146).png)

### Task 3: Depth First Search using Spark

We defined a Graph using the Map with vertex and its link nodes as list. A method DFS is defined which takes the starting node , Graph as arguments and executes the inner method recursively until all the vertices are traversed.

![1](https://github.com/chravi414/BDP/blob/master/ICP9/Images/Screenshot%20(147).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP9/Images/Screenshot%20(148).png)

### Output:

![1](https://github.com/chravi414/BDP/blob/master/ICP9/Images/Screenshot%20(149).png)
