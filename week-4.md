* $wget -O wordcount.jar 'https://drive.google.com/uc?export=download&id=1kn4GSjxe8dvaYOrKqUPqJwwY1HnoZ2BK' 

* $hdfs dfs -put wordcount.jar /user/cloudera/input

* $hadoop jar wordcount.jar org.myorg.WordCount /user/cloudera/input/* /user/cloudera/output/wordcount 