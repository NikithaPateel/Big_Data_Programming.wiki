### Hadoop MapReduce and Hadoop Distributed File System (HDFS)

**Problem statement 1**

1.Counting the frequency of words in the given input with MapReduce algorithm
Code:
Mapper Class

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_2/output/word_mapper.JPG)

Reduce Class

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_2/output/word_Reducer.JPG)

Driver Class 

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_2/output/word_driver.JPG)

**Execution**

* Export program as a jar file
* Create text file for input 
* Use the below command to place it in hdfs
     hadoop dfs -put txtfile into hadoop
* Run the below command to execute the map reduce program.
    hadoop jar wordcount.jar wordcount.wordcount wordinput.txt /home/cloudera/Desktop/output.txt 
    hadoop fs -ls /user/cloudera/out
* check the output file using the command -
    hadoop fs -cat /user/cloudera/out/part-r-00000

**Output:**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_2/output/wordcount_exe.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_2/output/word_2.JPG)

### Problem statement 2:
Counting the frequency of odd number and even numbers in the given input with MapReduce algorithm? 3.Bonus points: Using use case 1 Count the frequency of characters in the given input with MapReduce algorithm?

**Code**
Mapper Class

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_2/output/even_mapper.JPG)

Reduce Class

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_2/output/even_reducer.JPG)

Driver Class 

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_2/output/even_driver.JPG)

**Input File:**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_2/output/evenodd_input.JPG)

**Execution**

* Export program as a jar file
* Create text file for input 
* Use the below command to place it in hdfs
     hadoop dfs -put txtfile into hadoop
* Run the below command to execute the map reduce program.
    hadoop jar wordcount.jar wordcount.wordcount wordinput.txt /home/cloudera/Desktop/output.txt 
    hadoop fs -ls /user/cloudera/out
* check the output file using the command -
    hadoop fs -cat /user/cloudera/out/part-r-00000

**Output:**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_2/output/even_odd_output.JPG)

Features: Tools: eclipse,cloudera

**References:**
* https://www.youtube.com/watch?v=Cz9TaunsRPQ
* https://gist.github.com/kzk/712029/9d0833aac03b23ec226e034d98f5871d9580724edfs
