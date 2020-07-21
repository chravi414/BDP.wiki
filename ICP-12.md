# Graph Frames and GraphX

In this ICP, we worked on implementing Graph Frames and GraphX using Spark.

## Part 1: GraphFrames in Pyspark

### 1. Creating Graph

We imported the dataset as a csv file and created the data frame and modified few parts of the data and then created vertices, edges using the data.

Finally we created the Graph using those vertices and edges.

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(232).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(233).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(234).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(235).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(236).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(237).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(238).png)

### 2. Concatenate chunks into list & convert to DataFrame

The lat and long columns in the data are concatened and converted to dataframe using the lit method.

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(240).png)

### 3. Remove Duplicates

We removed the duplicates using the method dropDuplicates method and however the data doesn't have any duplicates.

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(238).png)

### 4. Naming the columns

We made use of withColumnRenamed method which takes two arguments existing name and new name that we want to change.

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(242).png)

### 5.Output the Dataframe

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(242).png)

### Vertex in-Degree & Out-Degree

We can get the count of incoming and outgoing edges of the Vertex using inDegree, outDegree methods.

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(238).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(239).png)


### Motif Findings

We can find the structural pattern of the graph using the Motif findings.We found the pattern which have the edges in Bi-directional i.e from a to b , b to a.

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(243).png)

### Stateful Query

We found the edges that have the duration greater than 500 between the Source and Destination stations.

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(244).png)

### SubGraph

We Create a new graph by applying some filters on vertices and edges like stations that have dockcount of > 25 and trips that have duration of > 500.

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(245).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(246).png)

## Bonus Part

### 1. Vertex Degree

We can use the method degrees on graph to get the overall degrees i.e both incoming and out going edges.

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(247).png)

### 2. Most Common Destination

We calculated the count of source and destination nodes by grouping and sorted the results in descending order to get the most common destination.

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(248).png)

### 3. Degree Ratio

We joined both InDegree and OutDegree values and measured the ratio and sorted in descending order to get the station with highest in Degree but lowest out Degree

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(249).png)

### 4. Saving Graphs

Finally we saved the created graph into file.

![1](https://github.com/chravi414/BDP/blob/master/ICP12/Output/Screenshot%20(250).png)

