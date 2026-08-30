# Build & Release — การ build EXE + ออก release

## Build EXE อัตโนมัติ (server + agent + icon + UPX) — Windows

มีสคริปต์เดียวรันครบ:

```powershell
# ลง dev dep ก่อน (ครั้งแรก)
.venv\Scripts\python.exe -m pip install -r requirements-build.txt

# แบบ 1: build.bat (cmd ตรง — ไม่ต้อง powershell) ← ตัวหลัก
scripts\build.bat

# แบบ 2: build.ps1 (PowerShell)
powershell -ExecutionPolicy Bypass -File scripts\build.ps1
```

ผลลัพธ์ (ใน `dist/`):
- `monitor-server.exe` — server แบบ onefile (มี WebUI/templates/static bundled)
- `monitor-agent.exe` — agent แบบ onefile (รวม `shared/` อัตโนมัติ)

### รายละเอียด build

- **icon**: `scripts/make_icon.py` (Pillow) วาดหน้าจอ monitor + เส้น pulse → `build/monitor.ico` (16–256) — ใช้กับทั้ง 2 exe
- **UPX**: ดาวน์โหลด release ล่าสุด → `scripts/tools/upx/upx.exe` (build tool — gitignore) แล้วบีบ exe ด้วย `--upx-dir`

### ไฟล์ runtime อยู่ข้าง exe

- exe เป็น **onefile**: code + static+template ฝังใน exe แต่ **`data/`/`logs/`/`config.toml` ถูกสร้างและ resolve ข้างไฟล์ exe** (`dist\`) — ไม่ได้ฝังใน exe (ครั้งแรกที่รัน exe จะสร้างโฟลเดอร์+config ข้าง exe)
- รัน exe จากที่ไหนก็ได้ — config/data/logs resolve ข้างตัว exe (ไม่ต้อง cd ไปโปรเจกต์)
- ครั้งแรกที่รัน server exe ถ้ายังไม่มี config → สร้าง default `config.toml` ข้าง exe + พิมพ์รหัสผ่าน admin (`admin / <random>`) แล้ว login ได้เลย
- service: `monitor-server.exe --service install|start|stop|remove` (NSSM) · agent: `--install` / `scripts\install-agent.ps1` · Linux: systemd unit
- ⚠️ **ทดสอบ/ใช้ runtime จาก exe เท่านั้น** — ห้ามรันจาก `.py` (`python run.py` / `python -m server.main`) เพราะ dev path resolve ไปรากโปรเจกต์ ต่างจาก exe (ข้าง `dist\`) → data/logs อยู่คนละที่ สรุปผลผิดจาก production

## ทดสอบ EXE ที่ build (ต้องผ่านก่อนปิดงาน)

```powershell
scripts\test_exe.bat
# หรือ: powershell -ExecutionPolicy Bypass -File scripts\test_exe.ps1 -Port 18089
```

ตรวจ end-to-end 13 ข้อ: server exe (health/WebUI/login/static), API (ingest/hosts/tags/metrics/alerts CRUD/export CSV), และ agent exe push จริง → host ขึ้น ใช้ config/data_dir ชั่วคราว (พอร์ต 18089) แล้วล้างอัตโนมัติ

## Linux binary (Release — CI สร้าง)

- build โดย GitHub Actions (`release.yml` job **build-linux**) — **ไม่ต้อง build เองบนเครื่อง Linux**:
  - container: `quay.io/pypa/manylinux_2_28_x86_64:2026.01.04-1` (glibc 2.28 = RHEL 8 base)
  - script: `scripts/build-manylinux.sh` — build **CPython 3.11.14 จาก source ด้วย `--enable-shared`** (Python ใน image ไม่มี shared lib → PyInstaller ล้ม) → venv → `pytest` → PyInstaller ×2 → smoke test → ตรวจ GLIBC symbol ≤ 2.28
  - ผลลัพธ์: `dist/monitor-server` + `dist/monitor-agent` — **glibc 2.28+** (รันได้บน Alma/Rocky 8-9, RHEL 8-9, CentOS Stream 9, Ubuntu 20.04+, Debian 11+, Fedora 32+)
- ทำไมต้อง glibc 2.28: PyInstaller binary ฝัง glibc ของเครื่อง build — build บน glibc 2.28 → รันได้บน glibc ≥ 2.28 (ถ้า build บน Ubuntu 24.04 = glibc 2.39 → รันได้บน 24.04+ เท่านั้น — ปัญหาเดิมที่แก้ใน v0.3.3)
- `scripts/build.sh` — build Linux เร็วๆ จาก venv ในเครื่อง (dev เท่านั้น) — **glibc ของผลลัพธ์ = glibc ของเครื่องที่ build** (ไม่รับรอง 2.28) — ใช้ release binary จาก CI สำหรับกระจาย

## CI / Release อัตโนมัติ (GitHub Actions)

- **CI** (`.github/workflows/ci.yml`): `ruff` + `mypy --disable-error-code=unused-ignore` + `pytest` บน **py3.11/3.12** ทุก push/PR → master
- **Release** (`.github/workflows/release.yml`): push tag `v*` (หรือ trigger ด้วยมือ — `workflow_dispatch` + กรอก tag) → 2 jobs:
  - **Windows** (windows-latest): venv + `scripts\build.bat` → `monitor-server.exe` + `monitor-agent.exe`
  - **Linux** (docker manylinux_2_28): `scripts/build-manylinux.sh` → `monitor-server` + `monitor-agent` (glibc 2.28+)
  → publish release + attach 4 ไฟล์ + notes จากเทมเพลต `.github/release-notes.md`

### วิธีออก release

```bash
# 1. bump version
#    server/__init__.py (__version__) + pyproject.toml (version) + CHANGELOG.md
# 2. push tag
git tag v0.3.3
git push origin v0.3.3
# → CI build 4 binaries + publish release อัตโนมัติ
```

## เกณฑ์

- agent ห้ามมี dependency หนัก — ถ้าใช้ PyInstaller ต้องตรวจ size ≤ ~15MB และรันบนเครื่องไม่มี Python
- ทดสอบบนเครื่องไม่มี Python (ถ้าใช้ทาง B) ก่อนปิดงาน
- ล้าง `build/` `dist/` ก่อน commit (gitignore แล้ว)

## ตรวจหลัง build

```powershell
.\dist\monitor-agent --server http://127.0.0.1:18080 --token <TOKEN> --interval 15
# ดู host ขึ้นใน WebUI / GET /api/v1/hosts
```