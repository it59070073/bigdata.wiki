# Upload Data to HDFS
 
`[root@quickstart /]# yum install unzip`
### download file from internet
`[root@quickstart /]# wget https://s3.amazonaws.com/babs-open-data/babs_open_data_year_1.zip`
### unzip file
`[root@quickstart /]# unzip babs_open_data_year_1.zip` 
### เข้า file ที่เราอยากได้
`[root@quickstart /]# cd 201402_babs_open_data/`
### เอา file เข้า floder
`[root@quickstart /]# hdfs dfs -put 201402_trip_data.csv /user/cloudera`


### List files
`[root@quickstart /]# hdfs dfs -ls /user/cloudera`

### create floder
`[root@quickstart /]# hdfs dfs -mkdir /user/cloudera/rawdata`

### move the file to the new directory
`[root@quickstart /]# hdfs dfs -mv /user/cloudera/201402_trip_data.csv /user/cloudera/rawdata`

### delete the file
`[root@quickstart /]# hdfs dfs -rm /user/cloudera/rawdata/201402_trip_data.csv`


## เรียกดูข้อมูล แบบ list
`ls -la`
`ls -l` 