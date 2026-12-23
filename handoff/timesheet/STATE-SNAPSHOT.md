# STATE-SNAPSHOT — สถานะระบบจริง (ตรวจเมื่อ 2026-12-23 เว้นแต่ระบุ)

## Repo / การ deploy
- GitHub: `tnatchanon03-hub/Timesheet-app` · เว็บจริง: GitHub Pages จาก branch `main` → https://tnatchanon03-hub.github.io/Timesheet-app/
- `main` ล่าสุด: `3d1b042` (merge PR #7 widget-icons ของงานอื่น) · งาน Timesheet ล่าสุด: `56458f2` "Sync per day across devices, newest edit wins" (PR #6 merged)
- Branch ที่ Claude Code ใช้: `claude/trusting-dirac-hx7y3e` (PR #1–#6 มาจากที่นี่)
- PR: #1 data-loss fix + เปิดเดือนล่าสุด · #2 Google Sheets sync · #3 ฝังข้อมูล + หมายเหตุ + แก้ ส.ค. · #4 redesign 4 ธีม/โลโก้/ลงเวลาด่วน/CSV · #5 แถบเตือนสำรอง · #6 ซิงก์ทีละวัน
- วิธีดึงโค้ด: `git clone` repo หรืออ่านไฟล์จาก GitHub (ไม่ต้อง ship โค้ดใน handoff)

## ไฟล์ใน repo
| ไฟล์ | หน้าที่ |
|---|---|
| index.html | แอพทั้งหมด (~1,840 บรรทัด, HTML+CSS+JS ไฟล์เดียว) ชื่อบนชีต "Name : ณัฐชนน ตันโสรัจประเสริฐ" |
| service-worker.js | network-first, `CACHE_NAME = timesheet-cache-v15`, ข้าม request ข้ามโดเมน |
| manifest.json | PWA, สีพื้น #f4f5f6 |
| logo.png | โลโก้บริษัท 900x324 บนหัวชีต |
| icon-192.png / icon-512.png | ไอคอนแอพ |
| google-apps-script/Code.gs | Web app: `doGet` คืนทุกคีย์, `doPost` upsert; `SECRET = 'CHANGE_ME'` ใน repo (ค่าจริงอยู่ใน Apps Script ของผู้ใช้เท่านั้น) |
| SYNC_SETUP.md | คู่มือตั้งค่าซิงก์ภาษาไทย |
| widget-icons/ | **ของงานอื่น** (ไอคอน widget Site Photo Log, PR #7) ไม่เกี่ยวกับ Timesheet ห้ามลบ |

## ข้อมูลในเครื่อง (localStorage, mirror ใน IndexedDB `timesheet_idb_backup`)
- `timesheet_YYYY_M` (M เริ่มที่ 0: `timesheet_2026_11` = ธ.ค. 2026) → `{prevStart, prevEnd, noteColor, noteText, mt?, days:{ "1":{in,out,note,t?} }}`
  - `prevStart/prevEnd` = วันท้ายเดือนก่อนที่รวมในชีตนี้ (ปกติ 27–31) ค่าของวันพวกนั้นเก็บใน**คีย์ของเดือนก่อน**
  - `t` = เวลาที่แก้วันนั้น (ms), `mt` = เวลาที่แก้ค่าตั้งค่าชีต (ตั้งแต่ PR #6)
- อื่นๆ: `timesheet_settings` (ค่าแรง), `timesheet_default_range`, `ts_theme`, `ts_punch_round`, `ts_last_month`, `ts_sync_config` {url, secret}, `ts_sync_dirty`, `ts_sync_last_ok`, `ts_sync_watch_since`, `ts_seed_v1`, `ts_fix_v1`

## กลไกซิงก์ (ตั้งแต่ PR #6)
- `syncNow()` = ดึง (GET) → `mergeMonth` ทีละวัน (t มากกว่าชนะ; ข้อมูลเก่าไม่มี t: ถ้าเครื่องนี้ dirty ใช้ของเครื่องนี้แล้วเติมช่องว่างจากคลาวด์ ไม่งั้นใช้ของคลาวด์) → ส่ง (POST) คีย์ที่ dirty
- เรียกเมื่อ: เปิดแอพ, กลับมาที่แอพ (visibilitychange), online, 1.5 วิหลังแก้, ทุก 60 วิ (ข้ามถ้ากำลังโฟกัส input)
- ปิด/สลับแอพ: `saveData()` + POST แบบ keepalive (ไม่ดึงก่อน)
- `autoSaving = true` ตอนแอพเซฟเอง → ไม่ mark dirty (กันข้อมูลตั้งต้นทับคลาวด์)
- แถบเตือน `#syncWarn` (PR #5): ไม่มี config หรือ "สำรองครบ" ล่าสุดเกิน 2 วัน

## Google Sheet (ข้อมูลคลาวด์)
- ไฟล์ Drive "Timesheet Data" (เจ้าของคือผู้ใช้) แท็บ `data` (key | value | updatedAt) และแท็บอ่านง่าย `ตารางเวลา` (วันที่ | เวลาเข้า | เวลาออก)
- เนื้อหา ณ 2026-12-19: ก.ค., ส.ค., ก.ย. ครบ · ต.ค. 1–3 · **ต.ค. 4 – พ.ย. 26 ไม่มี** · พ.ย. 27–30 และ ธ.ค. 1–18 (ธ.ค. 18 มีแค่เข้า 08:40)
- ประวัติเวอร์ชันชีต: 2026-10-03 แล้วกระโดดไป 2026-12-16 (เครื่องเก่าไม่เคยซิงก์ช่วงนั้น)
- Web app URL และ SECRET จริง: **ไม่ได้บันทึกไว้ที่ไหนในแชท/repo** (อยู่ใน Apps Script ของผู้ใช้ → Deploy → Manage deployments)

## วิธีทดสอบที่ใช้ (Claude Code)
- Chromium + Playwright (`require('playwright')`), เปิด `file:///…/index.html`, mock `https://script.google.com/**` ด้วย `page.route`
- สคริปต์ทดสอบเก่าอยู่ใน scratchpad ชั่วคราวของ session เดิม (หายแล้ว) — ต้องเขียนใหม่ถ้าจะใช้: จำลอง 2 context = 2 เครื่อง + object คลาวด์ร่วม
