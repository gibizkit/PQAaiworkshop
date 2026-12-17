---
name: uat-defect-docx
description: ร่าง UAT Defect เป็นไฟล์ Word (.docx) จากผลรันที่ Fail — 1 defect ต่อ 1 ไฟล์ เรียงหัวข้อแบบหน้า Jira (ตารางหัว, Description, Actual | Expected, Attachments, Notes) ฝัง screenshot หลักฐานในไฟล์ แล้วออก TriageSummary.docx (ตาราง triage, JQL หา duplicate, retest checklist, แถว Script/Env ที่ไม่ได้ log). รับผลได้ทั้งจาก Maestro (results/<ts>/, ExecutionReport.xlsx, notes.json) และจากการรัน adhoc (โฟลเดอร์ screenshot + สรุปผล). ใช้ skill นี้ทุกครั้งที่ผู้ใช้พูดถึง "draft defect", "ร่าง defect", "เขียน defect", "log defect", "defect docx", "triage summary", "สรุป defect จากผลรัน", "ทำ defect จาก execution report" หรือส่งผลรันที่มีแถว Fail มาแล้วอยากได้เอกสาร defect แม้ไม่ได้บอกว่าเป็น Word
---

# UAT Defect → .docx

ร่าง defect ให้ tester ตรวจแล้วเอาไป log ใน Jira เอง ไฟล์นี้เป็น **draft** เสมอ: skill นี้ไม่สร้าง issue ใน Jira เอง
เพราะการ log เป็นงานที่คนต้องยืนยัน severity และเช็ค duplicate ก่อน

งานแบ่งเป็น 2 ส่วน: **คุณ** อ่านผลรัน ดูรูป และเขียน `defects.json` ส่วน **script** สร้าง docx ให้หน้าตาเหมือนกันทุกครั้ง
แยกแบบนี้เพื่อให้เวลาไปอยู่ที่การตัดสินใจ (อะไรคือ defect, รูปไหนเห็นอาการ) ไม่ใช่การจัด format

## 1 · หาแหล่งผลรัน

| เจออะไร | แหล่ง | ทำอย่างไร |
|---|---|---|
| `results/<ts>/` หรือ `*_ExecutionReport_<ts>.xlsx` | Maestro | อ่านชีต Result, `report.xml`, `[RESULT]` ใน `maestro.log`, `results/<ts>/notes.json` · output ไว้ที่ `results/<ts>/defects/` |
| โฟลเดอร์ screenshot + สรุปผล (.md) จากการรันมือ / adb | Adhoc | อ่านสรุปผล และเปิดรูปในโฟลเดอร์ · output ไว้ที่ `<โฟลเดอร์ผลรัน>/defects/` |
| ไม่มีทั้งสองอย่าง | ไม่มีหลักฐาน | ช่องรูปเขียน "ไม่พบผลรัน" และรายชื่อไฟล์ที่ต้องแนบ ห้ามเดา path |

## 2 · เลือกแถวที่จะ log

- log เฉพาะ Fail ที่ประเภท = **Defect** (แอปทำงานผิดจริง)
- `Script` (test เขียนผิด) / `Env` (UAT ล่ม, device หลุด) / `Test Data` (data ไม่ถูก) → ไม่ log แต่ใส่ใน `not_logged` ของ Triage พร้อมเหตุผล
- ถ้ายังสรุปไม่ได้ว่าเป็น Defect หรือ Test Data (เช่น "ไม่พบบัญชีปลายทาง" แต่ยังไม่รู้ว่าบัญชีมีจริงไหม) → log เป็น draft
  ใส่ `pending_note` บอกว่ารอยืนยันอะไร และถ้าผลออกมาไม่ใช่ defect ให้ทำอะไร
- มี control check ไหม (เช่น ลองบัญชีอื่นแล้วผ่าน) → ใส่ใน notes เพราะช่วยตัดว่าไม่ใช่ระบบล่ม

