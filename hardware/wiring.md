# Hardware & Wiring

## Hardware Used in This Build

### Main Controller Board

**WeMos D1 ESP-WROOM-02 ESP8266 NodeMCU WiFi Module with 18650 Battery Charging**

This board was specifically chosen because it integrates everything needed in one package:

| Feature | Detail |
|---|---|
| Microcontroller | ESP8266 (ESP-WROOM-02 module) |
| USB-Serial chip | CH340 |
| Battery charger IC | TP5410 — handles Li-ion CC/CV charging |
| Boost converter | Integrated 3.7V → 5V for ESP8266 power |
| Battery holder | Onboard 18650 slot (flat top cells only) |
| Charge current | 500mA |
| Input | Micro USB 5V |
| Power switch | Physical ON/OFF for battery circuit |
| Deep sleep | Supported via D0 → RST solder jumper |
| Buttons | FLASH (GPIO0) and RESET |

> ⚠️ **Windows users:** The CH340 chip may conflict with Intel AMT which occupies COM3 on some business laptops. Use macOS for first flash or check Device Manager for the correct COM port.

> ⚠️ **USB input:** This board accepts **5V via Micro USB only**. Never connect the raw 18V DC output of the solar panel directly.

---

### Solar Panel

**10W Monocrystalline Solar Panel with dual USB output**

| Specification | Value |
|---|---|
| Panel power | 10W |
| DC output (DC5521) | 18V ± 5% / 600mA — **not used in this build** |
| USB output | 5V regulated / 1.5A total (2 ports) |
| Open circuit voltage | 21.6V ± 5% |
| Operating voltage | 18V ± 5% |

The **USB 5V port** is used to power and charge the board. The DC5521 18V port is left disconnected.

> ⚠️ The USB output requires adequate sunlight for stable 5V. The 18650 battery buffers power during low-light conditions and overnight.

---

### Battery

**18650 Li-ion Cell — flat top, protected**

Recommended cells: Samsung INR18650-30Q, LG MJ1, Panasonic NCR18650B

| Specification | Value |
|---|---|
| Nominal voltage | 3.7V |
| Capacity | 3000–3500mAh |
| Chemistry | Li-ion |
| Type | Flat top (button top will not make contact in holder) |
| Protection | Protected cell recommended |

---

### Temperature Probe

**DS18B20 Waterproof Stainless Steel Temperature Probe**

| Specification | Value |
|---|---|
| Interface | 1-Wire (single data line) |
| Voltage | 3.0–5.5V |
| Temperature range | -55°C to +125°C |
| Accuracy | ±0.5°C (-10°C to +85°C) |
| Cable length | 1m (standard) |
| Resolution | 9–12 bit configurable |

Suitable for boiler pipe surface mounting or immersion in thermowell.

---

## Full Parts List

| Component | Specification | Approx Cost |
|---|---|---|
| WeMos D1 ESP-WROOM-02 with 18650 holder | ESP8266, CH340, TP5410, integrated boost | ~€8 |
| 18650 Li-ion cell | Samsung/LG/Panasonic, 3000mAh+, flat top, protected | ~€5 |
| DS18B20 waterproof probe | Stainless steel, 1m cable | ~€2 |
| 10W solar panel | 18V, with USB 5V regulated output | ~€15 |
| USB-A to Micro-USB cable | Solar panel → board power | ~€1 |
| 4.7kΩ resistor | 1/4W — 1-Wire pull-up | ~€0.10 |
| 470kΩ resistor ×2 | 1/4W — voltage dividers (A0 and D5) | ~€0.20 |
| 150kΩ resistor | 1/4W — battery divider lower leg | ~€0.10 |
| 330kΩ resistor | 1/4W — solar detection divider lower leg | ~€0.10 |
| 10kΩ resistor | 1/4W — D5 pull-down to GND | ~€0.10 |
| IP65 enclosure | Junction box ~10×6×4cm | ~€4 |
| PG7 cable glands ×2 | Probe wire + solar cable entry | ~€1 |
| Jumper cap | OTA override on D6 header | ~€0.10 |
| Perfboard or small breadboard | For resistor connections | ~€1 |

**Total (excluding solar panel): ~€23**
**Total (including solar panel): ~€38**

---

## Wiring Schematic

