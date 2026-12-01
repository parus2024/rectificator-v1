<p align="center">
  <img src="images/esphome-icon.png" alt="ESPHome Logo" width="80">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="images/ha-icon.png" alt="Home Assistant Logo" width="70">
</p>

<p align="center">
  <img src="images/rectificator-v1.jpg" alt="Appearance" width="500">
</p>

<p align="center">
    <img alt="Static Badge" src="https://img.shields.io/badge/made%20by-ParusSmartHome-blue">
    <img alt="Static Badge" src="https://img.shields.io/badge/version-v2.0%20Beta-green">
    <img alt="Static Badge" src="https://img.shields.io/badge/esphome min version-2026.9.1-red">
    <img alt="Static Badge" src="https://img.shields.io/badge/license-GNU GPLv3-orange">
</p>

# Rectificator V1 — Smart Rectification Column Controller on ESPHome

An automated controller for the **rectification and distillation** of raw alcohol and mash based on ESP32 and ESPHome. 
It manages heating power, fraction selection (heads/body/tails), cooling, maintains a start-stop temperature mode, displays information on a TFT screen, and provides voice announcements via "Alice" (Russian smart assistant) or RTTTL melodies. Operates independently of the internet and Home Assistant.

---

## ✨ Features

| Function | Description |
|---|---|
| 🔥 **Heater Power Control** | AC dimmer with PZEM-004T feedback, automatic power regulation (PI controller) |
| 🌡️ **4 Temperature Channels** | Cub, reflux, vapor, cooling water (DS18B20 on a single bus) |
| 🧪 **Fraction Selection** | Automatic valve switching: heads → body → tails |
| ⏱️ **Start-Stop Mode** | Selection based on temperature delta, atmospheric pressure compensation (BMP280), "spirit"/"mash" modes |
| 💧 **Cooling** | Fan and water pump control based on temperature, emergency shutdown |
| 🖥️ **TFT Display ST7789** | 320×240, settings menu, alert screens, screensaver, control help |
| 🎛️ **Encoder** | Menu navigation, brightness adjustment, column control |
| 🔊 **Audio** | DFPlayer Mini (MP3) or RTTTL melodies — switchable in the menu |
| 📱 **Home Assistant** | Full integration via ESPHome API, OTA updates, Web server |
| 📊 **Energy Monitoring** | PZEM-004T: voltage, power, energy consumption |

---

## 🛠️ Hardware

### Main Components

| Component | Purpose |
|---|---|
| **ESP32 WROOM-32** | Microcontroller |
| **ST7789V TFT 320×240** | SPI Display |
| **PZEM-004T v3** | Mains monitoring |
| **AC Dimmer (zero-cross)** | Heater control |
| **DS18B20 ×4** | Temperature sensors |
| **BMP280** | Atmospheric pressure |
| **DFPlayer Mini** | MP3 audio |
| **Encoder + Button** | Interface |
| **Selection Valves** | Heads/Body/Tails |
| **Heads Capacity Sensor** | XKC-25v |
| **Fan + Pump** | Cooling |
| **RTTTL Buzzer** | Sound |


> ⚠️ **Warning:** The AC Dimmer operates with **220 V mains**. Observe electrical safety, use optoisolation and fuses.

---

## 🧠 Operating Logic

### Modes

- **Auto** — full automatic rectification cycle: acceleration → stabilization → heads selection → body → tails → finish.
- **Manual** — manual control of valves and power via the menu, web page, or Home Assistant.

### Start-Stop by Temperature

Body selection is based on the temperature delta:
- **Start** (setting, default example 76.2 °C) — lower threshold for opening the body valve.
- **Stop** (setting, default example 76.8 °C) — upper threshold for closing (pause).
- **Atmospheric pressure** compensation (BMP280) — toggled in the menu.
- **"Mash"** mode uses separate thresholds: `Braga Start` / `Braga Stop`.

### Emergency Protections

| Condition | Action |
|---|---|
| Vapor temperature > `Vapor Alert` (85 °C) | Column is turned off, alert screen, siren |
| Water temperature > `Water Alert` (50 °C) | Column is turned off, alert screen, siren |
| Cub temperature > `Tank Stop` (99.6 °C) | Work completion, "Finish" screen, melody |
| Heads container is full | Transition to body selection |
| `Tank Hvost` is reached | Tails selection is turned on (if separate tails mode is enabled) |

### Automation (Intervals)

- **3 s** — Heater power PI controller (adaptive step).
- **10 s** — Fan speed PI controller based on water temperature.
- **5 s** — Valve switching logic, acceleration, cooling, alarms.
- **600 s** — Idle screensaver (9 minutes of inactivity).

---

## 🖥️ Display Interface

| Screen | Purpose |
|---|---|
| **Main** | Temperatures, power, voltage, mode, uptime, start-stop scale |
| **Help** | Instructions for encoder presses |
| **Menu** | Settings: switches, temperature thresholds, volume |
| **Alert (Water/Vapor)** | Flashing icon, large text |
| **Finish** | Congratulations on completing rectification |
| **Screensaver** | Clock, turns on during inactivity |

