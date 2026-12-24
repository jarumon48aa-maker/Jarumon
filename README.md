# Habit & Water Tracker

เว็บแอปบันทึกการดื่มน้ำและติดตามนิสัย โทนสีชมพู ออกแบบให้ใกล้เคียงภาพต้นแบบ Figma ที่แนบมา

## 1) เปิดโปรเจกต์ใน VS Code
1. แตกไฟล์ ZIP
2. เปิดโฟลเดอร์ `habit-water-tracker` ใน VS Code
3. เปิด Terminal แล้วรัน `npm install`
4. รัน `npm run dev`
5. เปิด URL ที่ Vite แสดง (โดยปกติคือ http://localhost:5173)

## 2) ตั้งค่า Supabase
1. สร้างโปรเจกต์ใหม่ที่ https://supabase.com/
2. ไปที่ SQL Editor แล้วเปิด `supabase/schema.sql` คัดลอกไปรัน
3. ไปที่ Project Settings > API คัดลอก Project URL และ anon/public key
4. ทำสำเนา `.env.example` แล้วตั้งชื่อ `.env`
5. กรอกค่า `VITE_SUPABASE_URL` และ `VITE_SUPABASE_ANON_KEY`
6. หยุดและเริ่ม `npm run dev` ใหม่

> ใช้เฉพาะ anon/public key ใน frontend เท่านั้น ห้ามใส่ `service_role` key ในไฟล์ `.env` ของเว็บหรือ commit ขึ้น GitHub

## 3) ทดลองใช้งาน
- สมัครสมาชิกด้วยอีเมลและรหัสผ่าน
- หากเปิด email confirmation ไว้ ให้กดยืนยันอีเมลก่อนเข้าสู่ระบบ
- บันทึกน้ำจากหน้า “บันทึกน้ำ”
- ตั้งเป้าหมายและบันทึกช่วงเวลาแจ้งเตือน
- ตรวจสอบสถิติและโปรไฟล์

ถ้ายังไม่ตั้งค่า Supabase หน้าเว็บจะแสดงได้ แต่ข้อมูลจะอยู่ในหน่วยความจำชั่วคราว และระบบล็อกอิน/บันทึกข้อมูลถาวรจะยังไม่ทำงาน

## 4) เชื่อม GitHub Desktop
1. ติดตั้ง Git และ GitHub Desktop
2. เปิด GitHub Desktop > File > Add Local Repository
3. เลือกโฟลเดอร์โปรเจกต์นี้
4. หากยังไม่มี repository ให้เลือก “create a repository”
5. ใส่ Summary เช่น `Initial Habit Water Tracker`
6. กด Commit to main
7. กด Publish repository เพื่อสร้าง repo บน GitHub

ก่อน commit ให้ตรวจว่า `.env` ไม่อยู่ใน Changes (ไฟล์นี้ถูก ignore ด้วย `.gitignore`)

## โครงสร้างหลัก
- `src/App.jsx` หน้าจอและ interaction ของเว็บ
- `src/styles.css` รูปแบบและ responsive layout
- `src/lib/supabase.js` การเชื่อมต่อ Supabase
- `supabase/schema.sql` ตาราง, index, RLS และ trigger
- `.env.example` ตัวอย่างตัวแปรสภาพแวดล้อม

## หมายเหตุเกี่ยวกับต้นแบบ
ภาพต้นแบบที่ได้รับแสดงหน้าเข้าสู่ระบบ, แถบเมนูหลัก, สถิติรายสัปดาห์, ตั้งค่าแจ้งเตือน และโปรไฟล์ จึงสร้างหน้าหลักและหน้าบันทึกน้ำเพิ่มเติมให้เป็น flow ที่ใช้งานได้ต่อเนื่อง
การแจ้งเตือนในเวอร์ชันนี้บันทึกการตั้งค่าไว้ แต่ยังไม่ส่ง push notification จริง ต้องเพิ่ม service worker และระบบ push notification ในขั้นต่อไป
