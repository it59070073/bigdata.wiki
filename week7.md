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

# add
week 7
root@hadoop-docker:~# docker rm -f [container id] >> แม่ง remove แบบ จะ stop ให้ด้วย

root@hadoop-docker:~# docker images
REPOSITORY            TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
cloudera/quickstart   latest              4876189b4be8        6 days ago          6.794 GB
mysql                 latest              094b8b31d774        3 weeks ago         477 MB

root@hadoop-docker:~# docker rmi -f 094b8b31d774
Untagged: mysql:latest
Deleted: 094b8b31d774acbeca8f3234f1d1f2a30d30f7887148beac68a4d5ad3033f84d
Deleted: 721a0d46dc8383d17c96dbc5b061bcd516f47663caed4312e33a14c973fc4de5
Deleted: 472f3575447c769a9665f29fe30ddbc321de5e13998991e87b4f7b63061f7a4e
Deleted: 61ebac572803915a905b2b824fc3f990cd437234209f4a7555dabd2379f29a9f
Deleted: bda970a13a39e1606f81880574ff19be129d869c8c738a548b1bbb7188b82137
Deleted: d6c28de282fc952ebeec9c61c4d3250f55228a4a4ffe490b3616253105977bda
Deleted: f3c51cd6738fc28c12668980457f587587a95a088b2ed69b49e55861f0367848
Deleted: 40bf35590ea300727200c425dca714f16e5bb7f57c97090c47ec56a5d83ac70c
Deleted: 34864dccf8c7b7f089c16da4beb2361a327c907a2c3059849029d4eb9a6ff884
Deleted: dd010d43382326d129bcdfa2b159807805bdc1a1f65435ddda3d74192e3b5680
Deleted: c2d2e6c82cc8278b4b22380b94d9994f3cfe0a249c7bb9d32a760a3e0257fca0
Deleted: 89e9790ba2f7d0fbe0038c3b2bc846fbb812c0841a77789a56969b8ef7f6e2a5
Deleted: 0c2cae39c276a48aee9009ab918831104e26d9c7fcda37ba622b546882449cdb
Deleted: e6b83ec398baf4ab3b3fec39a1ee03d057c48e11f5b8a3b409547c1b95ce4527
Deleted: f5f217b57713c650c8156e952a0e0d9de4251899d6d8fb52664587b2953b4ed0
Deleted: 53d58ed729e387abbc6bfd781583aa1cae414cdc7f06438cda16ec8111790bcc
Deleted: 9cc98d80491139081b0a7098f1b2d011386cae60aed28fa1c35f8d09d6a40523
Deleted: 6c340f0308fef2ccf147594a019cbd8ec52ede8fbbc6a8ba180b6b1e00e518f4
Deleted: 5471150d98a48e71d1295c563cc437624723d93cc9fe52c76c1011b92264325d
Deleted: 8a8728a58af0f91a046cbbe1c618146e112f4e61a9448f1c25512e8fc4289710

[root@quickstart /]# mysql -uroot -p >> ไม่อยากให้เห็น password
Enter password: 

root@6d4a0697250d:/# mysql -uroot -p"itkmitl"



[root@quickstart /]# sqoop import --connect "jdbc:mysql://quickstart.cloudera:3306/retail_db" --username root --pas
sword cloudera --table orders --hive-import --hive-overwrite --create-hive-table -m 1


[quickstart.cloudera:21000] > invalidate metadata;
Query: invalidate metadata

Fetched 0 row(s) in 3.55s


root@hadoop-docker:~# docker pull mysql:5.6.40
5.6.40: Pulling from mysql
8fb5f8552917: Pull complete 
412eee97320e: Pull complete 
89603b7c797f: Pull complete 
f5d085828936: Pull complete 
72ce3064b0e1: Pull complete 
c7dc2652f454: Pull complete 
589b8acf5b1e: Pull complete 
10eb94e12b45: Pull complete 
456109f61610: Pull complete 
9a340b146446: Pull complete 
8b69e099afbf: Pull complete 
e4e55e06ff6f: Pull complete 
e0b77d708bf5: Pull complete 
61f96c81370b: Pull complete 
29831bf32662: Pull complete 
8d85e5470f8c: Pull complete 
b88f1e6fcba4: Pull complete 
46252b049772: Pull complete 
de580e535a04: Pull complete 
Digest: sha256:17fa607fb5b78cff32437f24a452c1b766fa53d08048710b78e6e9d4449cf691
Status: Downloaded newer image for mysql:5.6.40

root@hadoop-docker:~# docker run --name mysqlServer -e MYSQL_ROOT_PASSWORD=itkmitl -p 3306:3306 -d mysql:5.6.40
6d4a0697250d254ea9e93c5da0a96585fae3a72ed60bca779d279b4f2569c19e

root@hadoop-docker:~# docker exec -it mysqlServer bash
root@6d4a0697250d:/# 



mysql> delete from country_tbl where id = 66;

root@hadoop-docker:~# docker inspect mysqlServer | grep IPAddress
        "IPAddress": "172.17.0.2",