```
                    SOLAR PANEL
                    ┌─────────────────────────┐
                    │  DC5521 (18V) ─── UNUSED│
                    │  USB-A 5V ──────────────┼──── USB-A to Micro-USB cable
                    └─────────────────────────┘                │
                                                               │
                    ┌──────────────────────────────────────────┘
                    │
                    ▼
        ┌───────────────────────────┐
        │   Micro USB (5V in)       │
        │                           │
        │   [TP5410 Charging IC]    │◄──── 18650 in holder (3.7V)
        │   [Boost 3.7V → 5V]      │
        │                           │
        │   SW (ON/OFF) ────────────┼──── must be ON
        │                           │
        │   ESP8266 (3.3V internal) │
        │                           │
        │   3V3 ────────────────────┼──── DS18B20 RED wire
        │   GND ────────────────────┼──── DS18B20 BLACK wire
        │   D4  ────────────────────┼──── DS18B20 YELLOW/WHITE wire
        │                           │       │
        │   D4  ────────────────────┼── 4.7kΩ ──── 3V3  (pull-up)
        │                           │
        │   A0  ────────────────────┼──── 470kΩ ──┬── BAT pin (3.7-4.2V)
        │                           │             │
        │                           │           150kΩ
        │                           │             │
        │                           │            GND
        │                           │
        │   D5  ────────────────────┼──── 470kΩ ──┬── USB 5V rail
        │                           │             │
        │                           │           330kΩ
        │                           │             │
        │   D5  ────────────────────┼── 10kΩ ────GND  (pull-down)
        │                           │
        │   D6  ────────────────────┼──── [jumper cap] ──── GND  (OTA override)
        │                           │
        │   D0  ────────────────────┼──── RST  (deep sleep wake - solder last)
        │                           │
        │   GND ────────────────────┼────────────GND
        └───────────────────────────┘
```

---

## Pin Reference

| Board Pin | GPIO | Function | Notes |
|---|---|---|---|
| D4 | GPIO2 | DS18B20 1-Wire data | 4.7kΩ pull-up to 3V3 required |
| A0 | ADC | Battery voltage | 470kΩ/150kΩ divider required |
| D5 | GPIO14 | Solar present detection | 470kΩ/330kΩ divider + 10kΩ pull-down |
| D6 | GPIO12 | OTA override | Jumper to GND to stay awake |
| D0 | GPIO16 | Deep sleep wake | Must be jumpered to RST |

---

## Voltage Dividers

### Battery Voltage (BAT → A0)
Scales 3.0–4.2V down to 0.7–0.97V for ESP8266 ADC (max 1.0V input)

```
BAT pin (3.0–4.2V)
    │
   470kΩ
    │
    ├──→ A0 pin
    │
   150kΩ
    │
   GND
```

Multiply factor in ESPHome config: `4.33`
Calibrate by measuring actual battery voltage with multimeter and adjusting the multiply value.

### Solar Detection (USB 5V → D5)
Scales 5V down to ~2.06V for GPIO input (max 3.3V)

```
USB 5V rail
    │
   470kΩ
    │
    ├──→ D5 pin
    │
   330kΩ
    │
   GND
```

10kΩ pull-down between D5 and GND ensures LOW reading when solar absent.

---

## DS18B20 Probe

### Wire Colours
| Wire | Connection |
|---|---|
| Red | 3V3 |
| Black | GND |
| Yellow or White | D4 (data) |

### Mounting on Boiler Pipe
1. Clean and sand a small area of pipe
2. Apply thermal paste (CPU paste works well)
3. Press DS18B20 flat against pipe
4. Wrap tightly with aluminium tape
5. Cover with foam pipe insulation to prevent ambient air influence

---

## Assembly Order

1. Insert 18650 battery into holder
2. Wire DS18B20 probe with 4.7kΩ pull-up → flash and verify temperature reading
3. Wire BAT → A0 voltage divider → verify battery % reading, calibrate multiply value
4. Wire USB 5V → D5 voltage divider + 10kΩ pull-down → verify solar detection
5. Wire D6 → jumper header for OTA override
6. Solder D0 → RST jumper **last**, after all OTA testing complete
7. Flash final config with deep sleep enabled
8. Seal in IP65 enclosure with PG7 cable glands

---

## OTA Update Procedure

Once deep sleep is active:

1. Insert jumper cap between D6 and GND
2. Wait for next wake cycle (up to 60 min in critical battery mode)
3. Device will stay awake due to OTA override
4. Flash new firmware via OTA:
   ```bash
   python3 -m esphome run boiler-sensor.yaml
   ```
5. Remove jumper cap — device resumes normal sleep cycles

---

## Power Budget

| Condition | Sleep duration | Avg current |
|---|---|---|
| Solar present, battery > 3.8V | 5 min | ~4mA |
| No solar, battery > 3.8V | 10 min | ~2mA |
| No solar, battery 3.5–3.8V | 20 min | ~1mA |
| No solar, battery < 3.5V | 60 min | ~0.4mA |

### Solar Self-Sufficiency (Athens, Greece)
- Daily consumption @ 5min interval: ~18 Wh
- 10W panel winter yield (~3 peak sun hours): ~25.5 Wh/day
- **Net surplus even in December: ~7.5 Wh/day ✅**

