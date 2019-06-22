**Introduction -**
* This lab assignment deals with understanding the concepts of hadoop - map reduce and also implementing a map reduce algorithm to find the mutual friends concept.
* Implementing map reduce algorithm to find the total number of occurrences of term in documents
* Creating Hive table and performing queries on Super Heroes data set.
* Creating Solr collection and performing queries.

**1.Implement MapReduce algorithm for finding Facebook common friends and run the MapReduce job on Apache Hadoop**

**Approach:**

**mappers:** The map task reads the input file, gets the input key/value pairs, passes the pairs to the user-defined map function, and generates the intermediate key/value pairs.

A : B C D
 map =>
(A, B) => B C D
(A, C) => B C D
(A, D) => B C D

**Reducer:** The reducers would iterate all the intermediate pairs and pass the key and the corresponding iteratable of intermediate values to the reduce function.

(A, B) => [B C D, A C D E]
 reduce =>
(A, B) => C D

**Workflow:**

**Mapper class:**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/1/map1.JPG)

**Reducer class:**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/1/reduce_1.JPG)

**Driver class:**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/1/drive_1.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/1/put1_hdfs.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/1/1_exe.JPG)

**Input:**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/1/input1.JPG)

**Output:**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/1/output1.JPG)

**Implementation diagram using map reduce :**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/1/MAP_REDUCE_DIAGRAM.JPG)

**2.Calculating the total number of occurrences of each term in documents**

**Implementation**

**Mapper class:**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/2/map2.JPG)

**Reducer Class:**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/2/reducer1.JPG)

**Driver class:**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/2/driver2.JPG)

**Input:**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/2/input2.JPG)

**Output:**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/2/output2.JPG)

**Implementation diagram using Map reduce:**

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/2/map_reduce_implementation.JPG)

**3: Creating Hive table and performing queries on super heroes data set:**

**Creating a table:**

create table super_hero(id int,name string,gender string,eye_color string,race string,hair_color string,height int,publisher string,skin_color string,alignment string,weight int) row format delimited fields terminated by ',' stored as textfile;

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/3/create_table.JPG)

**Load data:**

load data local inpath '/home/cloudera/Desktop/heroes_information.csv' into table super_hero;

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/3/load_data.JPG)

**Query 1: concatenating superheroes eye color and race using "concat"**
Using Concat:
select name,concat(eye_color," ",race) race from super_hero LIMIT 5;

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/3/q1.JPG)

**Query 2:Finding super heroes by publisher marvel**

Using Like
select name,gender,publisher from super_hero where publisher LIKE 'Marvel%' LIMIT 5;

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/3/q2.JPG)

**Query 3: categorizing the super heroes based on weight using CASE**

select name, CASE WHEN weight BETWEEN 0 AND 100 THEN 'average' WHEN weight BETWEEN 101 AND 200 THEN 'over_weight' WHEN weight BETWEEN 201 AND 500 THEN 'more' ELSE 'obese' END AS name,weight from super_hero LIMIT 10;

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/3/q3.JPG)

**Query 4: average weight of super heroes with no hair**
select avg(weight) from super_hero where hair_color ="No Hair";

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/3/q4.JPG)

**Query 5: Finding maximum height of super heroes**
select max(weight) from super_hero;

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/3/q5.JPG)

**Query 6: count of male super heroes**

select 'male',count(*) from super_hero where gender = 'Male';

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/3/q6.JPG)

**Query 7:Trending eye color of super heroes**

select eye_color,count(*) from super_hero group by eye_color;

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/3/q7.JPG)

**Query 8: Super heroes with blond hair and blue eyes**

Select name,gender,eye_color,hair_color from super_hero where eye_color ="blue" and hair_color = "Blond";

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/3/q8.JPG)

**Query 9: Super heroes with ave height and weight**

select name,gender,race from super_hero where height>150 and weight >200;

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/3/q9.JPG)

**Query 10: Super heroes from different publishers**

select count(*),publisher from super_hero group by publisher;

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/3/q10.JPG)

**4.Creating Solr collection**
Creating solr collection and editing schema.

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/4/edi_schema.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/4/schema.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/4/create_collection.JPG)

**Query 1:**

Finding the Male count:

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/4/male_count.JPG)

**Query 2:**

Details of the Female super heroes

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/4/Female.JPG)

**Query 3:**

Female super heroes published by Marvel and height in descending order

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/4/female_height_desc.JPG)

**Query 4:**

Count of Female super heroes

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/4/female_cpunt.JPG)

**Query 5:**

Facet query with Publisher

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/4/facet_query_with_publisher.JPG)

**Query 6:**

Gender Female with alignment good

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/4/gender_alignment.JPG)


**Query 7:**

super hero with bald head
![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/4/superhero_nohair.JPG)


**Query 8:**

super hero with vampire race

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/4/type_vampire.JPG)

**Query 9:**

super hero with weight range between 200-300

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/4/weight_200_300.JPG)

**Query 10:**

Female with height descending

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/Lab/Lab%201/Screen%20shots/4/female_height_desc.JPG)

**References:**
* http://ernie55ernie.github.io/mapreduce/2016/06/30/map-reduce-common-friend.html
* https://cse.buffalo.edu/~bina/cse487/spring2016/prj2/TutorialRS.pdf
