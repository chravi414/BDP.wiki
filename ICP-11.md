# Apache Spark Streaming

In this ICP we worked on Streaming the data using the Spark.For this we made use of Spark StreamingContext which is the starting point for the streaming.

## Task 1: Spark Streaming using Log File Generator:

For this task, we executed the provided source code where we create the 30 log files using some dummy text and then make use of streaming to get the word count in each file.

We need to execute the Log file generator and Streaming script to get the word count of each created new file.

![1](https://github.com/chravi414/BDP/blob/master/ICP11/Output/Screenshot%20(182).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP11/Output/Screenshot%20(183).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP11/Output/Screenshot%20(184).png)

## Task 2: Spark Streaming for TCP Socket: 

For this we made use of netcat to create a TCP socket and provide the data to the socket, and using Stream context we listen to the socket port and get the text and perform the word count operation.

![1](https://github.com/chravi414/BDP/blob/master/ICP11/Output/Screenshot%20(197).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP11/Output/Screenshot%20(198).png)

## Bonus: Spark Streaming for Character Frequency using TCP Socket

In this case, we group the mapper output based on the Length of word as key and word as value.In reduce phase we just append the words based on the length which is key in this case.

![1](https://github.com/chravi414/BDP/blob/master/ICP11/Output/Screenshot%20(199).png)

![1](https://github.com/chravi414/BDP/blob/master/ICP11/Output/Screenshot%20(200).png)

