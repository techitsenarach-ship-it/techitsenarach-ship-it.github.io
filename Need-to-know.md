# Need-to-know

> Int'l Computer Security Day — [ชื่อ-นามสกุล] [รหัสนิสิต]

## 1. Keyword

- **Need-to-know** (หลักการรู้เท่าที่จำเป็น)
- หลักการด้าน Access Control ที่ให้คนเข้าถึงข้อมูลได้ก็ต่อเมื่อ "จำเป็นต้องรู้" เพื่อทำงานของตัวเอง ไม่ใช่แค่เพราะมีสิทธิ์หรือตำแหน่งสูงพอ

## 2. นิยามตาม CISSP Glossary

> "Primarily associated with organizations that assign clearance levels to all users and classification levels to all assets; restricts users with the same clearance level from sharing information unless they are working on the same effort. Entails compartmentalization."

- ที่มา: [ISC2 CISSP Student Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary)

## 3. นิยามจากแหล่งอื่น

- **NIST (CNSSI 4009-2022, need-to-know determination):** "Decision made by an authorized holder of official information that a prospective recipient requires access to specific official information to carry out official duties."
- ที่มา: [NIST CSRC Glossary — need-to-know](https://csrc.nist.gov/glossary/term/need_to_know)

## 4. คำแปลด้วย GenAI

แปลนิยามจาก CISSP Glossary

- **Claude (Anthropic):** ใช้เป็นหลักในองค์กรที่กำหนดระดับสิทธิ์การเข้าถึง (Clearance) ให้ผู้ใช้ทุกคน และกำหนดระดับชั้นความลับ (Classification) ให้ทรัพย์สินทุกชิ้น โดยจำกัดไม่ให้ผู้ใช้ที่มีระดับสิทธิ์เท่ากันแบ่งปันข้อมูลกัน เว้นแต่จะทำงานในภารกิจเดียวกัน ซึ่งเป็นการแบ่งแยกข้อมูลออกเป็นส่วนๆ (Compartmentalization)
- **ChatGPT (OpenAI):** เกี่ยวข้องเป็นหลักกับองค์กรที่กำหนดระดับสิทธิ์การเข้าถึง (Clearance Level) ให้กับผู้ใช้ทุกคน และกำหนดระดับชั้นความลับ (Classification Level) ให้กับทรัพย์สินหรือข้อมูลทุกประเภท โดยจะจำกัดไม่ให้ผู้ใช้ที่มีระดับสิทธิ์การเข้าถึงเท่ากันสามารถแบ่งปันข้อมูลระหว่างกันได้ เว้นแต่จะทำงานในโครงการหรือภารกิจเดียวกัน ซึ่งแนวคิดนี้เกี่ยวข้องกับการแบ่งแยกข้อมูลออกเป็นส่วน ๆ (Compartmentalization)

## 5. Need-to-know ต่างจาก Least privilege อย่างไร

- **Least privilege:** ให้ "สิทธิ์" ทำสิ่งต่างๆ น้อยที่สุดเท่าที่งานต้องใช้ เช่น อ่านได้แต่แก้ไม่ได้
- **Need-to-know:** จำกัด "ข้อมูล" ที่เข้าถึงได้ให้เฉพาะเรื่องที่เกี่ยวกับงานของตัวเอง แม้จะมีระดับสิทธิ์สูงพอก็ตาม
- สองหลักการนี้มักใช้คู่กัน

## 6. ตัวอย่างในโลกความเป็นจริง

### ในชีวิตประจำวัน

- **โรงพยาบาล:** พยาบาลเปิดดูประวัติการรักษาได้เฉพาะคนไข้ที่ตัวเองดูแลอยู่ ถึงจะเป็นพยาบาลเหมือนกันก็เปิดดูประวัติคนไข้ของวอร์ดอื่นไม่ได้
- **ข้อมูลเงินเดือน:** ในบริษัท ฝ่ายบุคคลที่ดูแลเงินเดือนเท่านั้นที่เห็นเงินเดือนของพนักงาน หัวหน้าแผนกอื่นแม้ตำแหน่งสูงกว่าก็ไม่ได้เห็น

### ในชีวิตการทำงาน

- **นักพัฒนาซอฟต์แวร์กับข้อมูลลูกค้า:** โปรแกรมเมอร์ทำงานกับฐานข้อมูลทดสอบที่ไม่มีข้อมูลจริง จะเข้าถึงข้อมูลลูกค้าจริงได้ก็ต่อเมื่อต้องแก้ปัญหาที่เกี่ยวกับข้อมูลนั้นโดยตรง
- **โปรเจกต์ลับในองค์กร:** บริษัทที่พัฒนาสินค้าใหม่จะให้รู้รายละเอียดเฉพาะทีมที่ทำโปรเจกต์นั้น ทีมอื่นไม่รู้ แม้อยู่บริษัทเดียวกัน เพื่อลดโอกาสข้อมูลรั่วไหลจากคนใน (Insider Threat)

## แหล่งอ้างอิง

- [ISC2 CISSP Student Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary)
- [NIST CSRC Glossary — need-to-know](https://csrc.nist.gov/glossary/term/need_to_know)
