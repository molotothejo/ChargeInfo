# ⚡ ChargeInfo

[![Platform](https://img.shields.io/badge/Platform-HyperOS%203%20(Android%2015%2F16)-blue?style=flat-square&logo=xiaomi)](https://github.com/molotothejo/ChargeInfo)
[![Framework](https://img.shields.io/badge/LSPosed-LibXposed%20API%20102-00E676?style=flat-square)](https://github.com/LSPosed/LSPosed)
[![Device Tested](https://img.shields.io/badge/Tested%20On-Redmi%20Note%2014%20(tanzanite)-orange?style=flat-square)](https://github.com/molotothejo/ChargeInfo)
[![Build](https://img.shields.io/github/actions/workflow/status/molotothejo/ChargeInfo/build-apk.yml?style=flat-square&label=APK%20Build)](https://github.com/molotothejo/ChargeInfo/actions)

**ChargeInfo** adalah modul **LSPosed / Xposed** ringan berbasis **LibXposed API 102** untuk menampilkan telemetri pengisian daya (*charging info*) secara *real-time* langsung di *lockscreen* **Xiaomi HyperOS 3** — dibuat khusus sebagai alternatif ketika modul *all-in-one* seperti HyperCeiler belum kompatibel.

---

## ✨ Fitur Utama

- ⚡ **Daya Pengisian Real-Time (Watt)** — Menghitung daya masuk secara langsung dari arus dan tegangan baterai.
- 🔌 **Arus Listrik (Ampere)** — Menampilkan pembacaan arus pengisian aktual (`BATTERY_PROPERTY_CURRENT_NOW`).
- 🔋 **Tegangan Baterai (Volt)** — Memantau voltase baterai secara *real-time*.
- 🌡️ **Suhu Baterai (°C)** — Memantau temperatur baterai selama proses *charging*.
- ⏳ **Estimasi Waktu Penuh (ETA)** — Mendukung lokalisasi otomatis (**Bahasa Indonesia** & **English**) dan otomatis disembunyikan saat baterai mencapai **100%**.
- 🎯 **Integrasi Native Lockscreen** — Menyatu rapi dengan area indikator *charging* bawaan `SystemUI` (`KeyguardIndicationController`) dan otomatis hilang saat kabel dicabut.

---

## 📱 Format Tampilan di Lockscreen

Saat perangkat sedang diisi daya, informasi berikut muncul tepat di area indikator *lockscreen*:

```text
⚡ 33.2 W  |  🔌 3.75 A  |  🔋 8.85 V  |  🌡️ 36.4 °C
⏳ 24 menit hingga penuh
```

---

## 🛠️ Kompatibilitas & Kebutuhan

| Komponen | Keterangan |
| :--- | :--- |
| **OS Target** | Xiaomi HyperOS 3 |
| **Perangkat Utama** | Redmi Note 14 (`tanzanite`) — *kompatibel juga dengan perangkat HyperOS 3 serupa* |
| **Framework Root** | Magisk / KernelSU / APatch |
| **Xposed Framework** | **LSPosed** dengan dukungan **LibXposed API 102** |
| **Scope Modul** | `com.android.systemui` (otomatis terpilih via `staticScope`) |

---

## 📥 Cara Instalasi

1. Unduh file `.apk` terbaru dari halaman [**Releases**](https://github.com/molotothejo/ChargeInfo/releases) (atau dari tab **Actions** pada build terbaru).
2. Install **ChargeInfo.apk** seperti aplikasi biasa.
3. Buka **LSPosed Manager** → masuk ke menu **Modules** → aktifkan **ChargeInfo**.
4. Pastikan **System UI** (`com.android.systemui`) sudah tercentang di daftar *Scope*.
5. **Reboot** perangkat atau lakukan **Soft Reboot / Restart SystemUI** agar modul langsung aktif.

---

## 🏗️ Build Otomatis (GitHub Actions)

Repositori ini sudah dilengkapi *workflow* CI (`.github/workflows/build-apk.yml`) yang otomatis mengompilasi `.apk` setiap kali ada *push* ke branch `main` atau dijalankan manual lewat menu **Actions → Build ChargeInfo APK → Run workflow**.
