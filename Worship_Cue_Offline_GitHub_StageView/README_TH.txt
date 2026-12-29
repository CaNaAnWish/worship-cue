# Worship Cue & Click — Offline-first GitHub Pages

## แนวทางรุ่นนี้
- ใช้ GitHub Pages ฝากเว็บ (ฟรีสำหรับ public repository)
- เป็น Offline-first PWA: เปิดเว็บออนไลน์ครั้งแรกเพื่อให้ Service Worker เก็บหน้าเว็บ
- นำเข้าไฟล์ WAV ผ่านปุ่ม "นำเข้าไฟล์เสียง" ในเว็บ ระบบบันทึกไว้ใน IndexedDB ของอุปกรณ์นั้น
- หลังจากเปิดเว็บและนำเข้าเสียงครบแล้ว สามารถทดสอบเปิดโหมดเครื่องบินและใช้งานแบบออฟไลน์ได้
- แต่ละอุปกรณ์ต้องนำเข้า WAV เองหนึ่งครั้ง เพราะ IndexedDB ไม่ซิงก์ข้ามอุปกรณ์

## วิธีขึ้น GitHub Pages
1. แตกไฟล์ ZIP นี้
2. สร้าง GitHub repository ใหม่ เช่น `worship-cue-click`
3. อัปโหลด **เนื้อหาภายในโฟลเดอร์ `public`** ขึ้นไปไว้ที่ root ของ repository:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - โฟลเดอร์ `cues` (ไม่จำเป็นถ้าใช้ปุ่มนำเข้า WAV)
4. GitHub repository > Settings > Pages
5. ใน Build and deployment เลือก Deploy from a branch
6. เลือก Branch `main` และ Folder `/ (root)` แล้ว Save
7. รอ GitHub สร้าง URL Pages ให้
8. เปิด URL บนอุปกรณ์แต่ละเครื่องขณะออนไลน์อย่างน้อยหนึ่งครั้ง
9. กด "นำเข้าไฟล์เสียง" แล้วเลือก WAV ทั้งหมด
10. ทดสอบโดยเปิดโหมดเครื่องบิน แล้วเปิดเว็บไซต์จากไอคอน/แท็บเดิม

## ข้อควรทราบ
- GitHub Pages ต้องใช้ HTTPS; URL ที่ GitHub ให้รองรับ Service Worker
- การเปิดแบบ `file://` โดยดับเบิลคลิก HTML ไม่รองรับ Service Worker
- ต้องเปิดเว็บออนไลน์ครั้งแรกให้โหลดหน้าเว็บและลงทะเบียน Service Worker ให้สำเร็จก่อน
- ไฟล์ WAV เก็บใน IndexedDB แยกตามอุปกรณ์/เบราว์เซอร์ ต้องนำเข้าใหม่ในโทรศัพท์และคอมพิวเตอร์แต่ละเครื่อง
- อย่าล้าง Website Data / Site Data ของเบราว์เซอร์ เพราะอาจลบไฟล์เสียงที่บันทึกไว้
- เสียงจาก IndexedDB จะถูก decode ในเบราว์เซอร์หลังผู้ใช้แตะหน้าจอ/กดเล่นตามข้อจำกัด autoplay ของมือถือ
- แนะนำให้ใช้ Safari บน iPhone หรือ Chrome บน Android แล้วเพิ่มไปยังหน้าจอโฮม
- รุ่นนี้ยังไม่มีระบบ Cloud Sync, Login หรือ remote control ข้ามเครื่อง
