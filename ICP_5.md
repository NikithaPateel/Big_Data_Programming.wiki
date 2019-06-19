### **Problem statement 1:**

**Use Sqoop to import and export mySQL Tables to HDFS**

Start the MySQL service with the below command

sudo service mysqld start

Entering MYSQL Shell

mysql -u root -pcloudera

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/start_mysql.JPG)

Viewing existing database

show databases;

Creating a new database:

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/create_db.JPG)

Creating table:

CREATE TABLE EMPLOYEE (emp_id int,emp_name varchar(255),age int,city varchar(255));

Inserting data into table:

INSERT INTO EMPLOYEE VALUES (1,"nikki",25,"kansas"),(2,"rella",24,"kansas"),(3,"lekhu",26,"denver");

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/view_data.JPG)

Importing a table and check in hdfs:

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/import_sqoop.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/table_in_hadoop.JPG)

Exporting to mysql usin sqoop export:

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/export_emp_from_hdfs_mysql.JPG)

Checking the exported table in mysql:

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/check_in_mysql.JPG)

### **Problem statement 2:**

**Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases**

creating table with complex datatypes in HIVE:

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/2/create_table.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/2/describe_table.JPG)

Loading data :

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/2/simple_create.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/2/load_data.JPG)

exporting table to mysql using sqoop export:

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/2/exporting%20data%20to%20mysql.JPG)

check the table in mysql:

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/2/table_in_mysql.JPG)

### **Problem statement 3:**

Creating table and uploading data into mysql table:

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/3/load_data_mysql.JPG)

Importing into HIVE using sqoop import:

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/3/import_to_hive.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/3/word_q.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/3/word_output.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/3/statistics_q.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/3/statistics_output.JPG)

![](https://github.com/NikithaPateel/Big_Data_Programming/blob/master/ICP_5/Screenshots/3/reg_exp.JPG)




