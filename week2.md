## Update OS (Ubuntu)

`pin@hadoop-docker:~$ sudo su -` <br>
`root@hadoop-docker:~# apt-get update`


## Docker Installation

`root@hadoop-docker:~# apt-get install docker.io`

## Install Cloudera Quickstart on Docker Container

`root@hadoop-docker:~# docker pull cloudera/quickstart:latest` <br>
`root@hadoop-docker:~# docker images` <br>
`root@hadoop-docker:~# docker run -v /root:/mnt --hostname=quickstart.cloudera --privileged=true -t -i -p 8888:8888 -p 8880:8880 -p 9092:9092 -p 2181:2181 -p 11122:11122 cloudera/quickstart /usr/bin/docker-quickstart `

## เวลาเปิด hue

มึงไปเอา external IP แล้วต่อด้วย 8888  ex. 22.333.444.555:8888

## Exit from container ([root@quickstart /]# to root@hadoop-docker:~#)

`exit`
`Ctrl-P, Ctrl-Q`

## Check for Container ID and its status (ดูเลขว่าตอนนี้เราอยู่ใน id ไหน เลิกใช้ไปรึยัง)

`root@hadoop-docker:~# docker ps -a`

## Force to stop a container (ไม่ค่อยได้ใช้)

`root@hadoop-docker:~# docker stop [container id]`

## Remove a container that is “exit” status (เอา ไอ container id ออก)

`root@hadoop-docker:~# docker rm [container id]`

## Back to the running container (root@hadoop-docker:~# to [root@quickstart /]#)

`root@hadoop-docker:~# docker exec -it [container id] bash`

## Back to the latest session in running container

`root@hadoop-docker:~# docker attach [container id]`

## Steps to stop all services

1. Install nano command  `[root@quickstart /]# yum install nano`
2. Create stop-services.sh `[root@quickstart /]# nano stop-services.sh`
3. Copy the content of the file and paste
`#! /usr/bin/env bash
/etc/init.d/zookeeper-server stop
/etc/init.d/hadoop-hdfs-datanode stop
/etc/init.d/hadoop-hdfs-journalnode stop
/etc/init.d/hadoop-hdfs-namenode stop
/etc/init.d/hadoop-hdfs-secondarynamenode stop
/etc/init.d/hadoop-httpfs stop
/etc/init.d/hadoop-mapreduce-historyserver stop
/etc/init.d/hadoop-yarn-nodemanager stop
/etc/init.d/hadoop-yarn-resourcemanager stop
/etc/init.d/hbase-master stop
/etc/init.d/hbase-rest stop
/etc/init.d/hbase-thrift stop
/etc/init.d/hive-metastore stop
/etc/init.d/hive-server2 stop
/etc/init.d/sqoop2-server stop
/etc/init.d/spark-history-server stop
/etc/init.d/hbase-regionserver stop
/etc/init.d/hue stop
/etc/init.d/impala-state-store stop
/etc/init.d/oozie stop
/etc/init.d/solr-server stop
/etc/init.d/impala-catalog stop
/etc/init.d/impala-server stop`

4. Give permission to the file `[root@quickstart /]# sudo chmod 777 stop-services.sh`
5. Run the file `[root@quickstart /]#  ./stop-services.sh`