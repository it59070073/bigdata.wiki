# mysql to Hadoop 

## Running MySQL Docker

`root@hadoop-docker:~# docker pull mysql:5.6.40` <br><br>
`root@hadoop-docker:~# docker run --name mysqlServer -e MYSQL_ROOT_PASSWORD=itkmitl -p 3306:3306 -d mysql:5.6.40` <br><br>
`root@hadoop-docker:~# docker exec -it mysqlServer bash` <br><br>
`root@cc1ba2adc864:/# mysql -uroot -p"itkmitl"` <br><br>

##docker linking to the mysql docker

`root@hadoop-docker:~# docker run --hostname=quickstart.cloudera --privileged=true --link mysqlServer:mysqldb -t -i 
-p 8888:8888 cloudera/quickstart /usr/bin/docker-quickstart` <br>
`` <br>
`` <br>
`` <br>


## Docker Installation