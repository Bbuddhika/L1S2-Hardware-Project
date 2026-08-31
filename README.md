<div align="center">

<img src="Images/Poster.jpeg" alt="Project Poster" width="100%"/>

<br/>

# 🌍 Smart Solar-Powered Environmental Monitoring System

### *An IoT-Based Outdoor Air Quality Monitor with Dual Connectivity & Data Quality Validation*

[![IEEE Publication](https://img.shields.io/badge/IEEE-ICIPRoB%202026-blue?style=for-the-badge&logo=ieee)](https://ieeexplore.ieee.org/document/11497796/)
[![Live Dashboard](https://img.shields.io/badge/Live%20Dashboard-UOM%20Air-green?style=for-the-badge&logo=airplayvideo)](https://uomair.ct.ws/?i=1)
[![Platform](https://img.shields.io/badge/Platform-ESP32-red?style=for-the-badge&logo=espressif)](https://www.espressif.com/)
[![Connectivity](https://img.shields.io/badge/Connectivity-GSM%20SIM900A-orange?style=for-the-badge)](https://www.simcom.com/)
[![Power](https://img.shields.io/badge/Power-Solar%2012W-yellow?style=for-the-badge)](https://en.wikipedia.org/wiki/Solar_panel)

<br/>

> **A fully autonomous, solar-powered IoT system that monitors outdoor air quality in real time — designed for remote and rural areas with zero dependence on grid power.**

<br/>

🌐 **[Live Monitoring Dashboard →](https://uomair.ct.ws/?i=1)**

</div>

---

## 📰 Research Publication

<div align="center">

[![IEEE](https://img.shields.io/badge/Published-IEEE%20Xplore-00629B?style=for-the-badge&logo=ieee&logoColor=white)](https://ieeexplore.ieee.org/document/11497796/)

</div>

> **"A Solar-Powered IoT-Based Outdoor Air Quality Monitoring System with Dual Connectivity and Data Quality Validation"**
>
> Published in the proceedings of the **International Conference on Image Processing and Robotics (ICIPRoB 2026)**.
>
> 📄 **[Read the Full Paper on IEEE Xplore →](https://ieeexplore.ieee.org/document/11497796/)**

---

<div align="center">

### 🏭 Final Product

| Enclosure Interior | FIT Expo Showcase |
|:------------------:|:-----------------:|
| <img src="Images/Inside the Enclosure.jpeg" alt="Inside the Enclosure" width="420"/> | <img src="Images/FIT Expo.jpeg" alt="FIT Expo" width="420"/> |

</div>

---

## ⚡ Key Features

| Feature | Details |
|---------|---------|
| 🌡️ **Multi-Sensor Suite** | AHT10 (Temp/Humidity), BMP280 (Pressure), PMS5003 (PM2.5/PM10), MH-Z19C (CO₂), MICS5524 (CO) |
| 📡 **Dual Connectivity** | GSM SIM900A for GPRS uploads + W25Q128 Flash for offline buffering |
| ☀️ **Solar Powered** | 12W Solar Panel + 2S3P 18650 Li-ion Battery Pack (71 Wh) |
| 🕐 **Accurate Timestamps** | DS3231 RTC for precise offline time-stamped data logging |
| ☁️ **Cloud Integration** | Automatic upload to ThingSpeak / Google Cloud |
| 📲 **SMS Alerts** | Automatic SMS notifications on GSM reconnect with buffered data summary |
| 🔋 **BMS Protection** | 2S BMS for overcharge/over-discharge safety |
| 🌐 **Live Dashboard** | Real-time monitoring at [uomair.ct.ws](https://uomair.ct.ws/?i=1) |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    ☀️  SOLAR PANEL (12W)                        │
│                           │                                     │
│                    TP5100 Charger                               │
│                           │                                     │
│              2S3P 18650 Battery Pack (71 Wh)                   │
│                           │                                     │
│                    Power Distribution                           │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                       ESP32 (MCU)                               │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   SENSOR ARRAY                           │  │
│  │  AHT10 │ BMP280 │ PMS5003 │ MH-Z19C │ MICS5524         │  │
│  │  Temp  │  Pres  │ PM2.5/10│   CO₂   │    CO            │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              CONNECTIVITY & STORAGE                      │  │
│  │  SIM900A (GSM/GPRS) │ W25Q128 (Flash) │ DS3231 (RTC)   │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────┬───────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
   ┌──────▼──────┐   ┌────────▼──────┐   ┌───────▼──────┐
   │  ThingSpeak │   │ Google Cloud  │   │  SMS Alert   │
   │  Dashboard  │   │   Storage     │   │  (On Recon.) │
   └─────────────┘   └───────────────┘   └──────────────┘
```

---

## 📡 How It Works

```
┌─────────────────────────────────────────────────────┐
│  Every 5 Minutes:                                   │
│                                                     │
│  1️⃣  Sensors collect environmental data            │
│        │                                            │
│  2️⃣  ESP32 processes & validates data quality      │
│        │                                            │
│        ├──[GPRS Available]──────────────────────►  │
│        │         HTTP GET → ThingSpeak / GCloud     │
│        │                                            │
│        └──[GPRS Unavailable]───────────────────►   │
│                  Store in W25Q128 Flash             │
│                  (with DS3231 timestamp)            │
│                                                     │
│  3️⃣  On GSM Reconnection:                          │
│        ├── Upload all buffered data                 │
│        └── Send SMS: downtime info + last values   │
└─────────────────────────────────────────────────────┘
```

---

## 🔋 Power System

```
Solar Panel (12W)
       │
  TP5100 Charger (CC/CV Control)
       │
  ┌────▼────────────────────────┐
  │  2S3P 18650 Battery Pack    │
  │  ┌──┐ ┌──┐ ┌──┐            │
  │  │🔋│ │🔋│ │🔋│  ← Series 1│
  │  └──┘ └──┘ └──┘            │
  │  ┌──┐ ┌──┐ ┌──┐            │
  │  │🔋│ │🔋│ │🔋│  ← Series 2│
  │  └──┘ └──┘ └──┘            │
  │                             │
  │  6 × 18650 @ 3200 mAh each │
  │  Capacity: 9600 mAh / 71Wh  │
  │  Voltage:  7.4V nominal     │
  └──────────────┬──────────────┘
                 │
          2S BMS Protection
          (Overcharge / Over-discharge)
                 │
          System Power Rail
```

| Spec | Value |
|------|-------|
| Solar Panel | 12W |
| Charger | TP5100 (CC/CV) |
| Cells | 6 × 18650 (3200 mAh each) |
| Configuration | 2S3P |
| Total Capacity | 9600 mAh |
| Energy | 71 Wh |
| Nominal Voltage | 7.4V |
| Protection | 2S BMS |

---

## 🛠️ Hardware Components

| Component | Function | Interface |
|-----------|----------|-----------|
| **ESP32** | Main MCU | — |
| **SIM900A** | GSM/GPRS Module | UART |
| **AHT10** | Temperature & Humidity | I²C |
| **BMP280** | Atmospheric Pressure | I²C/SPI |
| **PMS5003** | PM2.5 & PM10 | UART |
| **MH-Z19C** | CO₂ (NDIR) | UART/PWM |
| **MICS5524** | Carbon Monoxide (CO) | ADC |
| **DS3231** | Real-Time Clock (RTC) | I²C |
| **W25Q128** | 16MB SPI Flash | SPI |
| **TP5100** | Li-ion Charger | — |
| **2S BMS** | Battery Protection | — |
| **12W Solar Panel** | Primary Power Source | — |

---


---

## 📊 Applications

<div align="center">

| 🌱 Smart Agriculture | 🏙️ Smart City | 🏞️ Remote Stations | 🔬 Research |
|:-------------------:|:-------------:|:-------------------:|:-----------:|
| Soil & air quality for crop management | Urban air quality index monitoring | Off-grid environmental sensing | Academic & field research |

</div>

---

## 🌐 Live Monitoring

> 🔗 Access the **real-time monitoring dashboard** here:
> ### **[https://uomair.ct.ws/?i=1](https://uomair.ct.ws/?i=1)**
>
> View live sensor readings including temperature, humidity, pressure, PM2.5, PM10, CO₂, and CO levels updated every 5 minutes.

---

## 👨‍💻 Author

<div align="center">

| | |
|:---:|:---|
| 👤 | **Buddhika Chathura** |
| 📧 | [bchathura123@gmail.com](mailto:bchathura123@gmail.com) |

</div>

---

<div align="center">

**⭐ If this project helped you, please give it a star!**

*Smart Solar-Powered Environmental Monitoring System — Making clean air data accessible everywhere.*

🌐 **[uomair.ct.ws](https://uomair.ct.ws/?i=1)** · 📄 **[IEEE Publication](https://ieeexplore.ieee.org/document/11497796/)**

</div>
