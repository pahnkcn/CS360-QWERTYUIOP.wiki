# Sprint Summary Report: Sprint 3
ชื่อกลุ่ม: [CS360-QWERTYUIOP](https://github.com/Kanchanop6509650229/CS360-QWERTYUIOP)

สมาชิกในกลุ่ม: 
> 1.	Primchawat Areerat 6309651039 (Mon) 
> 2.	Waradis Kamolwach 6509650088 (Pao) 
> 3.	Kanchanop Buarod 6509650427 (Pahn) 
> 4.	Thantawan Chitsan 6509650427 (Num phueng) 
> 5.	Haritch Utchavanich 6509650757 (Ake) 

ช่วงเวลาดำเนินงาน: ตั้งแต่วันที่ 4 พฤศจิกายน 2567 ถึงวันที่ 8 ธันวาคม 2567 

## การสรุปงานที่ทำใน Sprint (Summary of Tasks Completed) 
ใน Sprint 3 ทีมได้พัฒนาฟีเจอร์ใหม่ ปรับปรุง CI/CD Workflow และแก้ไขปัญหาที่ได้รับ Feedback จาก Sprint ก่อนหน้า ทั้งหมดเพื่อเพิ่มประสิทธิภาพและความสะดวกในการใช้งานระบบสำหรับผู้ใช้.
1.	เพิ่ม CI/CD และ Dockerfile #25
เพื่อให้ระบบสามารถถูก deploy ได้ในสภาพแวดล้อมต่างๆ โดยใช้ Docker ซึ่งจะช่วยให้กระบวนการ deploy เป็นไปได้ง่ายและรวดเร็วมากขึ้น ลดปัญหาความแตกต่างของสภาพแวดล้อม (environment) ระหว่างการพัฒนาและการใช้งานจริง
> * Num-Phueng: เพิ่ม Dockerfile เพื่อรองรับการ deploy ด้วย Docker
> * Pahn: เน้นปรับปรุงการตั้งค่าและ workflow ที่เกี่ยวข้องกับการ deploy และ security
> * Pao: อัปเดตเอกสาร README.md เพื่อให้ทีมและผู้ใช้เข้าใจโครงการได้ง่ายขึ้น
2.	ปรับปรุง CI และ Dockerfile #28
เพื่อแก้ไขข้อผิดพลาดและปรับปรุงกระบวนการ CI/CD Workflow ให้มีความเสถียรมากขึ้น ลดข้อผิดพลาดในการ deploy และทำให้กระบวนการ CI/CD ใช้งานได้ง่ายขึ้น
> * Pahn: แก้ไขข้อผิดพลาดใน workflow CI และปรับปรุงการ deploy ด้วย Docker ให้มีประสิทธิภาพและใช้งานได้ง่ายขึ้น
3.	เพิ่ม Unit Test และ Integration Test #29
เพิ่มการทดสอบอัตโนมัติที่ใช้สำหรับการตรวจสอบฟีเจอร์บทความ (Article) ช่วยให้มั่นใจได้ว่าแต่ละฟีเจอร์ทำงานได้ตามที่คาดหวังและลดโอกาสเกิดข้อผิดพลาดในอนาคต
> * Pahn: เพิ่ม Unit Test และ Integration Test สำหรับฟีเจอร์บทความ (Article), ปรับปรุง CI Pipeline โดยใช้ GitHub Actions สำหรับการทดสอบอัตโนมัติ
4.	Update add article feature #31
เพิ่มฟีเจอร์การสร้างและเผยแพร่บทความให้กับผู้ใช้ที่ลงชื่อเข้าใช้ในระบบ เพื่อเพิ่มการมีส่วนร่วมของผู้ใช้ในแอปพลิเคชัน
> * Pahn: เพิ่มฟีเจอร์การสร้างและเผยแพร่บทความสำหรับผู้ใช้ที่เข้าสู่ระบบผ่านหน้าเว็บ (Front-end) รวมถึงการปรับปรุงทางเทคนิคและการทดสอบต่างๆ
5.	CI-Docker #32
สร้างกระบวนการ Continuous Integration (CI) สำหรับ Docker เพื่อให้ระบบสามารถทำงานได้อัตโนมัติทั้งในส่วนการทดสอบและการ deploy โดยไม่ต้องใช้การทำงานด้วยมือ
> * Ake, Num-Phueng, Pahn: จัดทำ GitHub Workflow สำหรับการทำ Continuous Integration (CI) สำหรับ Docker
6.	add env to docker before push image #34
เพิ่ม Environment Variables ในไฟล์ Docker ก่อนที่จะทำการ Push Docker Image ซึ่งช่วยให้สามารถตั้งค่าพารามิเตอร์เฉพาะสำหรับแต่ละสภาพแวดล้อมได้
> * Pahn: เพิ่มการตั้งค่า Environment Variables ในไฟล์ Docker ก่อนที่จะทำการ Push Docker Image
7.	Add CD and user-data.sh #35
เพิ่ม Continuous Deployment (CD) Workflow และการตั้งค่า user-data.sh เพื่อให้การ deploy แอปพลิเคชันไปยัง EC2 instance สามารถทำได้อัตโนมัติ และลดข้อผิดพลาดจากการทำงานด้วยมือ
> * Ake: เพิ่ม Continuous Deployment (CD) Workflow และการตั้งค่า user-data.sh สำหรับการ deploy แอปพลิเคชัน FoodAdvisor ไปยัง EC2 instance โดยใช้ Docker
8.	Test feature07 #36
ทดสอบฟีเจอร์ใหม่ที่เกี่ยวข้องกับการอัพโหลดและเปลี่ยนแปลงภาพโปรไฟล์ผู้ใช้ เพื่อให้แน่ใจว่าฟีเจอร์เหล่านี้ทำงานได้ตามที่คาดหวังและไม่มีข้อผิดพลาด
> * Ake, Pao: ทดสอบฟีเจอร์ใหม่ในหน้าโปรไฟล์ผู้ใช้ และการอัพโหลด/เปลี่ยนภาพโปรไฟล์
9.	สรุปการดำเนินงานของ Sprint 3 ในหน้า Wiki ของ Repository โปรเจคกลุ่ม 
> * Num-Phueng: สรุปการดำเนินงานของ Sprint 3
10.	เขียนรายงานการพัฒนาระบบ CI/CD Pipeline กลุ่ม QWERTYUIOP 
สรุปการใช้เวลาและผลการพัฒนาระบบ CI/CD ที่ทีมทำงานร่วมกัน เพื่อการเรียนรู้และปรับปรุงกระบวนการในอนาคต
> * Pahn: รายงานผลการใช้เวลา
> * ทุกคน: ร่วมกันอภิปรายผล

## การวิเคราะห์ปัญหาและการแก้ไข (Problem Analysis and Solutions)
> *ปัญหาการเชื่อมต่อกับ EC2 Instance
> > * ปัญหา เชื่อมต่อกับ EC2 Instance เชื่อมต่อไม่ได้ port 22 ไม่เปิด 
> > * การแก้ไข: Ake: เพิ่ม sleep5 วิหลังจากสร้าง instance ให้ EC2 Instance boot เสร็จก่อน
> *ปัญหา CD docker images pull กับ deploy ใน EC2 Instance
> > * ปัญหา ขั้นตอน CD docker images pull กับ deploy ใน EC2 Instance ได้แต่เปิดเข้าหน้าเว็บไม่ได้ มีปัญหาที่ docker images ของ api กับ frontend และ backend ไม่้เชื่อมต่อกัน 
> > * การแก้ไข: ยังไม่สามารถแก้ไขได้

## การประเมินผลของทีม (Team Evaluation)


## การวิเคราะห์การทำงานของทีมและบทเรียนที่ได้ (Team Collaboration and Lessons Learned)