## 3 · เลือกรูป (สูงสุด 3 รูปต่อ defect โดยรูปสุดท้าย น่าจะเป็นรูปที่เป็น defect) 

**เปิดดูรูปจริงทุกรูปก่อนเลือก** ชื่อไฟล์บอกได้แค่ step แต่บอกไม่ได้ว่ารูปนั้นเห็นอาการไหม

- Maestro: `screenshot-❌-*.png` ก่อน ถ้าไม่มีใช้ `{tc}_{NN}_*.png` ของ step สุดท้ายก่อน fail
- ลำดับที่เล่าเรื่องได้ดี: ก่อนกด (input ถูก) → อาการ (error/popup) → ยืนยันซ้ำ (retry ได้ผลเดิม)
- ใช้รูปของ platform ที่ log เท่านั้น (defect AND ห้ามใช้รูป iOS)
- ทุกรูปมี caption สั้นๆ บอกว่าเห็นอะไร

## 4 · เขียน defects.json

รูปแบบเต็มดู `assets/example-defects.json` (เคสจริง: โอนเงินแล้วไม่พบบัญชีปลายทาง) หลักการ:

- **Title:** `[UAT][E2E][<Tribe>][<AND|iOS>][<Feature>] อาการ – เงื่อนไข`
- **ไม่เดา:** ข้อมูลที่ไม่มีใน input (version, tester, team, tribe, project key, fix version, rule v2) ใส่ `<กรอก ...>`
  เพราะ defect ที่มีข้อมูลผิดทำให้ dev เสียเวลาไล่ผิดทาง แย่กว่าช่องว่างที่ tester เห็นแล้วเติมเอง
- **Severity:** แนะนำ + เหตุผล 1 บรรทัด (ผลกระทบต่อ user และจำนวน TC ที่ blocked)
- **Steps:** ทำซ้ำได้ ไม่ข้าม step ใส่ค่าที่กรอกจริง
- **Expected:** อ้าง rule v2 / CR # แบบคำต่อคำ ถ้าไม่ได้แนบ requirement ให้อ้าง expected ของ TC และใส่ `<กรอก rule ...>`
- **Notes:** ข้อสังเกตเป็นข้อเท็จจริงที่เห็น ห้ามเดา root cause
- **Log:** ถ้าคัด log / API response มา ตัด token, authorization, cookie, password ออกก่อน (script จะ mask ให้อีกชั้น)
- **ชื่อไฟล์:** `<Story>_05_DEF-<NN>_TC-<xx>_<yyyymmddhhmm>.docx` และ `<Story>_05_TriageSummary_<yyyymmddhhmm>.docx`
  (เวลาไทย `TZ=Asia/Bangkok date +%Y%m%d%H%M` · ไม่มี Story ID ให้ถาม user หรือใช้ `MOCK-101`)

## 5 · สร้างไฟล์

```bash
node <skill>/scripts/build_defect_docx.js <defects.json> <output-dir>
```

- ต้องมี npm `docx`: ถ้า require ไม่เจอ → `cd <scratch> && npm init -y && npm install docx` แล้วรันด้วย `NODE_PATH=<scratch>/node_modules`
- script ฝังรูปกว้าง 6 ซม. (คำนวณความสูงตามสัดส่วนรูปจริง) ใส่ชื่อไฟล์ + caption ใต้รูป และสร้าง TriageSummary ให้ถ้ามี `triage` ใน json


## 6 · แจ้ง user

- path ของทุกไฟล์ + defect แต่ละใบสั้นๆ (title, severity, TC ที่ blocked)
- ช่อง `<กรอก ...>` ที่ต้องเติมเอง
- สิ่งที่ยังไม่ได้ verify (เช่น ไม่ได้เปิดดูหน้าตาเพราะไม่มี LibreOffice, defect ที่รอยืนยัน data)
- ไม่ได้ log ใน Jira ให้ (ถ้า user ขอ log ให้ถามยืนยันก่อน และต้องมี connector ที่สร้าง issue ได้)
