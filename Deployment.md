# Deployment — รันเป็น Service

> ทั้ง server และ agent รันเป็น service ได้บน Linux (systemd) + Windows (NSSM / Windows Service)

## Server

### Linux (systemd)

สร้าง `/etc/systemd/system/monitor-server.service`:

```ini
[Unit]
Description=Monitor Server
After=network.target

[Service]
Type=simple
User=monitor
WorkingDirectory=/opt/monitor-server
ExecStart=/usr/bin/python3 -m server.main --config /etc/monitor-server/config.toml
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now monitor-server
```

> ถ้าใช้ **binary จาก GitHub Release** (ไม่ต้องมี Python): `ExecStart=/opt/monitor-server/monitor-server` — config/data/logs ถูกสร้างข้างไฟล์ binary อัตโนมัติ (glibc 2.28+)

### Windows (NSSM หรือ Windows Service)

- NSSM (ง่าย, ไม่ต้องเขียนโค้ด service):
```powershell
nssm install MonitorServer "C:\Program Files\Python311\python.exe" "-m server.main --config C:\monitor-server\config.toml"
nssm start MonitorServer
```
- หรือ exe (production): `monitor-server.exe --service install|start|stop|remove` (NSSM ชี้ตัว exe เอง — config/data อยู่ข้าง exe)
- ต้องติดตั้ง **NSSM** ก่อน (https://nssm.cc) — อยู่ใน PATH

## Agent

### Linux (systemd)

สร้าง `/etc/systemd/system/monitor-agent.service`:

```ini
[Unit]
Description=Monitor Agent
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 -m agent.agent --server http://SERVER:18080 --token TOKEN --interval 15
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now monitor-agent
```

> ถ้าใช้ **binary จาก GitHub Release** (ไม่ต้องมี Python): `ExecStart=/opt/monitor-agent/monitor-agent --server ...` (glibc 2.28+)
> หรือใช้คำสั่งติดตั้งอัตโนมัติ: `sudo ./monitor-agent --install --server http://... --token <TOKEN> --interval 15` — เขียน agent.cfg + สร้าง systemd unit ให้เอง

### Windows (NSSM)

```powershell
nssm install MonitorAgent "C:\Program Files\Python311\python.exe" "-m agent.agent --server http://SERVER:18080 --token TOKEN --interval 15"
nssm start MonitorAgent
```

หรือติดตั้งอัตโนมัติด้วย exe: `monitor-agent.exe --install --server http://... --token <TOKEN> --interval 15` (เขียน agent.cfg + NSSM) · ลบด้วย `--uninstall` · หรือใช้ `scripts\install-agent.ps1`

## ขั้นตอนติดตั้งจริง (script)

`scripts/` มี helper:
- `scripts/install-server.ps1` / `.sh` — สร้าง service + config + data_dir
- `scripts/install-agent.ps1` / `.sh` — สร้าง service agent
- script รับ param server_url + token

## สิ่งที่ต้องระวัง

- `config.toml`/`.env`/`*.pem`/`*.key`/`data/*.db`/`logs/` — **ห้าม commit**
- server: เปิดพอร์ต (18080) — ถ้า agent อยู่หลัง NAT ก็ push เข้ามาได้ (push model)
- ⚠️ **agent เครื่องอื่น push ไม่ถึง ถ้า `server.host = "127.0.0.1"`** (default ฟังแค่ localhost) — ต้องตั้งเป็น `0.0.0.0` ใน config.toml ก่อน deploy จริง
- agent: ไม่ต้องเปิดพอร์ตใดๆ (เป็น client push)
- permission: service user ต้องเขียน `data/` + `logs/` ได้
- หลัง deploy → ตรวจ `/api/health` + host ขึ้นใน WebUI