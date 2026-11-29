# BYD Atto 3 — Openpilot Port Analysis
## สรุปวิเคราะห์อย่างละเอียด สำหรับการพัฒนา openpilot บน BYD Atto 3 ในประเทศไทย

**วันที่วิเคราะห์:** 29 พฤศจิกายน 2026
**วิเคราะห์โดย:** Claude (สำหรับ NineOad)
**วัตถุประสงค์:** ศึกษา repos ที่เกี่ยวข้องทั้งหมด เพื่อวาง roadmap การพัฒนา openpilot สำหรับ BYD Atto 3 Extended Range (DiLink 3.0) ในประเทศไทย

---

## สารบัญ

1. [ภาพรวมสถานะปัจจุบัน](#1-ภาพรวมสถานะปัจจุบัน)
2. [Repo #1: xieliwei/openpilot — Official PR](#2-repo-1-xieliweopenpilot--official-pr)
3. [Repo #2: bring-nirachornkul/openpilot — Blink Drive (ไทย)](#3-repo-2-bring-nirachornkulopenpilot--blink-drive-ไทย)
4. [Repo #3: commaai/opendbc PR #3880 — DBC อย่างเป็นทางการ](#4-repo-3-commaiopendbc-pr-3880--dbc-อย่างเป็นทางการ)
5. [Repo #4: mypilot — BYD DBC ครบจากจีน](#5-repo-4-mypilot--byd-dbc-ครบจากจีน)
6. [เปรียบเทียบ Repos ทั้งหมด](#6-เปรียบเทียบ-repos-ทั้งหมด)
7. [CAN Bus Architecture ของ BYD Atto 3](#7-can-bus-architecture-ของ-byd-atto-3)
8. [Hardware ที่ต้องใช้](#8-hardware-ที่ต้องใช้)
9. [ข้อพิจารณาสำหรับประเทศไทย](#9-ข้อพิจารณาสำหรับประเทศไทย)
10. [Roadmap แนะนำ](#10-roadmap-แนะนำ)
11. [ความเสี่ยงและข้อควรระวัง](#11-ความเสี่ยงและข้อควรระวัง)

---

## 1. ภาพรวมสถานะปัจจุบัน

### สถานะ Official Support
- BYD **ยังไม่อยู่ใน** supported cars list อย่างเป็นทางการของ comma.ai
- มี **Pull Request เปิดอยู่** (PR #3880 + PR #39113) ที่กำลังรอ review เพื่อเข้า official
- มี **bounty $3,000** สำหรับ BYD port (issue commaai/opendbc#2017)

### สถานะ Community
- มี fork หลายตัวที่ทำงานได้จริงบน Atto 3
- Blink Drive ในไทยติดตั้งและใช้งานจริงแล้ว (openpilot 0.11.2, branch `byd-atto3-comm`)
- มีการขับทดสอบจริง ~540 กม. lateral, ~220 กม. longitudinal (จาก xieliwei)

---

## 2. Repo #1: xieliwei/openpilot — Official PR

**GitHub:** `xieliwei/openpilot` branch `byd-upstream`
**PR:** commaai/openpilot#39113 + commaai/opendbc#3880
**สถานะ:** Draft PR, ยังไม่ถูก review
**เป้าหมาย:** เข้า official commaai/openpilot

### 2.1 Lateral Control (Steering)
- **วิธีการ:** ส่ง steering torque ผ่าน CAN message `0x1E2` (LKAS frame)
- **Engage/Cancel:** ใช้ปุ่ม LKS (Lane Keeping System) บนพวงมาลัย
- **Steering ratio:** 17.5
- **Override threshold:** 15 Nm (driver torque), disengage ที่ 100 Nm
- **Soft override torque:** 22 Nm (อ่านได้สูงสุด 28 Nm จาก steering column)
- **Driver torque signal:** `STEERING_TORQUE.DRIVER_TORQUE` (ใช้แทน `DRIVER_EPS_TORQUE` ที่ถูก attenuate มากเกินไป)
- **EPS recovery:** หลัง TX gap จะส่ง REQ=0 ที่ measured angle แล้วส่ง idle frame + ack ซ้ำทุกวินาที

### 2.2 Longitudinal Control (ACC) — Alpha
- **วิธีการ:** openpilot ควบคุม ACC ในโหมด long
- **CAN messages:** `ACC_HUD_ADAS`, `ACC_CMD` (ACCEL_CMD scale)
- **Stock AEB:** pass-through (ยังไม่ verified)
- **สถานะ:** Alpha — ใช้งานได้แต่ยังไม่ production-ready

### 2.3 Radar
- **Layout:** จาก community port (danielks23/tembikaipilot)
- **Signal:** `LONG_DIST` วัดจาก rear axle, dRel ลบ 3.6m ถึง bumper
- **Radar tracks:** publish ได้

### 2.4 CAN Messages ที่ถูก Decode

| CAN ID | ชื่อ | หน้าที่ | สถานะ |
|--------|------|---------|-------|
| `0x1E2` | LKAS | Steering torque command | ✅ Active control |
| `0x3B0` | Counter | Camera check counter | ✅ Active |
| `0x316` | HUD | HUD display message | ✅ Active |
| `0x242` | DRIVE_STATE | Ignition detection (2s timeout) | ✅ Active |
| `0x055` | POWER_VCC | CAN ignition (bit 5 = plugged in) | ✅ Read |
| `0x323` | CHARGE_STATUS | Session state + SoC | 👁 Observe-only |
| `0x344` | Charging | Byte 6 = active charge session | 👁 Observe-only |
| `0x32D/0x32E` | Forward block | Removed (relay covers it) | ❌ Removed |
| — | WHEELSPEED_CLEAN | Vehicle speed | ✅ Read |
| — | ACC_HUD_ADAS | ACC HUD display | ✅ Active control |
| — | ACC_CMD | Acceleration command | ✅ Active control |
| — | EPB_STATUS | Electronic parking brake | 👁 Observe-only |
| — | BODY_LOCK | Body/door lock status | 👁 Observe-only |
| — | SUNROOF_SHADE | Sunroof position | 👁 Observe-only |

### 2.5 Safety Parameters
- Steering/longitudinal limit tables เลือกจาก `safetyParam` platform bit
- Default = Atto 3; steering denied ถ้า unknown bit
- Wheel speed scale: `0.072 kph/LSB`
- Low-speed angle requests ถูก smooth
- MISRA 15.5 / 15.7 compliance ใน `byd.h`

### 2.6 HUD Features
- Lane lines จาก model probabilities (เขียว/เทา)
- ส้ม = close-follow / LDW warning
- Lead shading + gas override แสดงบน ACC HUD
- Cluster odometer observe-only

### 2.7 Firmware / ECU
- F195 query addresses จาก shemps/byd-atto3-openpilot-port
- FW_VERSIONS มี 2 VCU versions (ก่อน/หลัง dealer visit)
- BYD Atto 3 2022-2025 supported

### 2.8 จุดแข็ง
- ✅ Port ที่ครบสมบูรณ์ที่สุด (lateral + longitudinal + radar + HUD)
- ✅ กำลังจะเข้า official (ถ้า PR ถูก merge)
- ✅ Based on openpilot ล่าสุด
- ✅ มี demo routes และ dongle ID สำหรับ verify
- ✅ Multi-platform scaffolding (รองรับ BYD รุ่นอื่นในอนาคต)

### 2.9 จุดอ่อน
- ❌ ยังเป็น Draft PR, ไม่มี reviewer
- ❌ Longitudinal ยังเป็น alpha
- ❌ Stock AEB pass-through ยังไม่ verified
- ❌ ทดสอบบนรถเดียว

---

## 3. Repo #2: bring-nirachornkul/openpilot — Blink Drive (ไทย)

**GitHub:** `bring-nirachornkul/openpilot`
**Fork จาก:** `qzwf/openpilot`
**สถานะ:** ใช้งานจริงในไทย (Blink Drive)

### 3.1 ข้อมูลทั่วไป
- **Default branch:** master (16,425 commits)
- **Branches ที่มี:** release-mici, release-tizi, nightly, nightly-dev + อื่นๆ
- **Branch ที่ Blink Drive ใช้:** `byd-atto3-comm` (เห็นจากหน้าจอ Comma 4)
- **openpilot version:** 0.11.2 (Sep 13 build)
- **Commit hash:** `4a9a220`

### 3.2 BYD-Specific Files
- `BYD_ATTO3_ECU_REFERENCE.md` — ECU reference document
- `can_analysis_mapping.md` — CAN analysis mapping

### 3.3 ความสัมพันธ์
- Fork จาก `qzwf/openpilot` (คนที่เปิด issue #2065)
- qzwf เป็นคนที่ทำ steering control port สำเร็จ (ส.ค. 2026)
- bring-nirachornkul เป็นชื่อไทย — น่าจะเป็นผู้ดูแล Blink Drive หรือ collaborator
- มีไฟล์ ECU reference ที่ไม่มีใน repo อื่น

### 3.4 จุดแข็ง
- ✅ **ใช้งานจริงในไทยแล้ว** — ทดสอบบนถนนไทย
- ✅ Based on openpilot 0.11.2 (ใหม่มาก)
- ✅ มี ECU reference เฉพาะ Atto 3
- ✅ Right-hand drive (ตรงกับไทย)

### 3.5 จุดอ่อน
- ❌ ไม่มี public documentation ว่า branch `byd-atto3-comm` ทำอะไรได้บ้าง
- ❌ ไม่ทราบว่า longitudinal ทำงานหรือไม่
- ❌ Community support จำกัด (Blink Drive เป็นร้านเล็ก)

---

## 4. Repo #3: commaai/opendbc PR #3880 — DBC อย่างเป็นทางการ

**GitHub:** commaai/opendbc PR #3880
**ผู้สร้าง:** xieliwei
**สถานะ:** Open, 59+ commits

### 4.1 สิ่งที่ PR นี้เพิ่ม
- **DBC file** สำหรับ BYD Atto 3 (ครบ steering, speed, ACC, radar)
- **Safety code** (`byd.h`) สำหรับ Panda firmware
- **CarController + CarState** สำหรับ BYD
- **Radar interface** สำหรับ BYD forward radar
- **Fingerprints** สำหรับ Atto 3 2022-2025
- **Safety tests** ครบ

### 4.2 Credits
- shemps/byd-atto3-openpilot-port (F195 query, ECU addresses)
- danielks23/tembikaipilot (radar DBC/interface)
- qzwf (original harness issue #2065)

### 4.3 Validation
- **Daily driving:** ~540 km lateral, ~220 km longitudinal
- **Demo routes:** มี dongle ID + route segments
- **Car behavior report:** no changes detected vs master

---

## 5. Repo #4: mypilot — BYD DBC ครบจากจีน

**GitHub:** `yuluoqingcheng/openpilot-mypilot-community-dbcall`
**สถานะ:** Community project จากจีน, 6 stars, MIT license

### 5.1 รถที่รองรับ

| ซีรีส์ | รุ่น |
|--------|------|
| ฮั่น (Han) | Han DM, Han EV, Han DM-i (22R, 22J, 25) |
| ถัง (Tang) | Tang DM, Tang DM-i (21, 24), Tang DM-p (22, 23) |
| ซ่ง (Song) | Song Plus DM-i (21-23), Song Pro DM-i, Song L DM-i |
| ฉิน (Qin) | Qin Plus DM-i, Qin L DM-i, Qin Pro |
| หยวน (Yuan/Atto 3) | **Yuan Plus DM-i 22 (= Atto 3)** |
| Seal | Seal EV 22, Seal 23, Seal 06 DM-i, Seal 07 DM-i |
| Frigate | Frigate 07 DM-i |
| Tengshi (Denza) | D9 (22, 22R, 24) |
| Geely | Binyue (BMA platform) |

### 5.2 ไฟล์สำคัญ

```
├── byd大全.dbc                    # DBC ครบทุกรุ่น (EPS, ADAS, radar, BCM, VCU, BMS)
├── byd源码/                       # Source code แนะนำ
│   ├── carcontroller.py
│   ├── carstate.py
│   ├── bydcan.py
│   ├── values.py
│   ├── interface.py
│   ├── fingerprints.py
│   └── radar_interface.py
├── 高阶Python源码_v2(1)/           # Advanced code + torque models
│   ├── opendbc/car/byd/
│   └── torque_data/               # Neural network torque models (Han, Song)
├── BYD_Files/
│   ├── opendbc/safety/safety_byd.h  # Panda safety firmware
│   ├── params.toml                  # Per-model lateral accel + friction
│   └── long_mpc.py                  # Custom longitudinal MPC
├── byd2/                           # Sigmoid+Linear torque tuning
│   └── tuning.py                   # LAT_SIGLIN_TABLE = [4.867, 1.09, 0.243]
└── 比亚迪3/                        # Song-specific DBC + angle/torque mode
```

### 5.3 เทคนิคที่น่าสนใจ

#### Neural Network Torque Model
- เทรนจากรถจริง (ฮั่น DM, ฮั่น DM-i, ซ่ง Plus)
- ไฟล์ JSON ใน `torque_data/`
- ใช้สำหรับ curve handling ที่แม่นยำขึ้น

#### Sigmoid + Linear Hybrid Torque
- `LAT_SIGLIN_TABLE = [4.867, 1.09, 0.243]`
- ความเร็วต่ำ = คล่องตัว, ความเร็วสูง = มั่นคง
- ลด oscillation (画龙/ping-pong) อย่างมาก

#### Custom Longitudinal MPC
- เร่งตัวเริ่มต้นนุ่มนวลขึ้น
- ออกตัวจากหยุดนิ่งเร็วขึ้น
- TTC-based braking (Time-to-Collision)

#### Safety (`safety_byd.h`)
- จำกัด steering angle acceleration
- จำกัด torque increase rate
- ต้อง compile + flash เข้า Panda

### 5.4 จุดแข็ง
- ✅ **DBC ครบที่สุด** — ครอบคลุม BYD เกือบทุกรุ่น
- ✅ Neural network torque model จากรถจริง
- ✅ Advanced control algorithms (Sigmoid+Linear, MPC)
- ✅ Safety firmware สำหรับ Panda
- ✅ รองรับ Atto 3 (Yuan Plus)

### 5.5 จุดอ่อน
- ❌ Based on openpilot 0.9.x-0.10.x (เก่ากว่า xieliwei)
- ❌ Documentation ส่วนใหญ่เป็นภาษาจีน
- ❌ ไม่มี test results หรือ validation data
- ❌ ต้องการ Comma 3/3X + Red Panda (ไม่ใช่ Comma 4)

---

## 6. เปรียบเทียบ Repos ทั้งหมด

| คุณสมบัติ | xieliwei (PR) | bring-nirachornkul (Blink Drive) | opendbc #3880 | mypilot (จีน) |
|-----------|:---:|:---:|:---:|:---:|
| **openpilot version** | ล่าสุด | 0.11.2 | ล่าสุด | 0.9.x-0.10.x |
| **Lateral (Steering)** | ✅ | ✅ | ✅ | ✅ |
| **Longitudinal (ACC)** | ✅ Alpha | ❓ ไม่แน่ใจ | ✅ Alpha | ✅ |
| **Radar** | ✅ | ❓ | ✅ | ✅ |
| **HUD** | ✅ | ❓ | ✅ | ❓ |
| **Comma 4 support** | ✅ | ✅ | ✅ | ❌ (C3/C3X) |
| **ทดสอบในไทย** | ❌ | ✅ | ❌ | ❌ |
| **RHD support** | ✅ | ✅ | ✅ | ❓ |
| **DBC ครบ** | Atto 3 only | Atto 3 only | Atto 3 only | ✅ ทุกรุ่น BYD |
| **Neural torque model** | ❌ | ❌ | ❌ | ✅ |
| **Official merge path** | ✅ | ❌ | ✅ | ❌ |
| **Documentation** | EN | ❓ | EN | CN |
| **ราคา Blink Drive** | — | 47,000 ฿ | — | — |

### คำแนะนำ: ใช้ repo ไหน?

**สำหรับ NineOad (Android developer, BYD Atto 3 owner):**

1. **เริ่มจาก `xieliwei/openpilot` branch `byd-upstream`** — ครบสมบูรณ์ที่สุด, กำลังจะเข้า official, Comma 4 ready
2. **ศึกษา `bring-nirachornkul/openpilot`** branch `byd-atto3-comm` — ดูว่า Blink Drive เพิ่ม/แก้อะไรสำหรับไทย
3. **ใช้ `mypilot` เป็น reference** — DBC ครบ, torque tuning เป็น goldmine สำหรับ fine-tuning
4. **opendbc PR #3880** = ตัวเดียวกับ xieliwei (ส่วน DBC)

---

## 7. CAN Bus Architecture ของ BYD Atto 3

### 7.1 CAN Buses
BYD Atto 3 ใช้ **2 CAN buses** ที่ openpilot ต้องเชื่อมต่อ:

| Bus | ชื่อ | หน้าที่ |
|-----|------|---------|
| Private CAN | CAN_H pin 3, CAN_L pin 7 | ADAS camera, steering, ACC |
| Chassis Network CAN | CAN_H pin 4, CAN_L pin 8 | Vehicle systems, body, speed |

### 7.2 ADAS Camera
- **Hardware:** Veoneer MVS4 (Mono Vision System 4)
- **ตำแหน่ง:** ด้านหลังกระจกหน้า
- **หน้าที่:** Lane detection, forward collision warning
- **openpilot แทนที่:** กล้อง Veoneer ถูกแทนที่ด้วย Comma 4

### 7.3 Connector
- **BYD connector:** TE 1-1355211-2
- **Mating part:** TE 1-1670459-2

### 7.4 Pin Mapping (BYD → Comma 3x 18-pin V3)

| BYD Pin | Signal | Comma Pin |
|---------|--------|-----------|
| 1 | GND | 1, 17 |
| 2 | IGN1 | 2, 14 |
| 3 | Private CAN_H | 4, 16 |
| 4 | Chassis Network CAN_H | 8, 9 |
| 7 | Private CAN_L | 6, 18 |
| 8 | Chassis Network CAN_L | 7, 11 |

---

## 8. Hardware ที่ต้องใช้

### 8.1 Shopping List

| รายการ | ราคาประมาณ | แหล่งซื้อ |
|--------|-----------|----------|
| Comma 4 | $999 (~35,000 ฿) | comma.ai |
| Developer Harness | ~$50-100 (~2,000-3,500 ฿) | comma.ai / AliExpress |
| BYD Connector (TE 1-1355211-2) | ~$10-30 (~350-1,000 ฿) | AliExpress / Mouser |
| Mating Connector (TE 1-1670459-2) | ~$10-30 (~350-1,000 ฿) | AliExpress / Mouser |
| OBD-C cable | ~$15 (~500 ฿) | comma.ai |
| Comma Power V3 | ~$50 (~1,750 ฿) | comma.ai |
| Harness Box | ~$30 (~1,050 ฿) | comma.ai |
| Mount | ~$25 (~875 ฿) | comma.ai |
| **รวมประมาณ** | **~$1,200-1,300 (~42,000-45,500 ฿)** | |

### 8.2 เปรียบเทียบกับ Blink Drive
- **Blink Drive:** 47,000 ฿ (ไม่รวม Comma 4) = **~82,000+ ฿ รวม**
- **ทำเอง:** ~42,000-45,500 ฿ รวมทุกอย่าง = **ประหยัด ~36,500-40,000 ฿**
- **ข้อแลก:** ต้องลงแรง modify harness และ setup software เอง

---

## 9. ข้อพิจารณาสำหรับประเทศไทย

### 9.1 ถนนไทย vs ถนนที่ openpilot ถูกเทรน

| ปัจจัย | ประเทศที่เทรน | ประเทศไทย | ผลกระทบ |
|--------|-------------|----------|---------|
| ฝั่งขับ | ชิดขวา (US, EU) พวงมาลัยซ้าย | ชิดซ้าย พวงมาลัยขวา (RHD) | ℹ️ ไม่น่ากังวล — openpilot ดูเส้นเลน ไม่สนว่าขับฝั่งไหน และทดสอบบน RHD (ออสเตรเลีย/ไทย) แล้ว |
| ความกว้างเลน | 3.5-3.7m | 3.0-3.5m (บางที่แคบกว่า) | ⚠️ Lane centering อาจ ping-pong |
| เส้นจราจร | ชัดเจน, สม่ำเสมอ | ไม่สม่ำเสมอ, จาง | ⚠️ Lane detection ลดประสิทธิภาพ |
| มอเตอร์ไซค์ | น้อย | เยอะมาก | ⚠️ Object detection อาจไม่ครบ |
| รถตุ๊กตุ๊ก | ไม่มี | มี | ⚠️ Unknown object class |
| สัญญาณไฟจราจร | มาตรฐาน | หลากหลาย | ⚠️ Traffic light detection |
| Speed bump | น้อย | เยอะ | ⚠️ Longitudinal ต้อง tune |
| U-turn | มี dedicated lane | บ่อยมาก, ไม่มี lane | ⚠️ ต้อง disengage |

### 9.2 กฎหมายไทย
- ไทยเพิ่งออก **5 มาตรฐานอุตสาหกรรมใหม่** เกี่ยวกับ automated driving (ส.ค. 2026)
- ยังไม่มีกฎหมายเฉพาะสำหรับ aftermarket ADAS
- ใช้งานบนถนนสาธารณะ = **ผู้ขับรับผิดชอบ 100%**
- openpilot เป็น **Level 2** — ผู้ขับต้องควบคุมตลอดเวลา

### 9.3 สภาพอากาศ
- อุณหภูมิสูง (35-40°C) → Comma 4 อาจ thermal throttle
- ฝนตกหนัก → กล้องมองไม่ชัด, lane detection ลด
- แสงแดดจ้า → กล้องอาจ overexpose
- openpilot 0.11.1 แก้ thermal threshold สำหรับ Comma 4 แล้ว (จาก 75°C เป็นสูงกว่า)

---

## 10. Roadmap แนะนำ

### Phase 1: Research & Setup (2-4 สัปดาห์)
- [ ] Clone `xieliwei/openpilot` branch `byd-upstream`
- [ ] Clone `bring-nirachornkul/openpilot` เปรียบเทียบ diff
- [ ] ศึกษา `BYD_ATTO3_ECU_REFERENCE.md` และ `can_analysis_mapping.md`
- [ ] ดาวน์โหลด `byd大全.dbc` จาก mypilot เป็น reference
- [ ] สั่งซื้อ Comma 4 + developer harness

### Phase 2: Harness Build (1-2 สัปดาห์)
- [ ] สั่ง BYD connector (TE 1-1355211-2 + 1-1670459-2)
- [ ] Wire harness ตาม pin mapping
- [ ] ทดสอบ continuity
- [ ] ติดตั้งบน Atto 3

### Phase 3: Software Setup (1-2 สัปดาห์)
- [ ] Flash openpilot 0.11.x + BYD fork ลง Comma 4
- [ ] Calibrate กล้อง (~100 กม. ขับ)
- [ ] Verify CAN communication (ดู signals ผ่าน cabana)
- [ ] ทดสอบ fingerprint matching

### Phase 4: Testing — Lateral Only (2-4 สัปดาห์)
- [ ] ทดสอบ lane keeping ในที่ปลอดภัย (ลานจอดรถ, ถนนเปล่า)
- [ ] ทดสอบบนทางด่วน/มอเตอร์เวย์ (เส้นจราจรชัด)
- [ ] บันทึก driving data สำหรับ tuning
- [ ] ปรับ steering ratio / torque parameters สำหรับถนนไทย

### Phase 5: Testing — Longitudinal (2-4 สัปดาห์)
- [ ] Enable longitudinal control (alpha)
- [ ] ทดสอบ ACC follow distance
- [ ] ทดสอบ braking response
- [ ] Tune สำหรับ traffic ไทย (stop-and-go เยอะ)

### Phase 6: Thailand Optimization (Ongoing)
- [ ] เก็บ driving data ถนนไทยจำนวนมาก
- [ ] ปรับ lane model สำหรับเส้นจราจรไทย
- [ ] เพิ่ม speed bump detection (ถ้าเป็นไปได้)
- [ ] แชร์ผลกับ community
- [ ] พิจารณา contribute กลับ official repo

### Phase 7: Integration กับ DiLink Apps (Bonus)
- [ ] ใช้ความรู้ DiLink SDK สร้าง companion app
- [ ] แสดงสถานะ openpilot บนหน้าจอ DiLink
- [ ] Link กับ EV Station Finder app
- [ ] แสดงข้อมูล vehicle diagnostics ร่วมกัน

---

## 11. ความเสี่ยงและข้อควรระวัง

### ⚠️ ความเสี่ยงสูง
1. **ไม่มี verified AEB pass-through** — ถ้า stock AEB ไม่ทำงานขณะ openpilot engaged อาจเป็นอันตราย
2. **Longitudinal ยังเป็น alpha** — อาจเบรคผิดจังหวะหรือเร่งไม่เหมาะสม
3. **ยังไม่ผ่าน official review** — อาจมี safety bug ที่ยังไม่ถูกค้นพบ

### ⚠️ ความเสี่ยงปานกลาง
4. **Thermal ในเมืองไทย** — Comma 4 อาจร้อนเกินในรถที่จอดกลางแดด
5. **เส้นจราจรไทยไม่ชัด** — Lane detection อาจผิดพลาดบนถนนบางเส้น
6. **มอเตอร์ไซค์ตัดหน้า** — Radar/vision อาจ detect ช้าเกินไป

### ✅ มาตรการป้องกัน
- **ทดสอบในที่ปลอดภัยก่อนเสมอ**
- **พร้อม disengage ทันทีเสมอ** — มือวางบนพวงมาลัย
- **ไม่ใช้ใน zone ที่ซับซ้อน** — วงเวียน, ทางแยกซับซ้อน, ใกล้โรงเรียน
- **เริ่มจาก lateral only** ก่อนเปิด longitudinal
- **ใช้บนทางด่วน/มอเตอร์เวย์** ก่อน แล้วค่อยลองถนนในเมือง

---

## Appendix A: Useful Links

| Resource | URL |
|----------|-----|
| opendbc PR #3880 | https://github.com/commaai/opendbc/pull/3880 |
| openpilot PR #39113 | https://github.com/commaai/openpilot/pull/39113 |
| Harness Issue #2065 | https://github.com/commaai/opendbc/issues/2065 |
| BYD Port Bounty #2017 | https://github.com/commaai/opendbc/issues/2017 |
| bring-nirachornkul fork | https://github.com/bring-nirachornkul/openpilot |
| qzwf fork | https://github.com/qzwf/openpilot |
| xieliwei fork | https://github.com/xieliwei/openpilot |
| mypilot (BYD+Geely) | https://github.com/yuluoqingcheng/openpilot-mypilot-community-dbcall |
| BYD Dolphin Hacking | https://github.com/wheregoes/byd-dolphin-hacking |
| BYD Global Factory Images | https://github.com/BYDcar/BYDGlobalFactoryImages1 |
| BYD opendbc (CAN DBC) | https://github.com/BYDcar/opendbc-byd |
| bukapilot (legacy) | https://github.com/kommuai/bukapilot |
| Car Porting Blog (Atto 3) | https://gadhadar.com/car-porting-byd-atto3-comma3x-openpilot-software-dev-environment-setup/ |
| Comma Car Porting Docs | https://docs.comma.ai/how-to/car-port/ |
| openpilot Official | https://github.com/commaai/openpilot |

## Appendix B: Glossary

| คำ | ความหมาย |
|----|----------|
| Lateral control | ควบคุมพวงมาลัย (lane keeping) |
| Longitudinal control | ควบคุมคันเร่ง/เบรค (ACC) |
| DBC file | CAN Database Container — ไฟล์ที่กำหนดว่า CAN message แต่ละ ID หมายความว่าอะไร |
| Harness | สายเชื่อมต่อระหว่าง Comma device กับรถ |
| Panda | Hardware จาก comma.ai ที่ทำหน้าที่ CAN bus interface |
| EPS | Electric Power Steering — พวงมาลัยไฟฟ้า |
| LKAS | Lane Keeping Assist System |
| LKS | Lane Keeping System (ปุ่มบนพวงมาลัย BYD) |
| ACC | Adaptive Cruise Control |
| AEB | Automatic Emergency Braking |
| safetyParam | Parameter ที่กำหนดขอบเขตความปลอดภัยใน Panda firmware |
| DiLink | ระบบ infotainment ของ BYD (Android-based) |
| Veoneer MVS4 | กล้อง ADAS stock ของ BYD Atto 3 |
| cabana | เครื่องมือจาก comma.ai สำหรับ decode CAN messages |
