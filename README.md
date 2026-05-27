# Solar-Powered Tri-Source Boiler Temperature Monitor

[![ESPHome](https://img.shields.io/badge/ESPHome-2025.x-blue)](https://esphome.io)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-compatible-green)](https://www.home-assistant.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## The Problem This Solves

Modern domestic hot water systems often combine three heat sources:

- ☀️ **Solar thermal** — primary, free energy from roof collectors
- 🔥 **Gas/oil boiler** — backup when solar is insufficient
- ⚡ **Electric heating element** — emergency or off-peak top-up

The challenge: without temperature visibility, the boiler or electric element fires unnecessarily — even when solar has already heated the tank to the required temperature. This wastes energy and money.

This project adds a **wireless, self-powered temperature sensor** to the boiler circuit that reports to Home Assistant, enabling automations to suppress electric or boiler heating when the tank is already at or near target temperature from solar gain alone.

---

## How It Works

A waterproof DS18B20 probe is attached to the boiler flow or tank pipe. The sensor node wakes periodically, reads the temperature, publishes it to Home Assistant via ESPHome native API, and goes back to deep sleep. Home Assistant can then:

- Display current boiler temperature on a dashboard
- Trigger alerts when temperature is above/below thresholds
- Suppress electric element or boiler firing via smart switches when solar has already done the job
- Log historical temperature for energy analysis

The entire node is **self-powered** — a 10W solar panel charges an 18650 battery which powers the ESP8266. No mains wiring needed, making it suitable for outdoor boiler installations, pump houses, or any location without convenient power.

---

## Features

- **DS18B20** waterproof temperature probe — accurate to ±0.5°C
- **Fully solar powered** via 10W panel with USB 5V output
- **18650 Li-ion battery** buffer — covers nights and multiple cloudy days
- **Adaptive deep sleep** — automatically extends sleep duration when battery is low or solar unavailable, maximising autonomy
- **Battery state of charge** monitoring via ADC voltage divider
- **Solar presence detection** — knows when panel is producing
- **OTA update override** — insert jumper on D6 to stay awake for firmware updates without opening the enclosure
- **Home Assistant** integration via ESPHome native API — no MQTT broker required
- **Web dashboard** at device IP for direct local monitoring
- **Fallback AP** — if WiFi unavailable, device creates its own access point for recovery

---

## Hardware

See [hardware/wiring.md](hardware/wiring.md) for full parts list, wiring schematic, voltage divider calculations, and assembly instructions.

### Key Components

| Component | Purpose |
|---|---|
| WeMos D1 ESP-WROOM-02 with 18650 holder | Main controller + integrated battery management (TP5410) |
| 18650 Li-ion cell (3000mAh, flat top) | Energy buffer |
| DS18B20 waterproof stainless probe | Temperature sensing |
| 10W / 18V solar panel (with USB 5V output) | Primary power source |
| Voltage dividers (470kΩ/150kΩ, 470kΩ/330kΩ) | Battery monitoring + solar detection |
| IP65 enclosure + PG7 cable glands | Weatherproof housing |

**Total build cost: ~€22–30** (excluding solar panel)

---

## Software

Built with [ESPHome](https://esphome.io) 2025.x or later.

### Adaptive Sleep Logic

The device automatically adjusts its reporting interval based on available power:

| Condition | Sleep Duration | Avg Current Draw |
|---|---|---|
| Solar present + battery > 3.8V | 5 min | ~4mA |
| No solar + battery > 3.8V | 10 min | ~2mA |
| No solar + battery 3.5–3.8V | 20 min | ~1mA |
| No solar + battery < 3.5V | 60 min | ~0.4mA |

### OTA Update Procedure

Once deep sleep is active, insert a jumper between **D6** and **GND** on the board header. On the next wake cycle the device stays awake indefinitely. Flash OTA normally, then remove the jumper to resume sleep operation. No need to open the enclosure or connect a USB cable.

---

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/sir-timid/boiler-sensor.git
cd boiler-sensor
```

### 2. Install ESPHome

```bash
pip3 install esphome
```

### 3. Configure secrets

```bash
cp esphome/secrets.example.yaml esphome/secrets.yaml
nano esphome/secrets.yaml
```

Fill in your WiFi credentials, API password and OTA password.

### 4. Find your DS18B20 address

Flash the config with address `0x0000000000000000` first. Check the ESPHome logs:

```bash
python3 -m esphome logs esphome/boiler-sensor.yaml
```

Look for a line like:
```
Found sensors: 0x3C01144B6249FF28
```

Update `boiler-sensor.yaml` with your probe's unique address.

### 5. First flash (USB required — Mac recommended)

```bash
python3 -m esphome run esphome/boiler-sensor.yaml --device /dev/cu.usbserial-XXXX
```

On Windows (note: Intel AMT may conflict with COM3 — use Mac or check Device Manager for actual port):
```bash
python3 -m esphome run esphome/boiler-sensor.yaml --device COM4
```

> **Note:** The WeMos D1 ESP-WROOM-02 uses a CH340 USB-serial chip. macOS generally handles this more reliably than Windows for first flash. All subsequent updates are OTA.

### 6. All subsequent updates via OTA

```bash
python3 -m esphome run esphome/boiler-sensor.yaml
```

### 7. Add to Home Assistant

```
Settings → Devices & Services → Add Integration → ESPHome
Host: <device IP>
Port: 6053
Password: <your api_password>
```

All entities are auto-discovered — no manual configuration needed.

---

## Home Assistant Entities

| Entity | Type | Description |
|---|---|---|
| `sensor.boiler_temperature` | Temperature °C | DS18B20 probe reading |
| `sensor.battery_voltage` | Voltage V | Raw 18650 battery voltage |
| `sensor.battery_level` | Percentage % | State of charge (0–100%) |
| `binary_sensor.solar_present` | Boolean | Solar panel producing power |
| `binary_sensor.ota_mode` | Boolean | OTA override jumper inserted |

### Example Automation — Suppress Electric Heating

```yaml
automation:
  - alias: "Suppress electric heating when solar has heated boiler"
    trigger:
      - platform: numeric_state
        entity_id: sensor.boiler_temperature
        above: 55
    action:
      - service: switch.turn_off
        target:
          entity_id: switch.electric_heating_element
```

---

## Power Budget

### Daily Energy Balance

| Location | Season | Peak Sun Hours | Panel Yield | Daily Consumption | Surplus |
|---|---|---|---|---|---|
| Athens, Greece | Winter | ~3h | ~25.5 Wh | ~18 Wh | **+7.5 Wh ✅** |
| Athens, Greece | Summer | ~6h | ~51 Wh | ~18 Wh | **+33 Wh ✅** |
| Northern Europe | Winter | ~1.5h | ~12.8 Wh | ~18 Wh | **-5.2 Wh ⚠️** |

> For northern European installations in winter, consider a 20W panel or 2× 18650 battery pack.

### Battery Autonomy (18650 3000mAh, no solar)

| Reporting interval | Avg current | Autonomy |
|---|---|---|
| 5 min | ~4mA | ~30 days |
| 10 min | ~2mA | ~60 days |
| 60 min (critical) | ~0.4mA | ~300 days |

---

## Important Notes

- **Never connect the DC5521 18V raw output** of the solar panel to this board — use the regulated USB 5V output only
- **D0 → RST jumper** must be soldered for deep sleep wake to work — solder this last, after all OTA setup is complete
- **Battery voltage divider** multiply factor in config (`4.33`) should be calibrated by comparing ESPHome reading to a multimeter measurement
- Use a **flat top 18650** cell — button top cells may not make reliable contact in the holder
- Board runs warm during simultaneous charging + operation — this is normal for the TP5410 IC

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

## Author

[sir-timid](https://github.com/sir-timid)

Built and tested in Athens, Greece 🇬🇷
