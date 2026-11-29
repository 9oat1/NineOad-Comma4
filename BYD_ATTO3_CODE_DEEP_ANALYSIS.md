# BYD Atto 3 — Openpilot Code Deep Analysis
## วิเคราะห์โค้ดเชิงลึกจาก xieliwei/openpilot branch byd-upstream

**วันที่:** 29 พฤศจิกายน 2026
**Repo:** `xieliwei/openpilot` branch `byd-upstream`
**opendbc submodule:** `xieliwei/opendbc` commit `336dbb26`
**วิเคราะห์โดย:** Claude (สำหรับ NineOad)

---

## สารบัญ

1. [สถาปัตยกรรมไฟล์](#1-สถาปัตยกรรมไฟล์)
2. [DBC File — byd_atto3.dbc](#2-dbc-file--byd_atto3dbc)
3. [CarState — การอ่านสถานะรถ](#3-carstate--การอ่านสถานะรถ)
4. [CarController — การควบคุมรถ](#4-carcontroller--การควบคุมรถ)
5. [Safety Code — byd.h](#5-safety-code--bydh)
6. [Radar Interface](#6-radar-interface)
7. [CAN Message Flow Diagram](#7-can-message-flow-diagram)
8. [ECU & Firmware Fingerprints](#8-ecu--firmware-fingerprints)
9. [ข้อสังเกตและโอกาสพัฒนาสำหรับไทย](#9-ข้อสังเกตและโอกาสพัฒนาสำหรับไทย)

---

## 1. สถาปัตยกรรมไฟล์

```
opendbc_repo/opendbc/
├── car/byd/
│   ├── __init__.py
│   ├── values.py          # Platform config, safety params, car specs
│   ├── carstate.py        # อ่าน CAN → CarState struct
│   ├── carcontroller.py   # CarControl → CAN commands
│   ├── bydcan.py          # CAN message builders
│   ├── interface.py       # CarInterface (entry point)
│   ├── fingerprints.py    # ECU firmware versions
│   ├── radar_interface.py # Radar track parsing
│   └── tests/
│       └── test_byd.py    # Safety + behavior tests
├── dbc/
│   ├── byd_atto3.dbc      # 308 lines — main vehicle CAN
│   └── byd_radar_fd.dbc   # 220 lines — forward radar CAN-FD
└── safety/
    └── modes/
        └── byd.h           # 377 lines — Panda C safety firmware
```

---

## 2. DBC File — byd_atto3.dbc

### 2.1 ECU Nodes ที่กำหนดใน DBC
```
BU_: EPS ESP_ECU BCM VCU MPC_CAM ADAS_ECU MCU BSD
```

| Node | ชื่อเต็ม | หน้าที่ |
|------|----------|---------|
| EPS | Electric Power Steering | พวงมาลัยไฟฟ้า |
| ESP_ECU | Electronic Stability Program | ระบบเสถียรภาพ + ABS |
| BCM | Body Control Module | ประตู, ไฟ, หลังคา |
| VCU | Vehicle Control Unit | ควบคุมมอเตอร์/แบตเตอรี่ |
| MPC_CAM | Multi-Purpose Camera | กล้อง ADAS (Veoneer MVS4) |
| ADAS_ECU | ADAS Electronic Control Unit | ระบบช่วยขับ |
| MCU | Main Control Unit | Head unit (DiLink) |
| BSD | Blind Spot Detection | เรดาร์จุดบอด |

### 2.2 CAN Messages ทั้งหมด (25 messages)

#### กลุ่ม Control (openpilot ส่งคำสั่ง)
| CAN ID | Hex | ชื่อ | ขนาด | Sender | Hz | หน้าที่ |
|--------|-----|------|-------|--------|------|---------|
| 482 | 0x1E2 | STEERING_MODULE_ADAS | 8B | ADAS_ECU | 50 | **สั่ง steering angle** |
| 813 | 0x32D | ACC_HUD_ADAS | 8B | ADAS_ECU | 50 | **แสดง ACC HUD** |
| 814 | 0x32E | ACC_CMD | 8B | ADAS_ECU | 50 | **สั่ง acceleration** |
| 790 | 0x316 | LKAS_HUD_ADAS | 8B | MPC_CAM | 50 | **แสดง LKAS HUD** |
| 944 | 0x3B0 | PCM_BUTTONS | 8B | MCU | 20 | **ปุ่มบนพวงมาลัย** |

#### กลุ่ม Read (openpilot อ่านสถานะ)
| CAN ID | Hex | ชื่อ | Sender | Hz | Signals สำคัญ |
|--------|-----|------|--------|------|---------------|
| 85 | 0x055 | POWER_VCC | VCU | 1 | CHARGE_PLUGGED, POWER_ON |
| 287 | 0x11F | STEER_MODULE_2 | EPS | 100 | **STEER_ANGLE_2** (0.1 deg), DRIVER_EPS_TORQUE |
| 290 | 0x122 | WHEEL_SPEED | ESP | — | FL/FR/BL/BR wheel speeds |
| 307 | 0x133 | STALKS | BCM | — | LEFT/RIGHT_BLINKER |
| 496 | 0x1F0 | WHEELSPEED_CLEAN | ESP | 50 | **WHEELSPEED_CLEAN** (0.072 kph/LSB) |
| 508 | 0x1FC | STEERING_TORQUE | EPS | 50 | **DRIVER_TORQUE** (0.1 Nm), LKS_PREPARED, TARGET_ANGLE |
| 536 | 0x218 | EPB_STATUS | ESP | — | EPB_APPLIED |
| 544 | 0x220 | HV_DRIVE | VCU | 100 | DRIVE_STATE, MOTOR_CURRENT |
| 578 | 0x242 | DRIVE_STATE | VCU | 50 | BRAKE_PRESSED, **GEAR**, RAW_THROTTLE |
| 660 | 0x294 | METER_CLUSTER | BCM | — | ประตู 4 ฝั่ง, SEATBELT, TRUNK |
| 803 | 0x323 | CHARGE_STATUS | VCU | 10 | CHARGE_STATE, CHARGE_SOC |
| 834 | 0x342 | PEDAL | VCU | 50 | **GAS_PEDAL**, BRAKE_PEDAL |
| 836 | 0x344 | CHARGE_SESSION | VCU | 10 | CHARGE_SESSION_ACTIVE |
| 906 | 0x38A | ADAS_STATUS | ADAS | ~1 | GAS_PRESSED, ADAS_ACTIVE |
| 815 | 0x32F | PCW_ADAS | ADAS | — | **PCW_STATE** (0x36 = pre-warning) |
| 985 | 0x3D9 | CLUSTER_DISPLAY | BCM | 1 | ODOMETER (page 5) |
| 1031 | 0x407 | BODY_LOCK | BCM | — | LOCK_STATE, TRUNK_STATE |
| 1048 | 0x418 | BSD_RADAR | BSD | — | LEFT/RIGHT_APPROACH, RCW, RCTA |
| 1050 | 0x41A | SUNROOF_SHADE | BCM | ~2.4 | SUNROOF_POS, SUNSHADE_POS |

### 2.3 Steering Command Detail (0x1E2)

```
Byte 0-1: ANGLE_RATE_LIMIT (upper 10bit signed, lower 10bit signed)
Byte 2:   STEER_REQ_ACTIVE_LOW (bit 4), STEER_REQ (bit 5), E2E_ALIVE (bit 6-7)
Byte 3-4: STEER_ANGLE (16bit signed, 0.1 deg/LSB)
Byte 5:   SET_ME_FF = 0xFF
Byte 6:   SET_ME_F (lo nibble) + COUNTER (hi nibble)
Byte 7:   CHECKSUM = ~sum(bytes 0-6) & 0xFF
```

### 2.4 ACC Command Detail (0x32E)

```
Byte 0:   ACCEL_CMD (0.05 m/s² per LSB, offset -5.0, raw 100 = 0)
Byte 1:   ACC_ON_1, SET_ME_25_1
Byte 2:   ACC_ON_2, SET_ME_25_2
Byte 3:   DECEL_FACTOR, SET_ME_X8
Byte 4:   ACCEL_FACTOR, CMD_REQ_ACTIVE_LOW, SET_ME_1, standstill bits
Byte 5:   ACC control bits (REQ_NOT_STANDSTILL, CONTROLLABLE, OVERRIDE)
Byte 6:   COUNTER + SET_ME_XF
Byte 7:   CHECKSUM
```

---

## 3. CarState — การอ่านสถานะรถ

### 3.1 Data Flow
```
CAN Bus 0 (Private)     → cp     → speed, steering, brake, gas, gear, doors
CAN Bus 2 (Camera)      → cp_cam → ACC state, LKAS state, stock ACC/HUD values
```

### 3.2 Key State Readings

| State | CAN Source | Signal | แปลงค่า |
|-------|-----------|--------|---------|
| **Speed** | WHEELSPEED_CLEAN | WHEELSPEED_CLEAN | × 0.072 → kph → m/s |
| **Steering angle** | STEER_MODULE_2 (0x11F) | STEER_ANGLE_2 | × 0.1 → degrees |
| **Driver torque** | STEERING_TORQUE (0x1FC) | DRIVER_TORQUE | × 0.1 → Nm |
| **EPS torque** | STEER_MODULE_2 | DRIVER_EPS_TORQUE | raw (attenuated ~12x) |
| **Gas pressed** | PEDAL (0x342) | GAS_PEDAL | > 0 |
| **Brake pressed** | DRIVE_STATE (0x242) | BRAKE_PRESSED | boolean |
| **Gear** | DRIVE_STATE (0x242) | GEAR | 1=P, 2=R, 3=N, 4=D |
| **Blinkers** | STALKS (0x133) | LEFT/RIGHT_BLINKER | boolean |
| **Blind spot** | BSD_RADAR (0x418) | LEFT/RIGHT_APPROACH | != 0 |
| **Stock FCW** | PCW_ADAS (0x32F) | PCW_STATE | == 0x36 |
| **Stock AEB** | ACC_CMD (cam) | ACCEL_CMD | < -1.5 m/s² + ACC not active |
| **Doors** | METER_CLUSTER (0x294) | 4 doors + TRUNK | any open |
| **Seatbelt** | METER_CLUSTER | SEATBELT_DRIVER | not latched |
| **Parking brake** | EPB_STATUS (0x218) | EPB_APPLIED | debounced ~70ms |

### 3.3 EPS State Machine

```
eps_engaged:  LKS_PREPARED == 0  → openpilot มีควบคุม
eps_standby:  LKS_PREPARED == 1 AND CRUISE_ACTIVATED == 1  → ต้อง ack
eps_idle:     LKS_PREPARED == 1 AND CRUISE_ACTIVATED == 0  → พร้อม restore
```

### 3.4 Cruise/LKS Logic
```python
# ACC enabled = ACC_STATE in (3=ACTIVE, 5=FORCE_ACCEL) + LKS latch ON
cruise_enabled = acc_state in (3, 5) and lks_enabled

# LKS toggle: bus 0 LKAS_ON_BTN rising edge → toggle lks_enabled
# Bus 2 spoofs ถูก ignore
```

### 3.5 Driver Override Logic
```python
# Soft override: |driver_torque| > 22 Nm → steeringPressed
# Hard disengage: |driver_torque| > 100 Nm for 5 consecutive frames (100ms)
# → steeringDisengage = True
```

---

## 4. CarController — การควบคุมรถ

### 4.1 Architecture

```
CarController
├── LksCamera         # จัดการ camera LKS toggle on/off
│   ├── _update_camera_on()     # Debounce camera LKAS_STATE
│   ├── _want_camera()          # ต้องการ camera on/off?
│   ├── _start_pulse()          # เริ่ม LKS button pulse
│   └── update()                # Main LKS state machine
├── _steer_tx()       # Steering TX logic (warm-up, yield, standby ack)
├── _update_steering() # Apply angle limits, send 0x1E2 + 0x316
├── _apply_accel()    # Smooth acceleration transitions
├── _update_long()    # Send ACC_CMD + ACC_HUD
└── update()          # Main loop (100 Hz, steer at 50 Hz)
```

### 4.2 Steering Control Flow

```
1. Low-speed angle smoothing:
   - tau (time constant) = interp(speed, [0,10,20,30 kph], [0.3,0.3,0.15,0])
   - angle_filt += (target - angle_filt) × (dt / (tau + dt))

2. Rate limiting:
   - rate = interp(speed, [0,10,20,30 kph], [2,2,3,5] deg/frame)
   - desired_angle = clip(angle_filt, last ± rate)

3. VM-based angle limits:
   - apply_steer_angle_limits_vm() → ISO lateral accel + road roll

4. Warm-up sequence:
   - 2 frames REQ=0 at measured angle (panda rate-limit reference)
   - Then REQ=1

5. Driver yield:
   - steeringPressed → yield_hold = 25 frames (0.5s)
   - During yield: REQ=0, keep sending 0x1E2

6. EPS standby ack:
   - If EPS in standby mode → send REQ=0, ACTIVE_LOW=0 (ack pair)
   - 3 attempts, then latch fault + retry every 1s
```

### 4.3 Longitudinal Control Flow

```
1. Normal operation:
   - accel = clip(actuators.accel, -3.5, 2.0 m/s²)
   - Send ACC_CMD with accel value

2. Gas override (driver pressing gas while engaged):
   - Set gas_override = True
   - Resume ramp: step = 0.05 m/s² per frame (or 0.10 for hard decel)
   - Smooth transition back to openpilot control

3. Standstill hold:
   - hold = standstill AND accel ≤ 0
   - resume when speed > 2.0 m/s

4. Stock AEB passthrough:
   - If stockAeb detected → pass camera's ACC_CMD directly (byte-exact)

5. ACC state mapping:
   - 0 = OFF (camera says OFF)
   - 2 = ACC_ON (enabled but not active)
   - 3 = ACC_ACTIVE (openpilot controlling)
   - 5 = FORCE_ACCEL (gas override)
```

### 4.4 LKS Camera Management (LksCamera class)

สิ่งที่ซับซ้อนที่สุดในโค้ด — จัดการการ toggle กล้อง stock ADAS on/off:

```
เมื่อ openpilot engaged:
  → camera_on ต้อง = False (ไม่ให้ stock LKS แย่ง EPS)
  → ส่ง pulse LKAS_ON_BTN ผ่าน bus 2 เพื่อปิดกล้อง

เมื่อ openpilot disengaged:
  → รอ 2 วินาที (HUD quiet period)
  → แล้ว restore กล้อง (ถ้า LKS latch ON)
  → ต้องรอ EPS idle ก่อน (LKS_PREPARED=1, CRUISE=0)

Safety:
  → ห้าม pulse ขณะ EPS standby (จะ fault ACC)
  → ห้าม restore ขณะ LKAS_STATE == 4 (camera fault)
  → Bus 0 button press → lockout 500ms (ป้องกัน conflict)
  → Retry failed camera-off ทุก 2 วินาที
```

---

## 5. Safety Code — byd.h

### 5.1 Constants

```c
BYD_DRIVER_TORQUE_DISENGAGE = 1000    // 100.0 Nm (0.1 Nm/LSB)
BYD_DRIVER_TORQUE_FRAMES = 5          // 100ms at 50 Hz
BYD_WHEELSPEED_TO_KPH = 0.072f
BYD_PARAM_LKS_ON = 2U
BYD_PARAM_LONG_CONTROL = 4U
BYD_PARAM_PLATFORM_ATTO3 = 0x0100U
BYD_OP_STEER_TIMEOUT_US = 200000U     // 200ms
BYD_OP_HUD_TIMEOUT_US = 2000000U      // 2s
BYD_OP_HUD_CEILING_US = 2700000U      // 2.7s
```

### 5.2 Platform Safety Params (Atto 3)

```c
AngleSteeringParams:
  slip_factor = -0.0006166479
  steer_ratio = 17.5
  wheelbase = 2.72m

AngleSteeringLimits:
  max_angle = 3900          // 390 degrees
  angle_deg_to_can = 10.0   // 0.1 deg/LSB
  frequency = 50 Hz

LongitudinalLimits:
  max_accel = 2000           // 2.0 m/s²
  min_accel = -3500          // -3.5 m/s²
  inactive_accel = 0
```

### 5.3 RX Hook — สิ่งที่ Panda ตรวจสอบ

| CAN ID | Bus | สิ่งที่ตรวจ |
|--------|-----|------------|
| 0x11F | 0 | Steering angle → update angle_meas sample |
| 0x1FC | 0 | Driver torque → disengage if > 100 Nm for 100ms |
| 0x1F0 | 0 | Wheel speed → vehicle_moving flag |
| 0x242 | 0 | Brake pressed |
| 0x342 | 0 | Gas pressed |
| 0x3B0 | 0 | LKS button latch + SET/RES engage logic |
| 0x32D | 2 | ACC state from camera |
| 0x316 | 2 | Camera LKAS state |
| 0x32E | 2 | Camera ACC_CMD (AEB passthrough buffer) |

### 5.4 TX Hook — สิ่งที่ Panda อนุญาต/บล็อก

| CAN ID | Bus | กฎ |
|--------|-----|---|
| 0x1E2 | 0 | ✅ Steering — ต้อง platform known + angle limits pass |
| 0x316 | 0 | ✅ HUD — บันทึก timestamp |
| 0x32D | 0 | ✅ ACC HUD (long mode only) |
| 0x32E | 0 | ✅ ACC CMD — accel limits pass OR byte-exact camera match (AEB) |
| 0x3B0 | 0 | ⚠️ Cancel only while engaged (ห้าม SET/RES/LKS/distance) |
| 0x3B0 | 2 | ⚠️ Subset of last 2 stock frames; long blocks SET/RES/DEC/INC |

### 5.5 Forward Hook — Camera message blocking

```c
Bus 2 → Bus 0:
  0x1E2: BLOCK ถ้า openpilot ส่ง 0x1E2 ภายใน 200ms
  0x316: BLOCK ถ้า openpilot ส่ง 0x1E2/0x316 ภายใน 2s
         (ปล่อยผ่านถ้า camera LKAS_STATE=1/2 หรือ >2.7s)
  อื่นๆ: PASS THROUGH

Bus 0 → Bus 2:
  0x3B0: BLOCK ใน long mode (openpilot relay เอง)
  อื่นๆ: PASS THROUGH
```

### 5.6 Checksum Algorithm

```c
// Simple inverted sum
checksum = ~sum(data[0:7]) & 0xFF

// Radar: CRC8-J1850 with per-address XOR key
crc8_j1850(data) ^ BYD_RADAR_K1[address]
```

---

## 6. Radar Interface

### 6.1 Configuration
- **10 slots** (RADAR_TRACK_00 to RADAR_TRACK_09)
- **Trigger:** 0x289 (last slot = publish trigger)
- **DBC:** byd_radar_fd.dbc (CAN-FD, 220 lines)
- **Bus:** 1 (radar bus)

### 6.2 Track Processing

```python
สำหรับแต่ละ slot:
  - อ่าน TRACK_ID, LONG_DIST, LAT_DIST, VLEAD, CONFIDENCE
  - LONG_DIST วัดจาก rear axle → ลบ 3.6m = ระยะจาก bumper
  - Confidence filter: ≥ 0.30 ปกติ
  - Cut-in filter: ถ้า <20m AND |lat|<3.5m AND seen≥2 AND vlead>1 m/s → ลดเกณฑ์
  - Max range: 200m
  - vRel = vlead - v_ego
```

### 6.3 Idle Handling
- ถ้าไม่มี trigger message > 20 frames → clear all tracks
- Publish empty RadarData ทุก 5 frames ขณะ idle

---

## 7. CAN Message Flow Diagram

```
┌──────────────────────────────────────────────────────────────┐
│                     BYD Atto 3 CAN Architecture              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Bus 0 (Private CAN)          Bus 2 (Camera CAN)            │
│  ┌─────────┐                  ┌─────────┐                    │
│  │   EPS   │◄── 0x1E2 ───────│  Comma4 │                    │
│  │         │── 0x11F(angle)──►│ (Panda) │                    │
│  │         │── 0x1FC(torque)─►│         │                    │
│  └─────────┘                  │         │                    │
│  ┌─────────┐                  │         │── 0x1E2 (steer)──► │
│  │   VCU   │── 0x242(drive)──►│         │── 0x316 (HUD)────► │
│  │         │── 0x342(pedal)──►│         │── 0x32D (ACC HUD)► │
│  │         │── 0x055(power)──►│         │── 0x32E (ACC CMD)► │
│  └─────────┘                  │         │── 0x3B0 (buttons)► │
│  ┌─────────┐                  │         │                    │
│  │ ESP_ECU │── 0x1F0(speed)──►│         │◄── 0x32D (cam)──── │
│  │         │── 0x218(EPB)────►│         │◄── 0x32E (cam)──── │
│  └─────────┘                  │         │◄── 0x316 (cam)──── │
│  ┌─────────┐                  │         │◄── 0x32F (PCW)──── │
│  │   BCM   │── 0x133(stalk)──►│         │                    │
│  │         │── 0x294(doors)──►│         │   ┌─────────┐      │
│  └─────────┘                  │         │   │ MPC_CAM │      │
│  ┌─────────┐                  │         │   │(Veoneer)│      │
│  │   MCU   │── 0x3B0(btns)───►│         │   └─────────┘      │
│  │(DiLink) │                  └─────────┘                    │
│  └─────────┘                                                 │
│                              Bus 1 (Radar)                   │
│  ┌─────────┐                  ┌─────────┐                    │
│  │   BSD   │── 0x418 ────────►│  Radar  │── 0x280-0x289 ──► │
│  └─────────┘                  └─────────┘                    │
│                                                              │
└──────────────────────────────────────────────────────────────┘

Panda Forward Rules:
  Camera → Vehicle: BLOCK 0x1E2 (if OP active), BLOCK 0x316 (if OP active)
  Vehicle → Camera: BLOCK 0x3B0 (if long mode, OP relays)
```

---

## 8. ECU & Firmware Fingerprints

### 8.1 ECU Addresses

| ECU | Diagnostic Addr | Query | ตัวอย่าง FW |
|-----|----------------|-------|-------------|
| fwdCamera | 0x704 | F195 (Supplier SW) | `9c ad 19 06 04 00` / `9c a8 18 05 19 00` |
| ABS/ESP | 0x782 | F195 | `9c 50 17 0c 1b 01` / `9c 56 19 04 0a 01` |
| EPS | 0x783 | F195 | `9c 49 17 06 1e 00` / `9c 40 17 0c 06 00` |
| VCU (engine) | 0x7E0 | F195 | `75 53 18 04 14 23` / `75 67 18 04 14 37` / `75 71 18 0c 0a 41` |
| SRS (airbag) | 0x7F1 | F195 | `9c 45 18 01 1a 01` |
| fwdRadar | 0x7F2 | F195 | `9c a4 16 02 19 01` |

### 8.2 VIN Matching
```python
# WMI: LGX = BYD Auto Co., Ltd. (Shenzhen)
# Year codes: N=2022, P=2023, R=2024, S=2025
# Match: WMI + model year from VIS[0]
```

### 8.3 หมายเหตุ
- BYD **ปฏิเสธ** F188 (MANUFACTURER_SOFTWARE_VERSION)
- ใช้ **F195** (SUPPLIER_SOFTWARE_VERSION) แทน → 6 raw bytes
- fwdCamera เป็น **non_essential** (ถูกถอดออกเมื่อติด Comma)
- มี 3 VCU versions = รถที่ผ่าน dealer update

---

## 9. ข้อสังเกตและโอกาสพัฒนาสำหรับไทย

### 9.1 สิ่งที่ทำงานแล้ว ✅
1. **Lateral control** — Angle-based, 50 Hz, low-speed smoothing
2. **Longitudinal control** — Alpha, ACC takeover, standstill hold/resume
3. **Radar** — 10 tracks, 200m range, cut-in detection
4. **HUD** — Lane lines (green/grey/orange), lead shading, takeover warning
5. **Driver monitoring** — Torque-based override + disengage
6. **Stock AEB passthrough** — Byte-exact camera frame relay
7. **BSD/RCTA** — Blind spot display

### 9.2 สิ่งที่ต้องปรับสำหรับไทย 🔧

#### Steering Tuning
```python
# Low-speed rate อาจต้องปรับสำหรับ U-turn / parking ในไทย
LOW_SPEED_RATE_BP = [0., 2.78, 5.56, 8.33]   # 0, 10, 20, 30 kph
LOW_SPEED_RATE_V = [2., 2., 3., 5.]           # deg/frame — อาจเพิ่มที่ low speed

# Steering ratio อาจต่างกัน RHD vs LHD
steer_ratio = 17.5  # ต้อง verify กับ Atto 3 ไทย
```

#### Longitudinal Tuning
```python
# Stop-and-go traffic ไทยต้อง tune:
ACCEL_MIN = -3.5      # อาจ aggressive เกินไปสำหรับ city
ACCEL_MAX = 2.0       # ok
GAS_RESUME_STEP = 0.05  # อาจช้าเกินในรถติดไทย
STANDSTILL_RESUME_CLEAR_SPEED = 2.0  # m/s — ok
```

#### Radar Parameters
```python
BUMPER_TO_RADAR_ORIGIN_M = 3.60  # ต้อง verify กับ Atto 3 ไทย
MIN_CONF = 0.30  # อาจต้องเพิ่มถ้ามอเตอร์ไซค์ false positive เยอะ
CUTIN_MAX_LAT_M = 3.5  # อาจต้องลดสำหรับเลนแคบไทย
```

### 9.3 Integration กับ DiLink (โอกาสสำหรับ NineOad) 🚀

คุณมีความรู้ DiLink SDK ที่สามารถ:

1. **แสดงสถานะ openpilot บน DiLink**
   - อ่าน CAN messages เดียวกัน (0x32D ACC_STATE, 0x316 LKAS_STATE)
   - แสดงบนหน้าจอ 12.8" ของ Atto 3

2. **Voice control integration**
   - ใช้ voice assistant ของ DiLink สั่ง engage/disengage

3. **Diagnostic overlay**
   - แสดง CAN signals real-time จาก diagnostic app

4. **Custom alerts**
   - แจ้งเตือนเมื่อ openpilot disengage ผ่าน DiLink speaker

### 9.4 ความแตกต่างที่อาจมีระหว่าง Atto 3 ไทย vs อื่น

| ส่วน | อาจต่าง | ต้อง verify |
|------|---------|------------|
| Firmware versions | ✅ ไทยอาจมี FW ต่างจาก AU/EU | fingerprints.py |
| CAN message IDs | ❌ น่าจะเหมือนกัน (platform เดียว) | cabana |
| Steering ratio | ⚠️ อาจต่างเล็กน้อย RHD | ทดสอบจริง |
| Radar offset | ⚠️ BUMPER_TO_RADAR ต้อง verify | วัดจริง |
| ADAS features | ⚠️ ไทยอาจ disable บาง feature | OTA version |

---

## Appendix: Quick Start Commands

### Clone repo
```bash
git clone --single-branch -b byd-upstream https://github.com/xieliwei/openpilot.git
cd openpilot
git submodule update --init opendbc_repo panda
```

### ดู DBC ใน cabana
```bash
cd opendbc_repo
python3 -m opendbc.can.dbc_parser opendbc/dbc/byd_atto3.dbc
```

### Flash openpilot ลง Comma 4
```
# บน Comma 4 device:
installer.comma.ai/xieliwei/byd-upstream
```

### ดู CAN traffic จริง
```bash
# SSH เข้า Comma 4:
cd /data/openpilot
python3 tools/canbusparser/main.py
```
