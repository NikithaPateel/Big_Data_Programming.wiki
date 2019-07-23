**Problem Statement 1 - Hadoop MapReduce Algorithm**

**Mapper:**

Split the input file line by line
Split the line by ‘ ’ format. The left side of the split gives the user name and the right side gives all the friends.
The right split can be further split by space to get a list of friends.
For each friend f, store the key as sorted (user, f)
The mapper program will output (key, value) where value is the original list of friends from the right split.

**Reducer:**

Using Intersection function, find (key, value) where value is the common friends

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task1/code.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task1/output.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/1/MAP_REDUCE_DIAGRAM.JPG)

**Problem Statement 2 - Spark Data Frames**

Dataset - Fifa World cup

**Create  a  Spark  DataFrame**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/createdf.JPG)

**Performing queries**

1.Total football worldcups

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/q1.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/o1.JPG)

2.Countries winning world cups in desc order

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/q2.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/o2.JPG)

3.Year when hosting country won world cup final

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/q3.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/o3.JPG)

4.Average goals scored per match by year

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/q4.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/o4.JPG)

5.Match with highest attendance

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/q5.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/o5.JPG)

6.Match with most number of goals

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/q6.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/o6.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/q7.JPG)

7.Country with most final wins

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/o7.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/q8.JPG)

8.All participating countries in world cup

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/o8.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/q9.JPG)

9.Top 5 cities with most number of matches

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/o9.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/q10.JPG)

10.Top 5 interesting final matches

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/o10.JPG)

**Performing queries in Spark RDD’s and Spark Data Frames**

1.count no. of world cups

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/r1.JPG)


2.countries winning in world cup final

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/o11.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/r2.JPG)

3.countries playes in world cup final but never won

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/o12.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/r3.JPG)

4.Hosting cities

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/o13.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/r4.JPG)

5.Number of times brazil won

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/o14.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/r5.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task2/o15.JPG)

DataFrames provide a more user-friendly API than RDDs.

**Problem Statement 3 - Spark Streaming**

* streaming Twitter data using Spark package Twitter.utils, which contains all the built-in functions to stream data from Twitter
* set the Spark streaming context
* ConfigurationBuilder class to take the keys for Twitter authentication
* Authorizing and then spark streaming using TwitterUtils.createStream class which takes auth details
* Sreaming application will store data in variable tweets.
* Then performing the word count on collected tweets.

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task3/twitter_code.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/bdp/mod2_lab2/screenshots/task3/twitter.JPG)







