Big Data run cloudera storage

run cloudera

docker run -v /root:/mnt --hostname=quickstart.cloudera --privileged=true -t -i -p 8888:8888 -p 8880:8880 -p 9092:9092 -p 2181:2181 -p 11122:11122 cloudera/quickstart /usr/bin/docker-quickstart 

จะอยู่ root@quickstart

วิธีออกจาก  quickstart
control P Q
 ออกจาก root@quickstart
*control p control q ออกแบบไม่ได้ exit

root@hadoop-docker:~#
docker ps -a มีcontainer ไหนrunอยู๋บ้าง ควรrunแค่อันเดียว

docker rm (container id)
ห้าม removeตัวบนสุด มันคือตัวที่เราใช้อยู่

กลับเข้า root@quickstart
docker exec -it (container id อันที่ใช้อยู่) bash

----------------------------------------------------------------------------------

HDFS
โยน file เข้าไปถูกแบ่งเป็น block แล้ว copy ไม่ได้รวมไว้ที่ node เดียว (ตัว copy เก็บไว้หลายที่)

hdfs ทำหน้าที่ copy file ที่เราโยนเข้าไปอย่างต่ำ 3 copy เราเพิ่มได้ 
มีความน่าเชื่อถือ ป้องกันความเสียหายที่อาจจะเกิดขึ้น
ประมวลผลที่ worker node ได้ด้วย
มันประมวลผลที่ข้อมูลเลย ไม่ดึงมาประมวลผลตรงกลาง
ต่างคนต่างช่วยกันประมวลผลแล้วเอามารวมกัน

Master Node มี service is named "Name Node"
เก็บmeta data (index) size detail of data
Worker Node มี
Data Node ไว้เก็ยข้อมูล ประมวลผลด้วย

----------------------------------------------------------------------------------



ติดต่อ hdfsผ่านhue (ผ่าน interface)

ระบบเป็นแบบ file system uploadอะไรก้ได้
ติดต่อ hdfs ผ่าน command line
ข้างใน clouderaมี hadoopอยู่
คำสั่งเดิม
 fs -- file list

versionใหม่

hdfs dfs

-put เอาข้อมูลโยนเข้าhdfs

-get เอาขอมูลออก downloadออก

w get  คำสั่งdownload โหลดมาอยู่ในลีนุก ยังไม่เข้า hdfs

page 21 module 3

    * # ls เรียกดู file
    * เข้าfile cd (ชื่อ file)
----------------------------------------------------------------------------------

upload file ผ่าน command line HDFS ไว้กว่ามากๆ --kaggle dataset-- kaggle.com
# wget (link file) หรือ link web นั้นๆ
เหมือน get มาใส่ linux file system ไม่ต้องเอาลงเครื่องแล้วอัพวุ่นวายยุ่งยาก เยอะมากช้าอีก

เอาเข้า hadoop 
# hdfs dfs (ชื่อfile) /user/cloudera/input เข้าไว้ในfloderไหนก้/อันนั้นไป
*ถ้าไม่รู้ชื่อ file ls ดูว่าอยู่ไหน


uci เป็นแหล่งรวมdataset เป็นคนรวบรวมดาต้าsetให้เรา พวกข้อมูลไรงี้ ไปเอามาใช้ได้

----------------------------------------------------------------------------------

google cloud storage 
เก็บเป็น obj storage คล้ายๆ  hdfs เพราะเก็บแบบ warm (ข้อมูลที่เคลื่อนไหวตลอดเวลา) กับ cold (ข้อมูลที่นิ่งๆ ไม่ได้เปลี่ยนแปลงอะไร เก็บไว้เพื่อนวิเคราะห์อย่างเดียว)

----------------------------------------------------------------------------------



module 3
HDFS(เก็บunstractureได้เลย) GCS 
เก็บfileแบunstructureได้เลย 
จะไปอัพเดท inesert ไม่ได้ บางส่วนไม่ได้ เหมือนเก็บcold เลย 
เหมาะกับการเก็บข้อมู,ที่ไม่ต้องการแก้ไข และrandom read/write ไม่ได้

Module4

HBASE เป็นฟิลๆ Nosql (not only sql) ของ hadoop (distributed ข้อมูลเก็บแบบกระจาย --ทำให้ข้อมูลไม่สูญหาย)
มันได้เป็นแบบrelational เก็บเหมือนพวก mysql table
มันคล้ายๆ เป็น semi structure (เก็บได้ต่ำสุด)
ข้อมูลที่จะเอาเข้า hbase ต้องเป็นแบบกึ่งๆ เอาไฟล์เพลงเค้าเลยงี้ไม่ได้ .csv โยนเข้าได้ 
ระบุkey getค่าออกมาได้เลย

แก้ไขได้บางส่วน insertได้ 

ACID ของ RDBMS ทำงานเต็มมากกว่า(real timeกว่า) ของ Hbase
ไม่ต้องกำหนดschema เวลาเก็บข้อมูล มันไม่เป็น relational

วิธีออกจากhbase 
>exit จะไปอยู่ใน@quickstart
อย่าลืม stop all service ด้วยจ้า

