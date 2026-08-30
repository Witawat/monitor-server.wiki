# Troubleshooting — คู่มือแก้ปัญหา

> รวมอาการ/ปัญหาที่เจอบ่อย + วิธีแก้ สำหรับทั้ง server, agent และ WebUI

## ตารางแก้ปัญหาด่วน

| อาการ | สาเหตุ/วิธีแก้ |
|-------|----------------|
| เข้า WebUI ไม่ได้ | server ไม่ได้รัน / ตรวจ `http://<host>:<port>` + logs |
| login ผิด | ตรวจ `admin_pass_hash` (bcrypt) — gen ใหม่: `python -m server.webui.auth --hash "..."` หรือเปลี่ยนผ่าน UI (ตั้งค่า → เปลี่ยนรหัสผ่าน) |
| agent push ไม่ทำงาน | ตรวจ `--server` และ `--token` ถูก (token จากหน้า ตั้งค่า) |
| agent ไม่สามารถ connect | server ต้อง `host="0.0.0.0"` + เปิด firewall port |
| host แสดงออฟไลน์ | ไม่มี push เกิน `offline_timeout_sec` — ตรวจ agent ยังรันอยู่ |
| host_id/queue อยู่ใต้ exe | agent exe เก็บ state ข้าง exe — อย่าลบไฟล์ `host_id`/`queue.json` |
| ไม่มี alert ตามที่ตั้ง | ตรวจ `duration` + metric name ต้องตรงรายการ (cpu_percent, memory.percent...) |
| ลง service ไม่ได้ (Windows) | ต้องติดตั้ง **NSSM** ก่อน อยู่ใน PATH |
| รันแล้วหน้า WebUI ไม่เปิด | ลองเปิดเอง `http://127.0.0.1:<port>/` หรือเพิ่ม `--no-browser` เพื่อลดข้อผิดพลาด |
| port ที่เฝ้าแสดงปิดผิด | agent ใช้ `127.0.0.1` — บริการที่ bind เฉพาะที่อยู่ (ไม่ใช่ localhost/all) จะไม่เห็น |
| Linux: `error: GLIBC_2.xx not found` | binary เก่า (≤ v0.3.2 ต้อง glibc 2.39+) — ใช้ binary จาก **v0.3.3+** (glibc 2.28+) |

## ตรวจเบื้องต้นเสมอ

```powershell
# 1. server ยังรันอยู่ไหม? (health check ไม่ต้อง auth)
curl http://127.0.0.1:18080/api/health
# → {"status":"ok"}

# 2. server ฟังอยู่ที่ไหน?
# config.toml → [server] host = "127.0.0.1" (default)
# ⚠️ ถ้า agent อยู่เครื่องอื่น host ต้องเป็น "0.0.0.0" ไม่งั้น connect ไม่ได้

# 3. host ขึ้นในระบบหรือยัง?
curl http://127.0.0.1:18080/api/v1/hosts
```

## ปัญหา Agent

### agent push ไม่ทำงาน / ส่งข้อมูลไม่ได้

1. ตรวจ token ถูกต้อง — สร้างใหม่ได้ที่ WebUI **ตั้งค่า → Agent Token** (token แสดงครั้งเดียว ต้องคัดลอกตอนสร้าง)
2. ตรวจ `--server` ชี้ถูก + ถึงได้จากเครื่อง agent (ถ้าอยู่คนละเครื่อง: server ต้อง `0.0.0.0` + firewall เปิด port)
3. รัน agent หน้า console (foreground) เพื่อดู error จริง:
   ```powershell
   monitor-agent.exe --server http://127.0.0.1:18080 --token <TOKEN> --interval 15
   ```

### agent เป็น service แต่ไม่ส่งข้อมูล

- Windows (NSSM): ตรวจ service ยังรันอยู่ — `services.msc` → MonitorAgent
- Linux (systemd): `systemctl status monitor-agent` + `journalctl -u monitor-agent -e`
- หลัง `--install` agent อ่าน config จาก `agent.cfg` ข้าง exe — ตรวจไฟล์มีค่า `server`/`token` ถูก

### host แสดง "ออฟไลน์" ทั้งที่ agent รันอยู่

