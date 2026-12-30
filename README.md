# BIGGY TRAINER — GitHub Pages Edition

เวอร์ชันนี้เตรียมไว้สำหรับ Deploy เป็นเว็บไซต์แบบ Static ด้วย GitHub Pages

## วิธี Deploy

1. สร้าง GitHub repository ใหม่ เช่น `biggy-trainer`
2. แตก ZIP นี้ แล้วอัปโหลด **ไฟล์และโฟลเดอร์ทั้งหมด** เข้า repository โดยให้ `index.html` อยู่ที่ root
3. เปิดหน้า repository → **Settings** → **Pages**
4. ในหัวข้อ **Build and deployment** เลือก **Deploy from a branch**
5. เลือก Branch `main` และ Folder `/ (root)` แล้วกด **Save**
6. รอ GitHub Actions/Pages ทำงาน จากนั้นเปิด URL ที่ GitHub แสดง เช่น `https://ชื่อผู้ใช้.github.io/biggy-trainer/`

## ข้อจำกัดสำคัญของ GitHub Pages

- GitHub Pages ให้บริการไฟล์เว็บไซต์แบบ Static เท่านั้น ไม่สามารถรัน Netlify Functions หรือ Netlify Blobs ได้
- รุ่นนี้จึงปิดการเรียก Netlify API และบันทึกข้อมูลด้วย `localStorage` ในเบราว์เซอร์เครื่องนั้น
- ข้อมูลที่บันทึกในเครื่องหนึ่ง **ไม่ซิงก์ไปยังอุปกรณ์อื่นโดยอัตโนมัติ** และการล้างข้อมูลเว็บไซต์/เปลี่ยนเบราว์เซอร์อาจทำให้ข้อมูลหายได้
- หากต้องการฐานข้อมูลกลางและ Sync ข้ามอุปกรณ์ ให้ใช้ Netlify (พร้อม Functions/Blobs) หรือเชื่อมต่อ Firebase/Supabase แล้วกำหนดค่าระบบให้เหมาะสมก่อนเผยแพร่

## Deploy ผ่าน GitHub Actions (เตรียมไว้ให้แล้ว)

Workflow อยู่ที่ `.github/workflows/deploy.yml` โดยจะเผยแพร่จาก root เมื่อ push ไปที่ `main`
หากใช้วิธีนี้ ให้เข้า Settings → Pages แล้วตั้ง Source เป็น **GitHub Actions**.

## ข้อมูลส่วนบุคคล

แอปอาจมีข้อมูลลูกค้า/ข้อมูลสุขภาพ ควรจำกัดการเข้าถึงอุปกรณ์ ตั้งรหัสผ่านเครื่อง และสำรองข้อมูลอย่างสม่ำเสมอ ไม่ควรเก็บข้อมูลจริงบนอุปกรณ์สาธารณะ
