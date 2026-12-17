# UAT × AI Co-Creator Playbook (v3)

คู่มือ workshop ของทีม UAT: เวลาเราหมดไปกับอะไร และ AI จะเป็นเพื่อนร่วมงานตรงไหนได้บ้าง
เปิด `index.html` แล้วลองทำตามได้เอง ทุกขั้นมีปุ่ม **Copy prompt** ไปวางใน Claude หรือ Fah

## เปิดดู
- **ออนไลน์:** เปิด GitHub Pages ของ repo นี้ (Settings → Pages → Deploy from branch `main` / root)
- **ในเครื่อง:** ดับเบิลคลิก `index.html` หรือรัน `python3 -m http.server` แล้วเปิด http://localhost:8000

## ในหน้ามีอะไร
| ข้อ | หัวข้อ | เวลา |
|---|---|---|
| 1 | Future Way of Work: AI Co-Creator | 09:05–09:15 |
| 2 | Our Test Activities and Task (ข้อมูล timesheet ม.ค.–มิ.ย. 2026) | 09:15–09:30 |
| 3 | AI Co-Creator in QA · flow input → output | 09:30–09:45 |
| 4 | Discord Prep · join PQA EXPERTs, ขอห้อง, สร้าง thread, tag @FAH | 09:45–10:05 |
| – | Break | 10:05–10:15 |
| 5 | **Workshop: 7 ขั้น + Coverage Check (HITL) หลัง 2.1 และหลัง 2.2 พร้อม prompt, ไฟล์ input และตัวอย่าง output** | 10:15–11:25 |
| 6 | Prompt vs. Skill · ทำไมต้องมี skill และลองเรียก `/uat-test-lead` ใน Discord | 11:25–11:35 |
| 7 | Team Goal · TO-BE task summary | 11:35–11:45 |
| – | การบ้าน: Brainstorm ฝากไปคิด (อยู่ท้ายหัวข้อ Team Goal) | – |

ลิงก์ตรงไปแต่ละขั้นของ workshop ได้ เช่น `index.html#ws3` (Test Design + CR)
`#ws1` Planning · `#ws2` Design · `#ws2r` Coverage Check (HITL) · `#ws3` Design + CR · `#ws3r` CR Coverage Check (HITL) · `#ws4` Data Prep · `#ws5a` Execution (Adhoc) · `#ws5` Execution · `#ws6` Defect · `#ws7` Report

## ไฟล์
```
index.html                 หน้า playbook (ไฟล์เดียว ไม่ต้อง build)
files/inputs/              ไฟล์ input ของ workshop (mock story MOCK-101)
files/examples/            ตัวอย่าง output ที่ AI ทำไว้ ใช้เทียบผล
files/skills/              skill uat-test-lead, maestro-tc-writer-executer, uat-progress-email-draft (zip สำหรับติดตั้ง + SKILL.md)
files/templates/           template รายงาน (UAT Daily Report v2, UAT Regression Report v1)
files/tools/               เครื่องมือที่ใช้ในงานจริง (install_bookmarklet.html สำหรับขั้น Report)
files/discord/             ภาพประกอบขั้น Discord Prep
```

## กติกา
- ทุกไฟล์เป็น **mock** ไม่มีข้อมูลลูกค้า ชื่อคน หรือลิงก์ภายใน
- ใช้เฉพาะ AI tool ที่องค์กรอนุมัติ ห้ามใส่ PII เลขบัญชี ข้อมูล production หรือ credential ลงใน prompt
- AI ร่าง คนตรวจและตัดสินใจทุกครั้ง

## เพิ่ม prompt ของตัวเอง
แก้ `index.html` ในส่วน `<section id="s5">` หรือเปิด issue / PR แนบ prompt ที่ใช้ได้ผล พร้อม input ตัวอย่างที่เป็น mock

## Version
- **v3 (พ.ย. 2026)** รวม Playbook v2 กับสไลด์ Workshop v2 ล่าสุด: agenda ใหม่, ส่วน Workshop พร้อม prompt ให้ copy, Team Goal 4 กลุ่ม
- v2 (15 พ.ย. 2026) Playbook ฉบับ facilitator
