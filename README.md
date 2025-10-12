# 🍜 Restaurant Review Website

## 📖 รายละเอียดโปรเจค
โปรเจคนี้เป็นเว็บแอปสำหรับค้นหาและรีวิวร้านอาหารโปรดของคุณ  
สามารถดูรายละเอียดร้าน เพิ่มรีวิว และตรวจสอบคะแนนเฉลี่ยได้แบบเรียลไทม์  
ข้อมูลร้านและรีวิวถูกเก็บในไฟล์ JSON ง่ายต่อการตั้งค่าและใช้งาน

## 🛠 เทคโนโลยีที่ใช้
- **Frontend:** ⚛️ React 18 + Vite  
- **Backend:** 🟢 Node.js + Express  
- **Database:** 📄 JSON File Storage  

## ✨ Features ที่ทำได้
- [x] แสดงรายการร้านอาหาร 🍴  
- [x] ค้นหาร้าน 🔍  
- [x] กรองตามหมวดหมู่ / rating / ราคา 🏷️  
- [x] ดูรายละเอียดร้าน 📋  
- [x] เพิ่มรีวิว ✍️  
- [x] Validation ข้อมูลก่อนบันทึก ✅  
- [x] อัพเดท rating และจำนวนรีวิวอัตโนมัติ 📊  
- [x] Responsive design 📱💻
- [x] ธีมสว่าง/มืด (Light/Dark Mode: 🌙 / ☀️)

## 📡 API Endpoints
| Method | Endpoint | Description |
|--------|---------|-------------|
| GET    | `/api/restaurants` | ดึงรายการร้านทั้งหมด |
| GET    | `/api/restaurants/:id` | ดึงร้านตาม ID |
| POST   | `/api/reviews` | เพิ่มรีวิว |
| GET    | `/api/stats` | ดึงสถิติ |

## ⚙️ วิธีติดตั้งและรัน

เปิดเทอร์มินอลแล้วรันคำสั่งต่อไปนี้:

```bash
cd backend
npm install
cp .env.example .env
npm run dev

cd frontend
npm install
npm run dev
```


## 🖼 ตัวอย่าง
### 🏠 หน้าแรก
![Home](screenshots/Home%20page.png)


### 📝 รายละเอียดร้าน
![Detail](screenshots/Details.png)

### 💬 ฟอร์มรีวิว
![Review](screenshots/Comment.png)

### 🌙 ธีมมืด 
![Theme](screenshots/Dark-mode.png)

## 👤 ผู้พัฒนา
- ชื่อ นาย สิทธินนท์ ยงยุทธวิชัย
- รหัสนักศึกษา 66543206045-7
- Email sittinon_yo66@live.rmutl.ac.th
