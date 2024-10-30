# Sprint Summary Report: Sprint 2
ชื่อกลุ่ม: [CS360-QWERTYUIOP](https://github.com/Kanchanop6509650229/CS360-QWERTYUIOP)

สมาชิกในกลุ่ม: 
> 1.	Primchawat Areerat 6309651039 (Mon) 
> 2.	Waradis Kamolwach 6509650088 (Pao) 
> 3.	Kanchanop Buarod 6509650427 (Pahn) 
> 4.	Thantawan Chitsan 6509650427 (Num phueng) 
> 5.	Haritch Utchavanich 6509650757 (Ake) 

ช่วงเวลาดำเนินงาน: ตั้งแต่วันที่ 21 ตุลาคม 2567 ถึงวันที่ 30 ตุลาคม 2567 

## การสรุปงานที่ทำใน Sprint (Summary of Tasks Completed) 

มีเป้าหมายในการพัฒนา Automated Testing สำหรับเว็บแอปพลิเคชันที่สร้างขึ้นจาก Sprint 1 โดยเพิ่มการทดสอบ Unit tests และ Integration tests และตั้งค่า GitHub Actions เพื่อให้เกิด Continuous Integration (CI) ในทุกครั้งที่มีการอัปเดตโค้ดใน repository นอกจากนี้ยังได้ปรับปรุงและพัฒนา 2 Features ตามที่วางแผนไว้จาก Sprint 1 เพื่อให้แอปพลิเคชันมีความสมบูรณ์ยิ่งขึ้น

1. พัฒนา Test Cases
    * ทีมพัฒนา Test Cases ทั้งหมด 23 กรณี ครอบคลุมทั้ง Unit Tests และ Integration Tests
        * feature 06: User registration/Login feature
            - Unit 4 case
            - Integration 5 case 
        * feature 08: add restaurant feature
            - Unit 14 case
    * ใช้เครื่องมือ Jest สำหรับ Unit Tests และ Supertest สำหรับ Integration Tests
    * Test Cases ครอบคลุมฟังก์ชันหลัก ได้แก่ การทำงานของ API (CRUD), การตรวจสอบความถูกต้องของข้อมูลนำเข้า, และการจัดการข้อผิดพลาดที่อาจเกิดขึ้นจากการทำงานของ API (CRUD), การตรวจสอบความถูกต้องของข้อมูลนำเข้า, และการจัดการข้อผิดพลาดที่อาจเกิดขึ้น
2. การตั้งค่า GitHub Actions Workflow
    * ทีมตั้งค่า GitHub Actions เพื่อสร้าง CI/CD Pipeline ที่ทำการทดสอบโค้ดอัตโนมัติเมื่อมีการ push หรือ pull request ไปยัง repository
    * Pipeline นี้ถูกตั้งค่าให้ทำงานบน Ubuntu และ MacOS และทดสอบกับ Node.js เวอร์ชันล่าสุดและเวอร์ชันก่อนหน้า
    * Pipeline ครอบคลุมทั้ง Unit Tests และ Integration Tests ทำให้สามารถตรวจสอบคุณภาพของโค้ดและป้องกันข้อผิดพลาดได้ตั้งแต่ต้นทาง
3. ปรับปรุง README.md ของ Repository
    * README.md อธิบายการทดสอบ โดยมีการใช้ Jest, Supertest และ Strapi Testing Utils สำหรับการทดสอบแบบ Unit และ Integration
4. การตั้งค่า GitHub Actions
    * ทีมได้ดำเนินการพัฒนาและปรับปรุงฟีเจอร์ใหม่ที่ถูกกำหนดไว้ใน Task backlog ซึ่งเพิ่มความสมบูรณ์ และประสิทธิภาพของแอปพลิเคชัน
5. ปรับปรุง README.md ใน repository
6. ดำเนินการในส่วน Features อื่น ๆ ของเว็บแอปพลิเคชัน 
    * ทีมได้ดำเนินการพัฒนาและปรับปรุงฟีเจอร์ใหม่ที่ถูกกำหนดไว้ใน Task backlog ซึ่งเพิ่มความสมบูรณ์และประสิทธิภาพของแอปพลิเคชัน ได้แก่ Feature 7: User Profiles และ Feature 8: Add New Restaurant
    - Ake: พัฒนา Front-end Components สำหรับโปรไฟล์ผู้ใช้ใน React
    - Pao: พัฒนา ฟีเจอร์ให้ผู้ใช้สามารถเพิ่มข้อมูลร้านอาหารใหม่ลงในระบบผ่านหน้าเว็บ รวมถึงการจัดการข้อมูลร้านอาหาร เช่น ชื่อร้าน, ที่อยู่, ประเภทอาหาร, รูปภาพ, และรายละเอียดอื่นๆ
	 • ออกแบบโครงสร้างฐานข้อมูลสำหรับร้านอาหาร
	 • สร้าง API สำหรับการจัดการร้านอาหารใน Strapi
	 • พัฒนา Front-end Components สำหรับการเพิ่มและแก้ไขร้านอาหารใน React
	 • เชื่อมต่อ Front-end กับ Back-end สำหรับฟีเจอร์การเพิ่มร้านอาหาร
	 • เพิ่มฟังก์ชันการจัดการรูปภาพและไฟล์แนบสำหรับร้านอาหาร

7. การทำงานร่วมกันระหว่างสมาชิกในกลุ่ม และจัดทำสรุปการดำเนินงานของ Sprint 2 ในหน้า Wiki ของ Repository โปรเจคกลุ่ม
    * ทีมใช้ GitHub Project ในการจัดการ Task backlog, ติดตามสถานะการทำงาน และกำหนดหน้าที่ของแต่ละสมาชิก
    * แต่ละคนได้รับหน้าที่ชัดเจน และมีการรายงานความคืบหน้าของงานอย่างสม่ำเสมอ
    * ทีมได้มีการประเมินผลการทำงานร่วมกันเพื่อปรับปรุงกระบวนการทำงานให้ดีขึ้นใน Sprint ถัดไป
## การวิเคราะห์ปัญหาและการแก้ไข (Problem Analysis and Solutions)

## การประเมินผลของทีม (Team Evaluation)
1. การทำงานร่วมกัน:

2. การสื่อสาร:
     - ทีมมีการสื่อสารที่ดีมีการประชุมกันผ่าน Line เพื่อติดตามความคืบหน้าและแก้ไขปัญหาที่เกิดขึ้น
     - ใช้ Line ในการติดต่อประสานงาน และมีการใช้ GitHub Issues และ Pull Requests ในการติดตามงานและตรวจสอบโค้ด

## การวิเคราะห์การทำงานของทีมและบทเรียนที่ได้ (Team Collaboration and Lessons Learned)
1. การทำงานเป็นทีม:

2. บทเรียนที่ได้และแผนในการพัฒนาการทำงาน:
- ได้เรียนรู้การใช้เครื่องมือต่าง ๆ เช่น Jest Supertest อย่างมีประสิทธิภาพ