# HDFS shell

Provides shell scripts (command-line interface) to access the file system

* $ hadoop fs -copyFromLocal typesafe-activator-1.0.0.zip hdfs://localhost/typesafe.zip
* $ hadoop fs -ls hdfs://localhost/
* Found 2 items
* -rw-r--r-- 1 madvirus supergroup 125491 2013-12-02 18:00 /passion.jpg
* -rw-r--r-- 1 madvirus supergroup 264523514 2013-12-02 18:01 /typesafe.zip
* $ hadoop fs -copyToLocal hdfs://localhost/img/passion.jpg passion2.jpg

