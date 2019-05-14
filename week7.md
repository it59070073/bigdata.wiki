# mysql to Hadoop 
***
## Running MySQL Docker

`root@hadoop-docker:~# docker pull mysql:5.6.40` <br><br>
`root@hadoop-docker:~# docker run --name mysqlServer -e MYSQL_ROOT_PASSWORD=itkmitl -p 3306:3306 -d mysql:5.6.40` <br><br>
`root@hadoop-docker:~# docker exec -it mysqlServer bash` <br><br>
`root@cc1ba2adc864:/# mysql -uroot -p"itkmitl"` <br><br>

## docker linking to the mysql docker

`root@hadoop-docker:~# docker run --hostname=quickstart.cloudera --privileged=true --link mysqlServer:mysqldb -t -i 
-p 8888:8888 cloudera/quickstart /usr/bin/docker-quickstart` <br><br>

## Importing data from MySQL to HDFS



`[root@quickstart /]# sqoop import --connect jdbc:mysql://mysqlServer/itkmitl_db --username root --password itkmitl --table country_tbl --target-dir /user/cloudera/testtable -m 1` <br><br>

## Importing data from MySQL to HBase

`[root@quickstart /]# sqoop import --connect jdbc:mysql://mysqlServer/itkmitl_db --username root --password itkmitl --table country_tbl --hbase-table country --column-family hbase_country_cf --hbase-row-key id --hbase-create-table -m 1` <br><br>

## Importing data from MySQL to Hive Table

`[root@quickstart /]# sqoop import --connect jdbc:mysql://mysqlServer/itkmitl_db --username root --password itkmitl --table country_tbl --hive-import --hive-table country -m 1` <br><br>


# hadoop to mysql

`[root@quickstart /]# wget https://s3.amazonaws.com/imcbucket/data/country.txt` <br><br>
`[root@quickstart /]# hadoop fs -put "ชื่อไฟล์" /user/cloudera/input/` <br><br>
`[root@quickstart /]# sqoop export --connect jdbc:mysql://mysqlServer/"ชื่อฐานข้อมูล" --username root --password itkmitl --table country_tbl --export-dir /user/cloudera/input/"ชื่อไฟล์"` <br><br>