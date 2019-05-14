`g59070073@hadoop-docker:~$ sudo -i`

`root@hadoop-docker:~# docker ps -a`

`root@hadoop-docker:~# docker rm -f c6b53a19da53`
c6b53a19da53

`root@hadoop-docker:~# docker rm -f 2cbf3a5cbf71`
2cbf3a5cbf71

`root@hadoop-docker:~# docker run --name mysqlServer -e MYSQL_ROOT_PASSWORD=itkmitl -p 3306:3306 -d mysql:5.6.40`

`root@hadoop-docker:~# docker run --hostname=quickstart.cloudera --privileged=true --link mysqlServer:mysqldb -t -i -p 8888:8888 cloudera/quickstart /usr/bin/docker-quickstart`

`root@hadoop-docker:~# docker exec -it mysqlServer bash`

`root@322ed6392624:/# apt-get update`

`root@322ed6392624:/# apt-get install unzip`

`root@322ed6392624:/# apt-get install wget`

`root@322ed6392624:/# wget http://github.com/datacharmer/test_db/archive/master.zip`

`root@322ed6392624:/# unzip master.zip`

`root@322ed6392624:/# cd test_db-master/`

`root@322ed6392624:/test_db-master# mysql -u root -pitkmitl itkmitl_db < employees.sql`

`root@322ed6392624:/test_db-master# mysql -uroot -p"itkmitl"`

`mysql> show database;`

`mysql> use employees;`

`mysql> show tables;`

`mysql> exit;`

`root@hadoop-docker:~# docker ps -a`

`root@hadoop-docker:~# docker exec -it 4dee9f683cd0 bash`

`root@hadoop-docker:~# docker inspect mysqlServer | grep IPAddress`

`[root@quickstart /]# sqoop import --connect jdbc:mysql://172.17.0.2/employees --username root --password itkmitl --table employees --target-dir /user/cloudera/emplo
yees -m 1`