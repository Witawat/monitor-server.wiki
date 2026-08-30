# Development — คู่มือนักพัฒนา

> สำหรับผู้ที่ต้องการพัฒนา/แก้ไขโค้ดต่อจากซอร์ส

## สแต็กที่ล็อกไว้

- ภาษา: **Python 3.11+** (ทั้ง server และ agent)
- **Server**: `FastAPI` + `uvicorn` + SQLite (stdlib `sqlite3`/`aiosqlite`) + `Jinja2` + vanilla JS + Chart.js (bundle local) — **ห้ามใช้ npm/node/React**
- **Agent**: **stdlib Python เท่านั้น** (`urllib`/`json`/`platform`/`socket`/`time`) — `psutil` เป็น optional เท่านั้น (มี fallback stdlib); โค้ดใน `agent/` ต้องไม่ import server/shared ใหญ่
- shared schema/contract: `shared/` — ใช้ทั้ง server/agent เพื่อกัน drift
- Config: `toml` (server — stdlib `tomllib` + validate pydantic) + env/arg (agent)
- Lint/type/test: `ruff` + `mypy` + `pytest` (pytest-asyncio)
- Service packaging: **systemd unit (Linux)** + **Windows Service / NSSM (Windows)**

## โครงสร้าง

```
monitor-server/
├── run.py                # entry หลัก server (uvicorn + service wrapper)
├── server/
│   ├── main.py           # FastAPI app (mount webui + api)
│   ├── api/              # routers: ingest, hosts, metrics, alerts, auth, status
│   ├── storage/          # SQLite (time-series per host, retention/rollup)
│   ├── config.py         # pydantic config (toml)
│   ├── ingest.py         # logic รับ push จาก agent (validate + rate limit)
│   ├── alerting/         # ตรวจเงื่อนไข alert + notify (webhook/Telegram)
│   └── webui/            # Jinja2 templates + static (SPA dashboard)
├── agent/
│   ├── agent.py          # collect + push loop (stdlib) — entry หลัก
│   ├── config.py         # server_url + token + interval
│   └── service/          # systemd unit template + Windows service wrapper (NSSM)
├── shared/
│   └── metric.py         # metric schema + ingest contract (ทั้ง 2 ฝั่งใช้ร่วม)
├── docs/                 # เอกสาร
├── tests/                # pytest (server + agent)
└── scripts/              # deploy/service helper (ps1 + sh)
```

## ตั้งค่า dev environment

```powershell
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt pytest ruff mypy
```

## ตรวจก่อนส่งงาน (ต้องผ่านหมดก่อน PR — CI ก็รันชุดนี้บน py3.11/3.12)

```powershell
ruff check .; mypy --disable-error-code=unused-ignore server agent shared; pytest -q
```

## กฎการทดสอบ (สำคัญ)

- **การทดสอบ runtime/UI/flow ต้องรันจาก `.exe` ที่ build (`dist\*.exe`) เท่านั้น** — ห้ามทดสอบจาก `.py` (`python run.py` / `python -m server.main`) เพราะ dev path ต่างจาก production อย่างยิ่ง
  - เหตุผล: PyInstaller onefile → `sys.frozen=True` ทำให้ `log_dir`/`data_dir`/`config.toml`/`host_id`/`queue.json` ถูก resolve **ข้างไฟล์ exe** (`Path(sys.executable).parent`) ไม่ใช่รากโปรเจกต์
  - หลังแก้โค้ดต้อง `scripts\build.bat` ก่อน แล้วทดสอบจาก exe
- เทส server: `pytest -q` — ingest ต้องเทสด้วย mock (ไม่พึ่ง server จริง)
- เทส agent: ต้องเทส push/retry/backoff ด้วย fake HTTP server — **ห้ามยิง server จริง**
- ก่อนเทส/รัน ให้ kill process ค้าง + เช็คพอร์ต 18080 ว่าง; ล้าง `data/*.db` + `logs/` ก่อนเทสครั้งใหญ่
- เทสแบบ end-to-end (agent → server จริง) แยกเป็น integration — ไม่อยู่ใน `pytest -q` ปกติ

## กฎการเขียน Comment / Docstring (ไทย · PEP 257 + PEP 8)

- **ภาษา: ไทย** (convention โปรเจกต์) — ใช้ศัพท์เทคนิคภาษาอังกฤษเท่าที่จำเป็น
- **ทุก public function/class/method ต้องมี docstring** (สรุป 1 บรรทัด) — private (ขึ้นต้น `_`) ไม่บังคับ
- รูปแบบ docstring: สรุปสั้น + เพิ่ม `Args:`/`Returns:`/`Raises:`/`Notes:` เฉพาะเมื่อจำเป็น
- **inline comment ตาม PEP 8**: เว้น **2 ช่อง** ก่อน `#` + 1 ช่องหลัง `#` — เขียนแบบ "why/จุดประสงค์" ไม่ใช่เล่าโค้ดซ้ำ
- comment ทั้งบรรทัดเริ่มด้วย `# ` · ห้าม comment ที่ obvious
- section divider ใช้ `# ── ชื่อ ──` — คงรูปแบบสม่ำเสมอ

## กฎ WebUI

- WebUI เป็น single-page (SPA) แบบ **long page** — `templates/base.html` + `templates/parts/*.html` (ใช้ `{% include %}`) — ทุก section แสดงพร้อมกันเลื่อนยาว, **ไม่มี sidebar** (เมนูนำทาง Fleet/Alerts/ตั้งค่า เป็น `.topnav` แนวนอนใน topbar), คลิก host card → เลือก host + scroll ไป section Host
- JS แยกโมดูลใน `static/js/` (`app`/`dashboard`/`alerts` + `scale`/`format`/`i18n`) — format ตัวเลข/หน่วยรวมใน `format.js`
- dashboard realtime: เลือก host → **poll ทุก 5s** `/api/v1/hosts/{id}` + `/api/v1/hosts/{id}/metrics?range=1h` (range 1h/6h; range กว้าง 7d+ poll 1 นาที) + Chart.js; Fleet card poll `/api/v1/hosts` ทุก 10s
- chart: เลือก metric ทีละตัว (chip selector) + range (1h/6h/1d/7d/30d/45d) — y-axis ตั้งชื่อตาม unit, ค่า format ผ่าน format.js (ไม่ plot ทุก metric รวมกัน กันสเกลเพี้ยน)
- input/select/textarea/checkbox **ทุกตัวต้องสไตล์เดียวกัน** (rules ใน app.css `input, select, textarea, button`) — ห้ามวิธีเฉพาะแต่ละตัวจนต่างแบบ
- API อยู่ใต้ `/api/*` — ห้ามชน static · Auth หน้า WebUI (admin user/pass, bcrypt, HttpOnly cookie)
- กฎ UI ยึด `docs/WEBUI_DESIGN.md` — responsive 360/768/1280, `font-size: clamp`, Chart.js bundle local (ไม่ใช้ CDN)

## เอกสารอ้างอิง

- [[Installation]] · [[Configuration]] · [[API-Reference]] · [[Architecture]]
- [[Troubleshooting]] — ปัญหาที่เจอและวิธีแก้
- [[Build-Release]] — build exe + release