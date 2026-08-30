# monitor-server Wiki

ระบบ **monitor server ข้ามแพลตฟอร์ม (Linux + Windows)** — central server รวบรวม metrics จากหลายเครื่อง แล้วแสดงผ่าน Web UI แบบ dashboard (แรงบันดาลใจจาก DigitalOcean / Plesk)

```
  [เครื่องที่ถูก monitor]                       [เครื่องที่รัน server]
┌────────────────────┐   HTTP POST (JSON)   ┌─────────────────────┐
│  agent (เล็ก)      │ ───────────────────► │  monitor-server      │
│  เก็บ CPU/RAM/     │   /api/v1/ingest     │  FastAPI + SQLite    │◄──── WebUI
│  Disk/Net/Ports    │   X-Agent-Token      │  + WebUI dashboard   │   (browser)
└────────────────────┘                      └─────────────────────┘
```

- **Agent**: client เล็ก ๆ ติดตั้งบนเครื่องที่ถูก monitor เก็บ metric แล้ว **push** ไป server (ไม่ต้องเปิด port รับจากนอก)
- **Server**: รับข้อมูล + เก็บ SQLite (time-series) + WebUI + alerting
- **WebUI**: ดู Fleet (ภาพรวม) / รายละเอียดต่อ host / Alerts / ตั้งค่า token

## สารบัญ

| หน้า | เนื้อหา |
|------|---------|
| [[Installation]] | Quick Start, ติดตั้งและรัน Server/Agent, วิธีใช้ WebUI ครบ |
| [[Troubleshooting]] | แก้ปัญหาทั่วไป (agent ไม่ส่งข้อมูล, เข้า WebUI ไม่ได้, alert ไม่ขึ้น ฯลฯ) |
| [[Configuration]] | config.toml (server) + agent.cfg / arg / env (agent) + remote config ผ่าน WebUI |
| [[Alerting]] | สร้างกฎ alert, webhook/Telegram, host-down, ประวัติ + ack |
| [[Deployment]] | รันเป็น service: systemd (Linux) / NSSM (Windows) |
| [[Build-Release]] | build EXE (server+agent), Linux binary, CI/Release อัตโนมัติ |
| [[API-Reference]] | REST API `/api/v1/*` ครบทุก endpoint |
| [[Architecture]] | สถาปัตยกรรม, data flow, metric schema |
| [[Development]] | วิธีพัฒนาต่อ, ตรวจก่อนส่งงาน, กฎการเขียนโค้ด |

## เริ่มต้นเร็ว

```powershell
# 1) รัน server (dev)
python run.py --config config.toml

# 2) เปิด http://127.0.0.1:18080 → login admin
# 3) สร้าง Agent Token (ตั้งค่า → Agent Token)
# 4) ติดตั้ง agent เป็น service
monitor-agent.exe --install --server http://127.0.0.1:18080 --token <TOKEN> --interval 15
```

> 💡 production ใช้ **exe** ที่ build (`dist\monitor-server.exe` / `dist\monitor-agent.exe`) — ไฟล์ config/data/logs อยู่ข้าง exe ครั้งแรกที่รันสร้าง config อัตโนมัติ + พิมพ์รหัสผ่าน admin

**GitHub repo**: https://github.com/Witawat/monitor-server