## Launch Dataproc using gcloud command with Jupyter Notebook

shell >> `gcloud dataproc clusters create datascience  --zone us-central1-a  --master-machine-type=n1-standard-2 --worker-machine-type=n1-standard-2 --initialization-actions gs://dataproc-initialization-actions/jupyter/jupyter.sh`

`เข้าในเครื่อง master แล้วไป allow firewall port:8123`

https://spark.apache.org/docs/latest/api/java/org/apache/spark/sql/functions.html

https://spark.apache.org/docs/latest/rdd-programming-guide.html

https://data-flair.training/blogs/spark-rdd-operations-transformations-actions/