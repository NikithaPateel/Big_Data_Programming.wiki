### Hadoop MapReduce and Hadoop Distributed File System (HDFS)

**Problem statement**

Matrix Multiplication in Map Reduce

Code:

**Mapper Class:**

To generate the key value pairs taking then input matrix using the indices of the matrix.

![]( https://github.com/NikithaPateel/Big_Data_Programming/blob/master/icp_3/Documentation/map_class.JPG)

**Reduce Class:**

The reducer performs the dot product of the key value pairs from the mapper class and gives the matrix multiplication result.

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/icp_3/Documentation/reduce_class.JPG)

**Driver Class** 

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/icp_3/Documentation/driver_class.JPG)

**Execution**

* Export program as a jar file
* Create text file for input 

   ![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/icp_3/Documentation/input.JPG)

* Use the below command to place it in hdfs

   ![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/icp_3/Documentation/place_in_hadoop.JPG)

* Run the below command to execute the map reduce program.

   ![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/icp_3/Documentation/execute_in_hadoop.JPG)

* check the output file using the command -
    hadoop fs -cat /user/cloudera/matrix_output/part-r-00000

**Output:**

https://github.com/NikithaPateel/Big_Data_Programming/blob/master/icp_3/Documentation/output.JPG

Features: Tools: eclipse,cloudera

**References:**
![](https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/)