---

## Boiler Installation

### Thermowell Requirements

Tri-source boilers (solar / gas-oil / electric) typically have **two thermowell pockets** on the tank or heating element:

| Pocket | Occupant | Notes |
|---|---|---|
| **First (primary)** | Safety thermostat | Factory fitted — do not remove or modify |
| **Second (secondary)** | DS18B20 probe | Available for monitoring sensor |

> The safety thermostat in the primary pocket is a **critical protection device** — it cuts power to the heating element if the tank overheats. Never remove or replace it with the DS18B20.

### Probe Sizing

Standard thermowell pockets on domestic boilers accept probes with a **6mm diameter** — this matches the standard waterproof DS18B20 stainless steel probe.

Verify your boiler's thermowell diameter before purchasing. If the pocket is larger, a thermowell adapter or thermal paste packing will be needed to ensure good thermal contact.

### Probe Insertion

1. Ensure boiler is **powered off and cooled** before opening any pockets
2. Remove the thermowell cap from the **secondary pocket**
3. Apply a small amount of **thermal paste** to the DS18B20 probe tip
4. Insert probe fully into thermowell — tip must reach the bottom for accurate readings
5. Secure cable with a cable clamp to prevent pull-out
6. Route cable to the sensor enclosure via a weatherproof conduit or cable gland

### Expected Temperature Readings

| Boiler State | Typical Reading |
|---|---|
| Cold / standby | 15–25°C (ambient) |
| Solar heating active | 35–65°C (rising) |
| Target temperature reached | 55–65°C (depending on thermostat setting) |
| Electric element active | 60–75°C |
| Safety thermostat threshold | ~85–90°C (cut-off) |

### Home Assistant Automation Logic

With temperature visibility, typical automations include:

- **Suppress electric heating** — if boiler temperature > 55°C, solar has done the job, turn off electric element
- **Morning boost alert** — if temperature < 35°C at 06:00, notify that solar gain overnight was insufficient
- **Overheat warning** — if temperature > 80°C, send alert (safety thermostat should have fired)
- **Solar efficiency tracking** — log temperature rise during daylight hours to measure solar collector performance

---

## Calibration

### Battery Voltage Calibration

The battery voltage reading depends on the exact resistor values used in the divider. Component tolerances (typically ±5%) mean the calculated multiply factor of `4.33` may not be accurate for your specific resistors.

**Procedure:**

1. With the device running and battery connected, measure the actual battery voltage with a multimeter across the 18650 terminals
2. Note the voltage reported by ESPHome in the logs or HA
3. Calculate the correction factor:

```
correct_multiply = 4.33 × (multimeter_reading / esphome_reading)
```

**Example:**
- Multimeter reads: 3.85V
- ESPHome reports: 3.71V
- Corrected multiply: `4.33 × (3.85 / 3.71)` = **4.50**

Update in `boiler-sensor.yaml`:
```yaml
  - platform: adc
    pin: A0
    filters:
      - multiply: 4.50   # ← your calibrated value
```

Reflash via OTA.

---

### Hardware vs Software Calibration

There are two approaches to calibration — choose based on your preference:

#### Option A — Software (recommended, no soldering)

Adjust the `multiply` value in the ESPHome config as described above. Simple, reversible, no components needed.

#### Option B — Hardware (precise, permanent)

Replace the 150kΩ lower leg resistor of the battery voltage divider with a **trimmer potentiometer (trimpot)** in the 100–200kΩ range. This allows physical adjustment with a screwdriver until the reading matches the multimeter exactly.

```
BAT pin (3.0–4.2V)
    │
   470kΩ  (fixed)
    │
    ├──→ A0 pin
    │
  [150kΩ trimpot]  ← adjust until reading matches multimeter
    │
   GND
```

Advantages of hardware calibration:
- No firmware changes needed
- Survives config rewrites
- More precise for wider voltage ranges

Trimpot recommendation: **Bourns 3296W 200kΩ** or equivalent single-turn cermet trimpot.

---

### DS18B20 Temperature Calibration

The DS18B20 is factory calibrated to ±0.5°C accuracy. For most boiler monitoring use cases this is sufficient. If you need higher accuracy, ESPHome supports an offset correction:

```yaml
  - platform: dallas_temp
    address: 0x0000000000000000
    name: "Boiler Temperature"
    filters:
      - offset: -0.5   # adjust based on comparison to reference thermometer
```

**Procedure:**
1. Place the probe in a water bath at a known temperature (e.g. ice water = 0°C, boiling water = 100°C at sea level)
2. Compare ESPHome reading to reference
3. Apply offset in config
