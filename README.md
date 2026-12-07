# ⚡ ChargeInfo

[![Platform](https://img.shields.io/badge/Platform-HyperOS%203%20(Android%2015%2F16)-blue?style=flat-square&logo=xiaomi)](https://github.com/molotothejo/ChargeInfo)
[![Framework](https://img.shields.io/badge/LSPosed-LibXposed%20API%20102-00E676?style=flat-square)](https://github.com/LSPosed/LSPosed)
[![Device Tested](https://img.shields.io/badge/Tested%20On-Redmi%20Note%2014%20(tanzanite)-orange?style=flat-square)](https://github.com/molotothejo/ChargeInfo)
[![Build](https://img.shields.io/github/actions/workflow/status/molotothejo/ChargeInfo/build-apk.yml?style=flat-square&label=APK%20Build)](https://github.com/molotothejo/ChargeInfo/actions)

**ChargeInfo** is a lightweight **LSPosed / Xposed** module built on **LibXposed API 102** that displays real-time charging telemetry directly on the **Xiaomi HyperOS 3** lockscreen — engineered with native text injection (HyperCeiler-style) so it blends seamlessly with system typography.

---

## ✨ Key Features

- ⚡ **Real-Time Charging Power (Watt)** — Calculates live input wattage directly from battery current and voltage.
- 🔌 **Charging Current (mA)** — Displays real-time charging current readings (`BATTERY_PROPERTY_CURRENT_NOW`).
- 🔋 **Battery Voltage (Volt)** — Monitors live battery voltage during charging.
- 🌡️ **Battery Temperature (°C)** — Tracks battery temperature in real time.
- ⏳ **Estimated Time to Full (ETA)** — Displayed on the bottom line with automatic localization (**English** & **Indonesian**), and automatically hidden when the battery reaches **100%**.
- 🎯 **100% Native Typography & Dynamic Scaling** — Injects telemetry directly into `SystemUI`'s native `KeyguardIndicationTextView`, inheriting exact system font family, weight, and size scaling without overlapping the fingerprint sensor ring or lockscreen shortcuts.

---

## 📱 Lockscreen Display Format

While charging, real-time telemetry is seamlessly appended beneath the native charging status text:

```text
Isi daya super cepat 67%
2833mA · 4.19V · 11.9W · 34.5°C
53 menit hingga penuh
