# ⚡ ChargeInfo

[![Platform](https://img.shields.io/badge/Platform-HyperOS%203%20(Android%2015%2F16)-blue?style=flat-square&logo=xiaomi)](https://github.com/molotothejo/ChargeInfo)
[![Framework](https://img.shields.io/badge/LSPosed-LibXposed%20API%20102-00E676?style=flat-square)](https://github.com/LSPosed/LSPosed)
[![Device Tested](https://img.shields.io/badge/Tested%20On-Redmi%20Note%2014%20(tanzanite)-orange?style=flat-square)](https://github.com/molotothejo/ChargeInfo)
[![Build](https://img.shields.io/github/actions/workflow/status/molotothejo/ChargeInfo/build-apk.yml?style=flat-square&label=APK%20Build)](https://github.com/molotothejo/ChargeInfo/actions)

**ChargeInfo** is a lightweight **LSPosed / Xposed** module built with **LibXposed API 102** that displays real-time charging telemetry directly on the **Xiaomi HyperOS 3** lockscreen — created as a clean, focused replacement when all-in-one suites like HyperCeiler are not yet compatible.

---

## ✨ Features

- ⚡ **Real-Time Charging Power (Watt)** — Dynamically calculates input wattage from live battery current and voltage.
- 🔌 **Charging Current (Ampere)** — Displays actual charging current (`BATTERY_PROPERTY_CURRENT_NOW`).
- 🔋 **Battery Voltage (Volt)** — Monitors live battery voltage during charging.
- 🌡️ **Battery Temperature (°C)** — Tracks battery temperature in real time.
- ⏳ **Estimated Time Until Full (ETA)** — Supports automatic localization (**English** & **Indonesian**) and automatically hides once the battery reaches **100%**.
- 🎯 **Native Lockscreen Integration** — Blends seamlessly into the stock `SystemUI` charging indicator area (`KeyguardIndicationController`) and hides automatically upon unplugging.

---

## 📱 Lockscreen Preview Format

While charging, real-time telemetry appears neatly beneath the stock charging status on your lockscreen:

```text
⚡ 33.2 W  |  🔌 3.75 A  |  🔋 8.85 V  |  🌡️ 36.4 °C
⏳ 24 min until full
