# Cloudera cluster installation on google cloud

1. สร้าง vm instance ตามปกติ
2. เข้า ssh ของแต่ละอัน

***
### Connect to the instance
* sudo -i 
* passwd[enter]
* nano /etc/ssh/sshd_config
  - PermitRootLogin yes
  - ChallengeResponseAuthentication yes 
  - PasswordAuthentication yes
* service ssh restart
* ssh-keygen
* service ssh restart <br>
(ทำกับทุกเครื่องที่เราสร้าง)

***
### เพิ่มข้อมูลเครื่องให้ 
* ssh-copy-id root@[ชื่อ]

***
### เชื่อมคอม 
* ssh root@[ชื่อ]