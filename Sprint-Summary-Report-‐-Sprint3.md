# Sprint Summary Report: Sprint 3
ชื่อกลุ่ม: [CS360-QWERTYUIOP](https://github.com/Kanchanop6509650229/CS360-QWERTYUIOP)

สมาชิกในกลุ่ม: 
> 1.	Primchawat Areerat 6309651039 (Mon) 
> 2.	Waradis Kamolwach 6509650088 (Pao) 
> 3.	Kanchanop Buarod 6509650427 (Pahn) 
> 4.	Thantawan Chitsan 6509650427 (Num phueng) 
> 5.	Haritch Utchavanich 6509650757 (Ake) 

ช่วงเวลาดำเนินงาน: ตั้งแต่วันที่ 4 พฤศจิกายน 2567 ถึงวันที่ 6 ธันวาคม 2567 

## การสรุปงานที่ทำใน Sprint (Summary of Tasks Completed) 
ใน Sprint 3 ทีมได้พัฒนาฟีเจอร์ใหม่ ปรับปรุง CI/CD Workflow และแก้ไขปัญหาที่ได้รับ Feedback จาก Sprint ก่อนหน้าทั้งหมด เพื่อเพิ่มประสิทธิภาพและความสะดวกในการใช้งานระบบสำหรับผู้ใช้.
1.	เพิ่ม CI/CD และ Dockerfile #25
เพื่อให้ระบบสามารถถูก deploy ได้ในสภาพแวดล้อมต่าง ๆ โดยใช้ Docker ซึ่งจะช่วยให้กระบวนการ deploy เป็นไปได้ง่ายและรวดเร็วมากขึ้น ลดปัญหาความแตกต่างของสภาพแวดล้อม (environment) ระหว่างการพัฒนาและการใช้งานจริง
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
> * Pahn: เพิ่มฟีเจอร์การสร้างและเผยแพร่บทความสำหรับผู้ใช้ที่เข้าสู่ระบบผ่านหน้าเว็บ (Front-end) รวมถึงการปรับปรุงทางเทคนิคและการทดสอบต่าง ๆ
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
ทดสอบฟีเจอร์ใหม่ที่เกี่ยวข้องกับการอัปโหลดและเปลี่ยนแปลงภาพโปรไฟล์ผู้ใช้ เพื่อให้แน่ใจว่าฟีเจอร์เหล่านี้ทำงานได้ตามที่คาดหวังและไม่มีข้อผิดพลาด
> * Ake, Pao: ทดสอบฟีเจอร์ใหม่ในหน้าโปรไฟล์ผู้ใช้ และการอัปโหลด / เปลี่ยนภาพโปรไฟล์
9.	สรุปการดำเนินงานของ Sprint 3 ในหน้า Wiki ของ Repository โปรเจคกลุ่ม 
> * Num-Phueng: สรุปการดำเนินงานของ Sprint 3
10.	เขียนรายงานการพัฒนาระบบ CI/CD Pipeline กลุ่ม QWERTYUIOP 
สรุปการใช้เวลาและผลการพัฒนาระบบ CI/CD ที่ทีมทำงานร่วมกัน เพื่อการเรียนรู้และปรับปรุงกระบวนการในอนาคต
> * Pahn: รายงานผลการใช้เวลา
> * ทุกคน: ร่วมกันอภิปรายผล

## การวิเคราะห์ปัญหาและการแก้ไข (Problem Analysis and Solutions)
> * ปัญหาการเชื่อมต่อกับ EC2 Instance
> > * ปัญหา เชื่อมต่อกับ EC2 Instance เชื่อมต่อไม่ได้ port 22 ไม่เปิด 
> > * การแก้ไข: Ake: เพิ่ม sleep 5 วิ หลังจากสร้าง instance ให้ EC2 Instance boot เสร็จก่อน

> * แก้ไขปัญหาการ Deploy Docker Images บน EC2 Instance
> > * ปัญหาที่พบ
> > > *ปัญหาหลัก
> > > > * - Docker images สามารถ pull และ deploy บน EC2 Instance ได้
> > > > * - ไม่สามารถเข้าถึงหน้าเว็บแอปพลิเคชัน
> > > > * - การเชื่อมต่อระหว่าง API (Backend) และ Frontend ไม่ทำงาน

> > > * การดำเนินการแก้ไข
> > > > * 1. ปรับปรุงการตั้งค่า Environment Variables
```yaml
# ตั้งค่าตัวแปรสภาพแวดล้อมใหม่
JWT_SECRET=${{ secrets.JWT_SECRET }}
ADMIN_JWT_SECRET=${{ secrets.ADMIN_JWT_SECRET }}
STRAPI_ADMIN_CLIENT_URL=http://${{ steps.create-ec2.outputs.public_ip }}:3000
STRAPI_ADMIN_CLIENT_PREVIEW_SECRET=${{ secrets.PREVIEW_SECRET }}
NEXT_PUBLIC_API_URL=http://${{ steps.create-ec2.outputs.public_ip }}:1337
PREVIEW_SECRET=${{ secrets.PREVIEW_SECRET }}
```

> > > > * 2. แก้ไขการ Deploy Docker Containers
```yaml
# ปรับปรุงการรัน Docker container สำหรับ Frontend
sudo docker run -itd --name foodadvisor-client \
  -p 3000:3000 \
  --env-file .env \
  ${{ secrets.DOCKERHUB_USERNAME }}/foodadvisor-client:latest

# เพิ่มการคัดลอก environment file และรัน development server
sudo docker cp .env $(docker ps -q):/app/client/.env
sudo docker exec -itd $(docker ps -q) yarn dev
```

> > > > * 3. เพิ่มการตรวจสอบสภาพแวดล้อม
```bash
# ตรวจสอบ API environment
echo "Verifying API environment variables..."
sudo docker exec foodadvisor-api printenv | grep -E "JWT_SECRET|ADMIN_JWT_SECRET|PREVIEW_SECRET"

# ตรวจสอบ Client environment
echo "Verifying Client environment variables..."
sudo docker exec foodadvisor-client printenv | grep -E "PREVIEW_SECRET|NEXT_PUBLIC_API_URL"
```

> > > > * การปรับปรุงโครงสร้างไฟล์
> > > > > * API Dockerfile
> > > > > > * - เพิ่มการสร้างไดเรกทอรีสำหรับ uploads
```dockerfile
RUN mkdir -p public/uploads
```

> > > > > * Client Dockerfile
> > > > > > * - ปรับปรุงโครงสร้างให้เรียบง่ายขึ้น
> > > > > > * - ลบการตั้งค่าที่ไม่จำเป็น

> > > > * ขั้นตอนการตรวจสอบ
> > > > > * 1. **ตรวจสอบ Container Status**
   ```bash
   docker ps -a  # ดูสถานะของ containers ทั้งหมด
   docker logs foodadvisor-api  # ตรวจสอบ logs ของ API
   docker logs foodadvisor-client  # ตรวจสอบ logs ของ Client
   ```

> > > > > * 2. **ตรวจสอบการเชื่อมต่อ**
> > > > > > * - ยืนยันการเข้าถึง API ที่ port 1337
> > > > > > * - ยืนยันการเข้าถึง Frontend ที่ port 3000
> > > > > > * - ตรวจสอบการเชื่อมต่อระหว่าง containers

> > > > > * 3. **ตรวจสอบ Environment Variables**
> > > > > > * - ยืนยันการตั้งค่า environment ถูกต้องทั้งใน API และ Client
> > > > > > * - ตรวจสอบ URL และ port configurations

## การประเมินผลของทีม (Team Evaluation)
ใน Sprint 3 นี้ สมาชิกในทีมได้แบ่งหน้าที่และรับผิดชอบตามจุดแข็งของแต่ละคนได้อย่างมีประสิทธิภาพ โดยสามารถสรุปการประเมินผลการทำงานของทีมได้ดังนี้:
1.	การทำงานเป็นทีม: สมาชิกทุกคนมีการสื่อสารที่ดีและคอยช่วยเหลือซึ่งกันและกันอย่างต่อเนื่อง โดยเรามีการอัปเดตงานผ่าน Line group เพื่อหารือและแก้ไขปัญหาที่เกิดขึ้น ซึ่งทำให้การทำงานมีความราบรื่นและมีความเป็นระเบียบ
2.	การแบ่งงาน: การแบ่งงานเป็นไปตามความเชี่ยวชาญของแต่ละบุคคล ซึ่งทำให้การดำเนินงานในแต่ละส่วนเสร็จสิ้นได้ เช่น การพัฒนาฟีเจอร์การอัปเดตโปรไฟล์ผู้ใช้และการอัปโหลดภาพโปรไฟล์
3.	การจัดการเวลา: ทีมสามารถจัดการเวลาการทำงานได้ดี โดยสามารถดำเนินงานในแต่ละช่วงเวลาอย่างมีระเบียบและมีความรับผิดชอบ


## การวิเคราะห์การทำงานของทีมและบทเรียนที่ได้ (Team Collaboration and Lessons Learned)
1.	การสื่อสารที่มีประสิทธิภาพ: สมาชิกทุกคนมีการสื่อสารที่ดีและต่อเนื่อง โดยเรามีการอัปเดตงานผ่าน Line group เพื่อหารือและแก้ไขปัญหาที่เกิดขึ้น
2.	การรับฟังความคิดเห็นและการปรับตัว: รับฟังความคิดเห็นและข้อเสนอแนะจากสมาชิกทุกคนได้ดี และมีความยืดหยุ่นในการปรับแก้ไขแผนการทำงานตามสถานการณ์ที่เกิดขึ้น 
3.	การจัดการปัญหาที่เกิดขึ้น: ทีมมีการแก้ไขปัญหาอย่างรวดเร็วและมีการบอกปัญหาให้สมาชิกทุกคนทราบ เพื่อป้องกันไม่ให้ปัญหาซ้ำซ้อนในอนาคต 
4.	การแบ่งงานตามความถนัด: การแบ่งงานให้สอดคล้องกับความถนัดของสมาชิกทำให้การดำเนินงานเป็นไปอย่างมีประสิทธิภาพ โดยสมาชิกแต่ละคนมีความเชี่ยวชาญในส่วนที่ได้รับมอบหมาย ทำให้สามารถบรรลุเป้าหมาย

