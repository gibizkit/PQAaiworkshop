---
name: maestro-tc-writer-executer
description: เขียนและรัน Maestro UI test (.yaml) สำหรับ Android และ iOS จาก Test Case (Excel / Jira / ข้อความ / requirement) รองรับ TH/EN ทุก selector เก็บ screenshot ทุก action + VDO ทุกครั้ง แล้วออก Execution Report (.xlsx) ที่ระบุ path ของผล + draft defect. ใช้ skill นี้ทุกครั้งที่ผู้ใช้พูดถึง maestro, mobile UI automation, "เขียน maestro", "แปลง TC เป็น yaml", "เขียน flow", "รัน maestro", "รัน test บน emulator / simulator", "สรุปผลรัน", "execution report", "draft defect จากผลรัน" หรือเปิดงานใน repo ที่มีโฟลเดอร์ android/tests หรือ ios/tests ของ maestro แม้จะไม่ได้เอ่ยชื่อ skill
---

# Maestro TC Writer / Executer

ใช้ได้กับทุกแอป: ข้อมูลเฉพาะแอป (appId, device, test data, label, gotcha ของแอป) อยู่ใน **CLAUDE.md ของโปรเจกต์** ส่วน skill นี้เป็นวิธีทำงานและมาตรฐาน

**ก่อนเริ่ม:** อ่าน CLAUDE.md ของโปรเจกต์ และ `references/screen-labels.md` ของโปรเจกต์ (ถ้ามี)
ถ้าข้อมูลที่จำเป็นยังไม่มี (appId ต่อ platform, device id, test data) → ถาม user อย่าเดา เพราะ test ที่เดา selector/data จะดูเหมือนผ่าน lint แต่รันไม่ผ่าน และเสียเวลามากกว่าถาม
โปรเจกต์ใหม่ที่ยังไม่มี CLAUDE.md → ดู `references/project-setup.md`

## W — เขียน

1. **วางแผนก่อนเขียน:** ทำตาราง `TC ID | module | ไฟล์ | Android | iOS | reuse | Auto/Manual` → รอ user ยืนยัน
   (ให้ user เห็นภาพรวม และจับ TC ที่ควรเป็น Manual ได้ตั้งแต่ต้น)
2. **Reuse ก่อนเขียนใหม่:** ค้นใน `<platform>/tests/` ถ้ามี step นั้นแล้ว → เรียกด้วย `runFlow` ไม่ copy ซ้ำ
3. **Platform:** แยกไฟล์ `android/tests/...` กับ `ios/tests/...` ใช้ชื่อไฟล์เดียวกัน
   - label / หน้าจอที่ต่างกัน → ดู screen-labels ถ้ายังไม่มี → dump หน้าจอจริง `maestro --device <id> hierarchy`
     หรือใส่ placeholder `<<SELECTOR: iOS - ชื่อปุ่ม>>` (lint จะเตือนให้กลับมาเติม)
   - ต่างกันแค่ 1-2 จุด → ใช้ `runFlow: when: platform: iOS` ในไฟล์เดียวได้
   - label ใหม่ที่ได้จากหน้าจอจริง → เติมลง screen-labels ของโปรเจกต์ด้วย
4. **2 ภาษาเสมอ** (แม้ user ไม่ได้สั่ง): selector ข้อความเป็น regex 2 ภาษา `"(Confirm|ยืนยัน)"` · ใช้ id ก่อนถ้ามี
   label ภาษาไหนยังเดา → `# TODO: label EN ยังไม่ได้ verify` และแจ้งในรายงาน
5. **หลักฐาน:**
   - `takeScreenshot: "{tc}_{NN}_{action}"` หลังทุก action และทุกครั้งที่เข้าหน้าใหม่ (NN = เลข step 2 หลัก)
   - VDO: ใช้ header ตาม `templates/test_template.yaml` (`onFlowStart` / `onFlowComplete` + guard `IN_FLOW`)
     `onFlowComplete` ทำงานแม้ test fail กลางทาง จึงได้ VDO ของเคส fail ด้วย ·
     flow (`flows/common/`) set `IN_FLOW: "true"` และอัด VDO เอง เพื่อไม่ให้ test ที่ถูกเรียกต่ออัดซ้อน
