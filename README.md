# ⚡ ChargeInfo

[![Platform](https://img.shields.io/badge/Platform-HyperOS%203%20(Android%2015%2F16)-blue?style=flat-square&logo=xiaomi)](https://github.com/molotothejo/ChargeInfo)
[![Framework](https://img.shields.io/badge/LSPosed-LibXposed%20API%20102-00E676?style=flat-square)](https://github.com/LSPosed/LSPosed)
[![Device Tested](https://img.shields.io/badge/Tested%20On-Redmi%20Note%2014%20(tanzanite)-orange?style=flat-square)](https://github.com/molotothejo/ChargeInfo)
[![Build](https://img.shields.io/github/actions/workflow/status/molotothejo/ChargeInfo/build-apk.yml?style=flat-square&label=APK%20Build)](https://github.com/molotothejo/ChargeInfo/actions)

**ChargeInfo** adalah modul **LSPosed / Xposed** ringan berbasis **LibXposed API 102** untuk menampilkan telemetri pengisian daya (*charging info*) secara *real-time* langsung di *lockscreen* **Xiaomi HyperOS 3** — dirancang dengan gaya injeksi teks native ala HyperCeiler agar menyatu sempurna dengan tipografi bawaan sistem.

---

## ✨ Fitur Utama

- ⚡ **Daya Pengisian Real-Time (Watt)** — Menghitung daya masuk secara langsung dari arus dan tegangan baterai.
- 🔌 **Arus Listrik (mA)** — Menampilkan pembacaan arus pengisian aktual (`BATTERY_PROPERTY_CURRENT_NOW`).
- 🔋 **Tegangan Baterai (Volt)** — Memantau voltase baterai secara *real-time*.
- 🌡️ **Suhu Baterai (°C)** — Memantau temperatur baterai selama proses *charging*.
- ⏳ **Estimasi Waktu Penuh (ETA)** — Ditampilkan di baris paling bawah dengan lokalisasi otomatis (**Bahasa Indonesia** & **English**), serta otomatis hilang saat baterai penuh.
- 🎯 **100% Native Typography & Dynamic Scaling** — Menyuntikkan teks langsung ke `KeyguardIndicationTextView` bawaan `SystemUI` sehingga jenis font, ketebalan, dan ukuran teks mengikuti pengaturan sistem secara dinamis tanpa menabrak ikon sidik jari, senter, maupun kamera.

---

## 📱 Format Tampilan di Lockscreen

Saat perangkat sedang diisi daya, informasi berikut menyatu langsung di bawah status pengisian daya bawaan:

```text
Isi daya super cepat 67%
2833mA · 4.19V · 11.9W · 34.5°C
53 menit hingga penuh
