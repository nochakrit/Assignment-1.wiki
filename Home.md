Welcome to the Assignment-1 wiki!
# Download Jenkins
* เข้าไปในเว็บไซต์ของ jenkins
* setup file .msi
* กดถัดไปตามขั้นตอน

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/1.PNG)
* ถึงหน้านี้ให้เลือกอันแรก
* กดถัดไป

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/2.PNG)
* กดทดสอบพอร์ต เมื่อผ่านให้กดถัดไป

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/3.PNG)
* กดถัดไปเรื่อยๆ

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/4.PNG)
* จนโปรแกรมโหลด

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/5.PNG)
* และเสร็จสิ้น 


# การสร้างบัญชี
* เมื่อติดตั้งแล้วจะเปิดบราวเซอร์ขึ้นมา และให้สมัครสมาชิก 

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/7.PNG)
* เมื่อสมัครสมาชิกเสร็จแล้วจะเริ่มใช้งาน jenkins

# การสร้าง Dashboard 
## การ pull 
![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/8.PNG)
* กด New Item
* ตั้งชื่อ Item 
* กด Freestyle project
* กด ok

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/9.PNG)
* ไปที่ Source Code Management เลือก git
* ใส่ repository URL ของ Github 
* branch specifier ใส่เป็น */main
* กด save

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/10.PNG)
* เมื่อสร้างเสร็จ กด Build Now

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/11.PNG)
* ได้ผลลัพธ์ดังนี้

## 
## การรัน python 
![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/13.PNG)
* กด New Item
* ตั้งชื่อ Item 
* กด Freestyle project
* กด ok

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/14.PNG)
* ไปที่ Source Code Management เลือก git
* ใส่ repository URL ของ Github 
* branch specifier ใส่เป็น */main

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/15.PNG)
* ตรง Build ให้เลือก Execute Window batch command 
* ใส่คำสั่งcommand รันไฟธอน

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/16.PNG)
* เมื่อรันผ่านจะเป็นดังนี้ 

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/17.PNG)
* และได้ผลลัพธ์ดังนี้

## การรัน robot
![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/18.PNG)
* กด New Item
* ตั้งชื่อ Item 
* กด Freestyle project
* กด ok

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/19.PNG)
* ไปที่ Source Code Management เลือก git
* ใส่ repository URL ของ Github 
* branch specifier ใส่เป็น */main

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/20.PNG)
* ตรง Build ให้เลือก Execute Window batch command 
* ใส่คำสั่งcommand รันไฟล์ robot

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/21.PNG)
* เมื่อรันผ่านจะเป็นดังนี้ 

![](https://github.com/nochakrit/Assignment-1/blob/main/image_jenkins/22.PNG)
* และได้ผลลัพธ์ดังนี้