### Encoder Control

- **1 short press** — open help / "apply" in the menu
- **2 short presses** — scroll pages
- **3 short presses** — enter settings menu
- **1 long press (>1 sec)** — turn column on/off (on main screen) / return to main
- **Rotation** — menu navigation / brightness adjustment

---

## 🔐 Settings

```
wifi_ssid: "Your Network"
wifi_password: "Your Password"
api_encryption_key: "base64-key"  # also used for OTA encryption in newer ESPHome versions
```
Check substitutions.txt — the pins and DS18B20 addresses (0xd7..., 0x6f..., 0xc0..., 0x63...) are unique for each instance. Find your addresses in the ESPHome log (Found sensor 0x...).

## ⚙️ Parameter Configuration

All key parameters are exposed as `number` entities and **saved in NVS** (survive reboots).

| Parameter | ID | Default | Range | Purpose |
|---|---|---|---|---|
| **Power** | `power_number` | 480 W | 1–1000 | Target heater power (PZEM feedback) |
| **Power Ten** | `power_ten` | 1801 W | 1–3000 | Rated power of the installed heater |
| **Flegma** | `flegma` | 30 °C | 25–60 | Boiling start threshold (reflux) |
| **Start** | `start_number` | 76.2 °C | 70–90 | Lower start-stop threshold ("spirit" mode) |
| **Stop** | `stop_number` | 76.8 °C | 70–90 | Upper start-stop threshold ("spirit" mode) |
| **Braga Start** | `braga_start` | 78.2 °C | 70–90 | Lower start-stop threshold in "mash" mode |
| **Braga Stop** | `braga_stop` | 80.2 °C | 70–90 | Upper start-stop threshold in "mash" mode |
| **Water Work** | `water_work` | 40 °C | 30–50 | Cooling water operating temperature |
| **Water Alert** | `water_alert` | 50 °C | 40–70 | Emergency water temperature (shutdown) |
| **Vapor Alert** | `vapor_alert` | 85 °C | 70–100 | Emergency vapor temperature (shutdown) |
| **Tank Stop** | `tank_stop` | 99.6 °C | 70–100 | Cub temperature for ending distillation |
| **Tank Hvost** | `tank_hvost` | 99 °C | 70–100 | Cub temperature for starting tails selection |
| **Razgon Down CC** | `temp_cc` | 75 °C | 70–100 | Acceleration slowdown for raw alcohol |
| **Razgon Down Braga** | `temp_braga` | 87 °C | 70–100 | Acceleration slowdown for mash |
| **Alisa Volume** | `alisa_volume` | 20 | 0–30 | MP3 volume (DFPlayer) |

> 💡 All values can be edited both via the display menu (encoder) and from Home Assistant. Changes are applied automatically and saved in the ESP32's non-volatile memory.

## 🔧 Technical Details

- **Controllers:** Adaptive step controller for heater power; similar controller for fan speed.
- **Memory:** `globals` for `golovy_state`, NVS for all `number` entities.
- **Safety:** Emergency protections for vapor/water/cub, valve shutdown upon power off.

## 📊 Screenshots and Video
- [Firmware YAML file](rectificator_v1.yaml)
- [Appearance](images/rectificator-v1.jpg)
- [Appearance 1](images/rectificator-v1_1.jpg)
- Process graphs [t - tank, reflux, vapor](images/process.png)     [t - tank, start-stop](images/t_cub_start_stop.png)
- [Wiring Diagram](images/shema-rectificator-v1.jpg)
- [Voice notifications (files)](mp3/)
- 1) Overview, principle of operation [#1 YOUTUBE](https://youtu.be/_ipA28gBc1g)     [#1 RuTube](https://rutube.ru/video/26dd9c33cbbcfdeaafcb751230655977/)
- 2) Automation, menu, screen. [#2 YOUTUBE](https://youtu.be/Y4gh9lh1fmk)     [#2 RuTube](https://rutube.ru/video/1f48535604088356ebf7dae375a216cf/)
- 3) Integration with Home Assistant. Notifications. [#3 YOUTUBE](https://youtu.be/lsnjX1Ouhlc)    [#3 RuTube](https://rutube.ru/video/898e5b7e067826f1346b101db819eb72/)
- 4) Rectificator Parus-V2. Servo-controlled selection. Any control fantasies. ESPHome + Home Assistant. Automation, touchscreen. [#4 YOUTUBE](https://youtu.be/_W6nbvIzAo4)     [#4 RuTube](https://rutube.ru/video/d52fc9e26a97fb001dd972aaeec400fc/)

## 🔗 Additional Information Sources

- [Telegram channel](https://t.me/parus_smart)
- [MAX channel](https://max.ru/channel_parus_smart)

## 📄 License

This project is distributed under the GNU GPLv3 license.

## 🙏 Acknowledgements

- To the ESPHome community for an excellent framework.
- To Home Assistant for the integration.
- To you for using it! If the project is useful, please give it a ⭐ on GitHub.

*Created with ❤️ by ParusSmartHome. Version: 01.12.2026*