- offline = ไม่มี push เกิน `offline_timeout_sec` (default 60 วิ)
- ตรวจเวลาเครื่อง agent/server ตรงกัน (clock skew อาจทำให้ last_seen เพี้ยน)
- ตรวจ agent รันด้วย token ถูก host (push ด้วย token อื่นจะไปขึ้น host ใหม่)

### เปลี่ยนค่าแล้ว agent ไม่เปลี่ยน (remote config)

- Remote config ที่ตั้งใน WebUI (แก้ไขค่า Host) จะถูก **pull ในรอบถัดไปของ agent** (ไม่ restart) — รอ 1–2 รอบ
- ค่าที่แสดงใน modal คือ `desired_config` ที่ตั้งล่าสุด ไม่ใช่ค่าที่ agent รันอยู่จริง

## ปัญหา WebUI / Login

### login ไม่ได้ / ติด 429

- Rate limit: `login_rate_per_min` (default 5/นาทีต่อ IP) + `login_global_per_min` (default 30 รวมทุก IP)
- รอ 1 นาที แล้วลองใหม่; ดูประวัติใน **ตั้งค่า → ประวัติการเข้าสู่ระบบ**
- ลืมรหัสผ่าน: gen hash ใหม่แล้วใส่ config:
  ```powershell
  python -m server.webui.auth --hash "รหัสผ่านใหม่"
  ```

### รันครั้งแรกไม่เห็นรหัสผ่าน admin

- exe: ครั้งแรกที่รันจะ **พิมพ์รหัสผ่าน admin ที่ console** + auto-fill หน้า login (ดูได้ที่ `GET /api/v1/auth/setup` ก่อน login สำเร็จ)
- dev: รหัสผ่านอยู่ใน `[webui] admin_pass_hash` ของ `config.toml`

## ปัญหา Alert / Notify

| อาการ | วิธีแก้ |
|-------|--------|
| alert ไม่ trigger | ตรวจ metric name ตรง (cpu_percent, memory.percent, disk.percent...) + `duration` (ต้องเกินต่อเนื่อง) |
| notify ไม่ส่ง | ตรวจหน้า ตั้งค่า → การแจ้งเตือน: ช่องทางต้อง **เปิดใช้งาน** + badge "พร้อมใช้งาน"; กด **ทดสอบ** ก่อน |
| webhook ใช้ไม่ได้ | ตรวจ URL รับ POST ได้ (server ฝั่ง webhook ต้องตอบ 2xx) |
| telegram ไม่ส่ง | Bot Token ถูก? chat_id ถูก? — ใช้ปุ่ม **"ดึง Chat ID อัตโนมัติ"** (ต้องเคยแชทกับบอท ≥ 1 ครั้ง) |
| host-down ไม่แจ้ง | host-down trigger เมื่อไม่ push เกิน `offline_timeout_sec` — ตั้งกฎ host-down ไว้หรือยัง (ถ้า config มี `[alerting]` host-down rule) |

## ปัญหา Build / รัน exe

| อาการ | วิธีแก้ |
|-------|--------|
| exe รันแล้ว data/logs อยู่คนละที่ | exe resolve ไฟล์**ข้างตัว exe** เสมอ (`dist\`) — ดูโฟลเดอร์ข้าง `monitor-server.exe` |
| รัน `python run.py` แล้วหา config ไม่เจอ | dev path อ่าน `./config.toml` รากโปรเจกต์ — คัดลอกจาก `config.example.toml` |
| build แล้ว exe เปิดไม่ขึ้น | รันจาก cmd ตรงเพื่อดู error; ลอง `scripts\test_exe.bat` ตรวจ 13 ข้ออัตโนมัติ |
| Linux binary รันไม่ได้ (GLIBC) | ใช้ binary จาก Release v0.3.3+ (manylinux_2_28 = glibc 2.28+) — รองรับ Ubuntu 20.04+, Debian 11+, RHEL/Rocky/Alma 8+ |

## ยังแก้ไม่ได้?

1. ดู log: `logs/` ข้าง exe (server) — `agent.log` (agent)
2. ลอง `scripts\test_exe.bat` — ทดสอบ exe ครบทุกอย่างอัตโนมัติ (health/WebUI/API/agent push)
3. เปิด issue ที่ https://github.com/Witawat/monitor-server/issues พร้อมแนบ: version, OS, config (ลบ token/secret), log ที่เกี่ยวข้อง