6. **กฎอื่น:**
   - module ใน `tests/` มีได้แค่ `1.onb 2.cor 3.sav 4.spd 5.bor 6.mkt 7.utl 8.oth` (ไม่มี folder SubFlow แยก)
   - ชื่อไฟล์ `{app}_{module}_{หัวข้อ}_{action}.yaml` ใน `tests/{n}.{module}/` · flow `{app}_flow_{ชื่อ}.yaml` ใน `flows/common/`
   - env default ใน tests เขียนแบบ `X: "${typeof X !== 'undefined' ? X : 'default'}"` เท่านั้น
     (env ของ subflow ทับค่าจาก flow — ถ้าเขียนค่าตรงๆ data จาก flow จะไม่ถูกใช้)
   - ตัวเลข/เงินใช้ regex เช่น `"-?[\\d,]+(\\.\\d{2})? (บาท|THB)"`
   - หลังเปลี่ยนหน้าใช้ `extendedWaitUntil` · ปุ่มที่อาจอยู่นอกจอใช้ `scrollUntilVisible` · ไม่ใช้ wait แบบตายตัว
   - ผลสำคัญ log ด้วย `evalScript: "${console.log('[RESULT] ...')}"`
   - ส่วนที่ Maestro ทำไม่ได้ (face scan, biometric จริง, OTP จริง) → ใส่ `# MANUAL: เหตุผล` ห้ามข้ามเงียบๆ
   - TC ที่ steps เหมือนกัน ต่างแค่ data → test เดียว ส่ง data ผ่าน `runFlow: env:`
7. **Lint ให้ผ่านก่อนส่งงาน:** `python3 <skill>/scripts/lint_maestro.py <ไฟล์หรือโฟลเดอร์>` (ERROR = ต้องแก้, WARN = ตรวจแล้วตัดสิน)
8. รายละเอียดมาตรฐานทั้งหมด (ตั้งชื่อ, header, ข้อยกเว้น 2 ภาษา, keypad screenshot, negative case) → `references/conventions.md`
   gotcha ของ Maestro ที่เจอบ่อย → `references/maestro-gotchas.md`

## E — รัน

1. เช็ค device: Android `adb devices` / iOS `xcrun simctl list devices booted` · ปิด Maestro Studio ก่อน (แย่ง device)
2. รันทีละ platform ทีละ TC ด้วย script (จัด folder ผลให้ตรงมาตรฐาน):
   `bash <skill>/scripts/run_tc.sh <android|ios> <device-id> <file.yaml> [ts]`
   ใช้ `ts` เดียวกันทุก TC ในรอบเดียวกัน → ผลอยู่ที่ `results/<ts>/<platform>/<tc>/`
   (screenshots, `{tc}.mp4`, `maestro.log`, `report.xml`)
3. **ตัดสินผลจาก** `report.xml` + `[RESULT]` ใน log + screenshot ·
   `stopRecording` fail เพราะ device หลุด ไม่ได้แปลว่า test fail → ดู screenshot ก่อน
4. Fail → แยกประเภท: `Script` (แก้ yaml) / `Env` (UAT ล่ม, device หลุด) / `Defect` (แอปผิดจริง) → draft defect เฉพาะ `Defect`
   เขียนการจัดประเภท + defect ลง `results/<ts>/notes.json` (รูปแบบอยู่ในหัว `scripts/build_report.py`)
5. **Report:** `python3 <skill>/scripts/build_report.py results/<ts> --story <StoryID>`
   → `results/<ts>/<StoryID>_ExecutionReport_<ts>.xlsx` (เวลาไทย) มี Summary / Result / Defect พร้อม path ของหลักฐานทุก TC
6. ปิดงานด้วยการแจ้งในแชท: **path ของ report** + สรุป Pass/Fail แยก platform + label ที่ยังเดา

## ห้าม

- กด action ที่ใช้ data ได้ครั้งเดียว (เช่น consent) ตอนสำรวจหน้าจอ ถ้ายังไม่ได้รับอนุญาต
- แก้ / ย้ายไฟล์ระหว่างที่ maestro กำลังรัน (subflow ถูกโหลดตอนเรียก → path พัง)
- บอกว่า PASS ทั้งที่ยังไม่ได้รันจริง · บอกว่า iOS ผ่าน จากผลที่รันบน Android
