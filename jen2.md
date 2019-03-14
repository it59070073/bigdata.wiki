BIG DATA run Process

HDFS
เก็บอะไรก้ได้แต่เข้าแบบ randomไม่ได้
File Base
เข้าแบบสุ่มได้ แต่ต้องต้องเป็นแบบtable

Processing
    - MapReduce ช้า 
    - Hive คล้ายๆรังผึ้ง
ถือว่าอยู่ใน HDFS ( เป็นแบบ immutable - ไม่สามารถ update insert deleteได้)
เวลาเข้าถึงข้อมูลในนี้ ใช้ภาษา HiveQL คล้ายๆ SQL เลยง่ายกว่า
มีเพิ่มมาเพราะบางที่ต้องการเข้าถึงข้อมูลโดยใช้SQL ข้อมูลที่จะเก็บต้องมี scheme คล้ายๆ RDBMS 
แต่เน้น Queryและ processing เท่านั้น ไม่จำเป็นต้องเขียนjava เขียนSQL มันจะไปแปลเป็น mathod map , reduce เอง

Map Reduce นับคำยังไงให้เร็วที่สุด (สมัยนี้คนไม่ค่อยใช้)
เป็น distributed and parallel processing 
มาจาก google 
step แรกเจอคำแล้ว comma 1ไปเรื่อยๆ
ตัวworker เก็บข้อมูลแล้ว processไปได้ด้วย Distributed แยกกันทำ
spitting, mapping user เขียน method เอง
ส่วนที่ hadoopจะทำให้ คือ shuffing (โยงให้)
reduce car(1,1,1) = car 3 user ทำ อาจไปรวบรวมที่ worker คนนึงแล้วทำ

Spark
in memory processing
เปลี่ยนการเขียนลง disk(HDFS) เป็น cache, memory, ram เร็วกว่าร้อยเท่า

￼
Oozie
 ทำแบบ parallel ได้ (Fork)

Hive 
Develop by facebook
เน้น query data and analysis
language Hive QL
and can use method of Java
metastore เก็บ schemeของHIVE

อยู่ root @quickstart จะเข้า HIVE
> hive 

run .HiveQL มีfileอยู่แล้ว
> hive -f myscript 

สร้าง table 
    - create table
ใช้ในกรณีไม่มีข้อมูล
เป็นการcreateข้อมูลแบบ local เวลาใส่ข้อมูล จะไปอยู่ใน user/hive/warehouse
ถ้า drop ข้อมู,ก้จะหายไปเลย และไปลบข้อมูลใน metastore ด้วย
    - creat extenal table
เหมาะกับการที่มีข้อมูลอยู่แล้วใน HDFS (ข้อมูลอาจจะแชร์ใช้หลายอัน)
ชี้ข้อมูลไปที่ file ข้อมูล แล้วสร้างscheme 
พอdrop table จะไม่ dropข้อมูลใน metastore drop แค่ scheme
