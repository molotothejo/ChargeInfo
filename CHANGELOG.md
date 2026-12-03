
---

### 2. `CHANGELOG.md` (Full English)

```markdown
# Changelog

## v1.0.1 — Adaptive Icon & Telemetry Polish
- ✨ Added a custom adaptive vector launcher icon (`ic_launcher` & `ic_launcher_round`) with Android 13+ Monochrome / Themed Icon support.
- ⚡ Real-time lockscreen charging telemetry for HyperOS 3: **Power (W)**, **Current (A)**, **Voltage (V)**, and **Temperature (°C)**.
- ⏳ Automatic **ETA** localization (English & Indonesian), automatically hidden when battery reaches **100%**.
- 🎯 Fine-tuned overlay spacing (`18dp`) to align seamlessly with the stock `SystemUI` charging indicator (`KeyguardIndicationController`).
- 🚀 Automated APK compilation and publishing to **GitHub Releases** whenever a `.zip` archive is pushed to `main`.