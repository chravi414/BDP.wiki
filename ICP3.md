# Matrix Multiplication Using Hadoop Map Reduce

We represent matrix M as a relation M(I,J,V), with tuples (i,j,m_{ij}), and matrix N as a relation N(J,K,W), with tuples (j,k,n_{jk}).

As input data files, we store matrix M and N on HDFS in following format:
![Input-M](https://github.com/chravi414/BDP/blob/master/ICP3/images/M.png)

![input-N](https://github.com/chravi414/BDP/blob/master/ICP3/images/N.png)

We write Map and Reduce functions to process input files.
Map function will produce key,value pairs from the input data as below. 
![Mapper Code](https://github.com/chravi414/BDP/blob/master/ICP3/images/Mapper.png)

Reduce function uses the output of the Map function and performs the calculations and produces key,value pairs as shown below.
![Reducer](https://github.com/chravi414/BDP/blob/master/ICP3/images/Reducer.png)

### Output:

![Output](https://github.com/chravi414/BDP/blob/master/ICP3/images/output.png)
