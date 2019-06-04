Commands 
To make a new directory in HDFS - hadoopfs -mkdir/user/cloudera/nikki
Copy File from local to HDFS - hadoopfs -put /home/cloudera/Desktop/word_list.txt /user/cloudera/nikki
Check the list of files in HDFS - hadoopfs -ls /user/cloudera
Append to the file in HDFS - hdfsdfs-appendToFile /home/cloudera/Desktop/Shakespeare.txt /user/cloudera/nikki/word.txt