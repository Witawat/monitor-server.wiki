# Alerting — การแจ้งเตือน

> ระบบ alert: เงื่อนไข threshold ต่อ host/metric + history + ack + notify (webhook/Telegram) + host-down

## สร้างกฎ (WebUI)

หน้า **Alerts → กฎ → "+ สร้างกฎ"**:

| ช่อง | ความหมาย |
|------|----------|
| ชื่อ | ชื่อกฎ (เช่น "CPU สูง") |
| Host | host เฉพาะ / ว่าง = ทุก host (dropdown จาก host จริง) |
| Metric | ตัวชี้วัด (cpu_percent, memory.percent, disk.percent...) |
| Operator | `>` `>=` `<` `<=` `==` |
| Threshold | ค่าเกณฑ์ |
| Duration | ต้องเกินต่อเนื่องนานแค่ไหน (เช่น `5m`) |
| Notify | webhook / telegram (checkbox) |

- **กรองตาม host**: dropdown "ทุก host / <host>" ข้างปุ่มสร้าง
- **ประวัติ**: เวลา + host + metric + ค่า + ปุ่ม **ack** (รับทราบ; ack แล้วแถวจาง)

## Rule (จาก config.toml)

```toml
[[alerting.rules]]
name = "CPU สูง"
host_id = ""                 # ว่าง = ทุก host
metric = "cpu_percent"
op = ">"
threshold = 90.0
duration = "5m"              # เกินต่อเนื่อง 5 นาที
notify = ["webhook", "telegram"]
```

> **host-down**: ถ้า host ไม่ส่งข้อมูลเกิน `offline_timeout_sec` จะแจ้ง (อัตโนมัติ)

## Notifier

### Webhook

```toml
[alerting.notifiers.webhook]
url = "https://example.com/hook"     # POST JSON เมื่อ trigger
```

### Telegram

```toml
[alerting.notifiers.telegram]
bot_token = "..."
chat_id = "..."
```

### ตั้งค่าผ่าน WebUI (แนะนำ)

หน้า **ตั้งค่า → การแจ้งเตือน** — ตั้งค่าช่องทางผ่าน UI (บันทึกแล้วมีผลทันที ไม่ต้อง restart):

- **Webhook**: กรอก URL → ปุ่ม **ทดสอบ** (POST ตัวอย่าง) → **บันทึก**
- **Telegram**: กรอก **Bot Token** (จาก @BotFather) → กด **"ดึง Chat ID อัตโนมัติ"** (ได้ chat_id เอง ถ้าเคยแชทกับบอท ≥ 1 ครั้ง) หรือกรอกเอง → ปุ่ม **ทดสอบส่งข้อความ** → **บันทึก**; มีตัวช่วย "วิธีหา Bot Token / Chat ID"
- ติ๊ก **เปิดใช้งาน** เพื่อเปิดช่องทาง (**ไม่เลือก = ตั้งค่าไว้แต่ปิดใช้งาน** — บันทึกแล้วมีข้อความแจ้ง); badge แสดงสถานะ: `พร้อมใช้งาน` / `ปิดใช้งาน` / `ยังไม่ได้ตั้งค่า`
- ครั้งแรกที่ยังไม่ได้ตั้งค่าช่องใด → มี **วิซาร์ด** ชวนเลือกช่องทางแล้วพาไปกรอกค่าทีละขั้น
- ไปที่หน้า **Alerts → สร้างกฎ** เลือกช่องทางแจ้ง (webhook/telegram checkbox) ต่อกฎ — ช่องที่ยังไม่ได้ตั้งค่าจะมีข้อความ "(ยังไม่ได้ตั้งค่า)" กำกับ

> ค่าที่ตั้งผ่าน UI เก็บใน DB (`state_kv["notifiers"]`) และ**เหนือกว่า** `config.toml` (fallback)

## ดู/ack

ใน WebUI → **Alerts → ประวัติ** → กด **ack** เพื่อรับทราบ.

## API ที่เกี่ยวข้อง

| Endpoint | หน้าที่ |
|----------|---------|
| `GET /api/v1/alerts` | list rules |
| `POST /api/v1/alerts` | สร้าง rule |
| `PUT /api/v1/alerts/{id}` | แก้ rule |
| `DELETE /api/v1/alerts/{id}` | ลบ rule |
| `GET /api/v1/alerts/history` | ประวัติ trigger (filter `?host_id=&rule_id=&ack=false`) |
| `POST /api/v1/alerts/history/{id}/ack` | acknowledge |
| `GET/PUT /api/v1/settings/notifiers` | อ่าน/บันทึก notifier |
| `POST /api/v1/settings/notifiers/{type}/test` | ทดสอบ webhook/telegram |
| `POST /api/v1/settings/notifiers/telegram/chatid` | ดึง chat_id อัตโนมัติ |

ดูรายละเอียดเต็ม: [[API-Reference]]