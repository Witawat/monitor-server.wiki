# Installation — คู่มือการติดตั้งและใช้งาน

> ครอบคลุมการติดตั้ง/ตั้งค่า/ใช้งานระบบ monitor server — ประกอบด้วย **server** (central collector + WebUI), **agent** (client บนเครื่องที่ถูก monitor), และ **WebUI** (dashboard)

## Quick Start (เริ่มต้นเร็ว)

### 1. เริ่ม server

```powershell
# (Windows) จากโฟลเดอร์โปรเจกต์
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
python run.py --config config.toml
```

เปิด browser ที่ `http://127.0.0.1:18080` → login ด้วย `admin` + รหัสผ่านใน config.

> 💡 ถ้ารัน **exe** (server): ครั้งแรกที่รันถ้ายังไม่มี config จะสร้าง `config.toml` อัตโนมัติ + พิมพ์รหัสผ่าน admin (เช่น `admin / <random>`)

### 2. ได้ token จาก WebUI

1. Login เข้า WebUI
2. ไปที่ **ตั้งค่า → Agent Token → สร้าง token** → ใส่ `host_id` (เช่น `web-01`)
3. คัดลอก token (แสดงครั้งเดียว)

### 3. ติดตั้ง agent

> ใช้ **`monitor-agent.exe`** ที่ build (ใน `dist\`) — คนได้แค่ exe ก็ใช้ได้เลย (ไม่ต้องมี python). รันจากโฟลเดอร์เดียวกับ exe → `agent.cfg` เขียนข้าง exe.

```powershell
# ติดตั้งเป็น service อัตโนมัติ (เขียน agent.cfg ข้าง exe + สร้าง service ให้เอง: NSSM/systemd)
monitor-agent.exe --install --server http://127.0.0.1:18080 --token <TOKEN> --interval 15 --ports 80:web,443:https --watch nginx

# หรือรันตรง ๆ (foreground)
monitor-agent.exe --server http://127.0.0.1:18080 --token <TOKEN> --interval 15

# ลบ service
monitor-agent.exe --uninstall
```

**Linux** (binary จาก GitHub Releases — glibc 2.28+):
```bash
chmod +x monitor-agent
sudo ./monitor-agent --install --server http://127.0.0.1:18080 --token <TOKEN> --interval 15
# ลบ service
sudo ./monitor-agent --uninstall
```

## ติดตั้งและรัน Server

### โหมด dev (จากโค้ด)

```powershell
python run.py --config config.toml
# หรือ
python -m server.main --config config.toml
```

> 💡 เมื่อรัน server แล้ว **เปิด WebUI ใน browser อัตโนมัติ** — ถ้าไม่อยากเปิด ใส่ `--no-browser` ท้ายคำสั่ง

### โหมด exe (build แล้ว) — แนะนำสำหรับ production

```powershell
# รัน exe (ไม่ต้อง --config — อ่าน config.toml ข้าง exe อัตโนมัติ, เปิด WebUI ใน browser)
monitor-server.exe
# ไม่เปิด browser อัตโนมัติ
monitor-server.exe --no-browser
# ระบุ config ตำแหน่งอื่น (ไม่ค่อยต้องทำ — ปกติข้าง exe)
monitor-server.exe --config "D:\path\config.toml"
```

**ไฟล์ runtime อยู่ข้าง exe**: `config.toml` + `data/` + `logs/` ถูกสร้าง/ใช้**ข้างตัว exe** (resolve ข้าง `dist\` เสมอ ไม่ใช่ cwd ไม่ต้อง `cd` ไปที่อื่น) — ครั้งแรกที่รันถ้ายังไม่มี config จะสร้าง default + พิมพ์รหัสผ่าน admin.

**Linux** (binary จาก GitHub Releases — glibc 2.28+):
```bash
chmod +x monitor-server
./monitor-server                # หรือ ./monitor-server --no-browser
```

### เปลี่ยนรหัสผ่าน admin

```powershell
# gen hash
python -m server.webui.auth --hash "รหัสผ่านใหม่"
# เอา hash ไปใส่ [webui] admin_pass_hash ใน config.toml แล้ว restart
```

หรือเปลี่ยนผ่าน UI: หน้า **ตั้งค่า → เปลี่ยนรหัสผ่าน** (มีผลทันที ไม่ restart)

## ติดตั้งและรัน Agent

Agent คือตัวที่ติดตั้งบน **เครื่องที่ถูก monitor** — เก็บ metric แล้ว push ไป server.

### Arguments (flags)

| Flag | หน้าที่ | ตัวอย่าง |
|------|--------|---------|
| `--server` | URL ของ server (บังคับ) | `http://127.0.0.1:18080` |
| `--token` | agent token จาก WebUI (บังคับ) | `<TOKEN>` |
| `--interval` | รอบเก็บข้อมูล (วินาที) | `15` |
| `--watch` | service/process ที่เฝ้าดู | `nginx,mysql` |
| `--ports` | TCP port ที่เฝ้าดูว่าเปิด/ปิด | `80:web,443:https` |
| `--max-batch` | จำนวน snapshot สูงสุดต่อ request (default 100) | `100` |
| `--install` | ติดตั้งเป็น service + เขียน agent.cfg | — |
| `--uninstall` | ลบ service | — |
| `--config` | ชี้ไฟล์ agent.cfg | `agent.cfg` |

**env ทางเลือก**: `MONITOR_SERVER_URL` / `MONITOR_TOKEN` / `MONITOR_INTERVAL` / `MONITOR_PORTS` / `MONITOR_WATCH`

### วิธีรัน

```powershell
# ── PRODUCTION (exe ที่ build — ใช้ได้แม้ไม่มี python) ──
# 1) รันตรง ๆ (foreground)
monitor-agent.exe --server http://127.0.0.1:18080 --token <TOKEN> --interval 15

# 2) รัน+เฝ้าดู service และ port
monitor-agent.exe --server http://... --token <TOKEN> --watch nginx,postgres --ports 80:web,443:https

# 3) ติดตั้งเป็น service (เขียน agent.cfg ข้าง exe + สร้าง service) — แนะนำ
monitor-agent.exe --install --server http://... --token <TOKEN> --interval 15 --ports 80:web,443:https --watch nginx

# ── DEV (มีซอร์สโค้ด) ใช้ python แทน monitor-agent.exe ──
python -m agent.agent --server http://127.0.0.1:18080 --token <TOKEN> --interval 15
python -m agent.agent --install --server http://... --token <TOKEN> --interval 15
```

**การอ่าน config**: หลัง `--install` เขียน `agent.cfg` **ข้าง exe** ไว้ — รัน `monitor-agent.exe` (ไม่มี args) จะอ่านจากไฟล์อัตโนมัติ.

> ลำดับความสำคัญ: `--server/--token` (arg) > `MONITOR_*` (env) > `agent.cfg` (ไฟล์) > default
> ⚠️ ไฟล์ `agent.cfg` + `host_id` + `queue.json` ถูกเขียน**ข้าง exe** — ไม่ลบไฟล์พวกนี้ถ้ายังต้องการให้ agent จำตัวตน/queue ต่อ

## ใช้งาน WebUI

เข้าที่ `http://<server>:18080` แล้ว login. มี 4 section (หน้าเดียวเลื่อนยาว):

| เมนู | เนื้อหา |
|------|--------|
| Fleet | ภาพรวม host ทั้งหมด (การ์ด + OS icon + สถิติ) |
| Host | รายละเอียดรายเครื่อง (KPI, กราฟ, ports, services, alert) |
| Alerts | กฎ alert + ประวัติ + ack |
| ตั้งค่า | Agent Token + ข้อมูล server + notifier |

### Fleet (ภาพรวม)

- **การ์ด host**: ชื่อ + OS icon + badge ออนไลน์/ออฟไลน์ + CPU/RAM/Disk + net + uptime + sparkline + เตือน service หยุด
- **สถิติด้านบน**: จำนวนเครื่อง / ออนไลน์ / ออฟไลน์ / Linux / Windows
- **กรอง**: ทั้งหมด / ออนไลน์ / ออฟไลน์ + ค้นหา + tag filter (`#prod` ฯลฯ)
- **+ เพิ่มเครื่องใหม่**: วิซาร์ดระบุค่า agent (host_id / interval / watch / ports / max-batch) → สร้าง token + พิมพ์คำสั่งให้คัดลอกไปรันบนเครื่องนั้น
- **คลิกการ์ด** → ไปที่รายละเอียด host นั้น

### Host (รายละเอียดรายเครื่อง)

- เลือก host จาก **dropdown** (หรือคลิกการ์ดใน Fleet)
- **แก้ไขค่า Host** (ปุ่ม "แก้ไข"): modal แก้ชื่อ (hostname) + tags + ค่า agent ระยะไกล (interval/watch/ports/max_batch) — agent pull ค่าใหม่ในรอบถัดไป (ไม่ restart) + ปุ่มลบ host
- **Realtime อัตโนมัติ**: KPI / services / ports / กราฟ **อัปเดตเองทุก ~5 วิ** (range 1h/6h) หรือ 1 นาที (range กว้าง)
- **KPI**: CPU / RAM / Disk / Uptime (สีเปลี่ยนตาม threshold: ≥80 เหลือง, ≥90 แดง)
- **Alert ล่าสุด**, **Services** (badge ทำงาน/หยุด), **Ports** (badge ● เปิด / ○ ปิด)
- **กราฟ (Chart)**: เลือก metric จาก chip (หลายตัวได้ ต้องหน่วยเดียวกัน) + range (1h/6h/1d/7d/30d/45d)
- **export CSV** / **ตั้ง tags**: ปุ่มด้านบนขวา

### Alerts

ดูหน้า [[Alerting]] — 2 แท็บ: **กฎ** (rules) และ **ประวัติ** (history)

### ตั้งค่า

- **ข้อมูล Server**: version / host:port / data_dir / log_dir / host_count / rate_limit / retention / rollup
- **Agent Token**: gen token (host_id → สร้าง → คัดลอก แสดงครั้งเดียว) + revoke
- **ประวัติการเข้าสู่ระบบ**: ทุกความพยายาม login (สำเร็จ/ล้มเหลว/ถูกจำกัด) บันทึกใน DB
- **เปลี่ยนรหัสผ่าน**: รหัสผ่านปัจจุบัน + ใหม่ 2 ครั้ง → บันทึก (มีผลทันที)
- **การแจ้งเตือน (Webhook / Telegram)**: ตั้งค่าช่องทางผ่าน UI + ปุ่มทดสอบ + badge สถานะ + wizard ครั้งแรก — ดู [[Alerting]]

### เพิ่มเครื่องใหม่ (วิซาร์ด)

ปุ่ม **"+ เพิ่มเครื่องใหม่"** ใน toolbar Fleet:

| ฟิลด์ | คำอธิบาย |
|-------|----------|
| `host_id` | ชื่อระบุเครื่องใน WebUI (ตัวตนของ host, token ผูกกับ id นี้) |
| `interval` (วินาที) | รอบที่ agent เก็บ + push metric — ถี่ = กราฟละเอียด แต่โหลด server มากขึ้น (เช่น 15 = ทุก 15 วิ) |
| `watch` | service/process ที่เฝ้า up/down — แสดง badge ในหน้า Host, คั่นด้วย `,` (ปล่อยว่างได้) |
| `ports` | TCP port ที่เฝ้าเปิด/ปิด — รูป `port:ชื่อ` (เช่น 80:web) (ปล่อยว่างได้) |
| `max-batch` | จำนวน snapshot สูงสุดต่อ request — ตรงกับ server `ingest.max_batch_size` (100 มาตรฐาน) |

ขั้นตอน: กรอกฟิลด์ → กด **"สร้าง token + พิมพ์คำสั่ง"** → **"คัดลอกคำสั่ง"** → ไปรันบนเครื่องเป้าหมาย (Windows: `monitor-agent.exe` · Linux: `./monitor-agent`) → รอสักครู่ host ขึ้นใน Fleet.

> 💡 ทางลัด: ถ้ายังไม่มี host กดปุ่ม **"ดูวิธีติดตั้ง agent"** ใน empty state

## Export / ข้อมูลย้อนหลัง

- **Export CSV**: ในหน้า Host → ปุ่ม "export CSV" (ตาม range ที่เลือก)
- **ข้อมูลย้อนหลัง**: เลือก range **45d** เพื่อดูย้อนหลังถึง 45 วัน (ขึ้นกับ `retention_raw_days`)
- rollup: ช่วงกว้างอ่านจากตาราง rollup (1m/5m/1h/1d) อัตโนมัติ

## การตั้งค่าขั้นสูง

| จุด | ทำอย่างไร |
|-----|-----------|
| เปิดให้เข้าจากนอก | config `[server] host = "0.0.0.0"` + เปิด firewall port |
| WebUI ใช้ HTTPS | config `[webui] secure_cookie = true` + ตั้ง reverse proxy TLS |
| เก็บข้อมูลนานขึ้น | config `[storage] retention_raw_days = 90` |
| เพิ่ม metric ที่เฝ้า | agent `--watch nginx,mysql` |
| เฝ้าดู port | agent `--ports 80:web,443:https` |
| rate limit ingest | config `[ingest] rate_limit_per_min` |

## เอกสารที่เกี่ยวข้อง

- [[Configuration]] — config.toml + agent.cfg รายละเอียดเต็ม
- [[Troubleshooting]] — แก้ปัญหาทั่วไป
- [[Deployment]] — รันเป็น service
- [[API-Reference]] — REST API spec
- [[Build-Release]] — build exe + release