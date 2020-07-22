# Graph Frames in Pyspark/ Scala

In this ICP we worked on the standard different algorithms of the Graphframes like BFS, LPA, PageRank, Triangle Count and Shortest Paths.

## Graph Creation

We imported all the required libraries from pyspark, added the Graphframes package as environment variable and created a spark session and imported the datasets.

![1](https://github.com/chravi414/BDP/blob/master/ICP13/Output/Screenshot%20(265).png)

The datasets look like below

![1](https://github.com/chravi414/BDP/blob/master/ICP13/Output/Screenshot%20(266).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP13/Output/Screenshot%20(267).png)

Later we created vertices and edges using the data imported and form which we built a Graph.

![1](https://github.com/chravi414/BDP/blob/master/ICP13/Output/Screenshot%20(268).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP13/Output/Screenshot%20(269).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP13/Output/Screenshot%20(270).png)

## Triangle Count

We computed the triangle count for all the vertices

![1](https://github.com/chravi414/BDP/blob/master/ICP13/Output/Screenshot%20(271).png)

## Shortest Path w.r.t Landmarks

We calculated the shortest path from all the vertices to the landmarks "San Jose City Hall" and "St James Park".

![1](https://github.com/chravi414/BDP/blob/master/ICP13/Output/Screenshot%20(272).png)

## PageRanks

We measured the pageranks for all the vertices by passing the resetPropability as 0.15 and tolerance as 0.01.

![1](https://github.com/chravi414/BDP/blob/master/ICP13/Output/Screenshot%20(273).png)

## Saving the Graphs

We saved the vertices and edges of the graph into separate files

![1](https://github.com/chravi414/BDP/blob/master/ICP13/Output/Screenshot%20(274).png)

## Bonus Part

## Label Propgation

![1](https://github.com/chravi414/BDP/blob/master/ICP13/Output/Screenshot%20(275).png)

## Binary first Search

![1](https://github.com/chravi414/BDP/blob/master/ICP13/Output/Screenshot%20(276).png)


