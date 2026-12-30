<div align="center">

# PlateLink

**From campus kitchens to local tables — fast, verifiable surplus food redistribution for India.**

<p>
  <a href="https://github.com/Denvex-CV/PlateLink/releases/tag/v5.0.2">
    <img src="https://img.shields.io/badge/Production%20Release-v5.0.2-B83226?style=for-the-badge&labelColor=31576A" alt="PlateLink v5.0.2 Major Production Release" />
  </a>
  <img src="https://img.shields.io/badge/Windows-x64%20%7C%20ARM64-31576A?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows x64 and ARM64" />
  <img src="https://img.shields.io/badge/Android-14%2B%20(API%2034%2B)-31576A?style=for-the-badge&logo=android&logoColor=white" alt="Android 14+" />
  <img src="https://img.shields.io/badge/Region-India%20Only-B83226?style=for-the-badge" alt="India Only" />
  <img src="https://img.shields.io/badge/Updates-SHA--256%20Verified-31576A?style=for-the-badge" alt="SHA-256 Verified Updates" />
</p>

<p>
  <a href="https://phonkblaster.me/downloads"><strong>Direct Downloads Page</strong></a>
  &nbsp;·&nbsp;
  <a href="https://phonkblaster.me"><strong>Verified NGO Directory</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Denvex-CV/PlateLink/releases/tag/v5.0.2"><strong>Release v5.0.2</strong></a>
  &nbsp;·&nbsp;
  <a href="#verify-downloads">Verify Checksums</a>
  &nbsp;·&nbsp;
  <a href="https://phonkblaster.me/privacy">Privacy Policy</a>
</p>

</div>

---

> **Official Releases Repository** — This public repository hosts compiled **PlateLink** installers, portable archives, Android APKs, SHA-256 checksums, and update manifests only. No source code or private configuration is published here.

---

## Downloads (v5.0.2 Major Production Release)

| Platform | File | Best For | Direct Link |
| :--- | :--- | :--- | :--- |
| **Website (/downloads)** | Direct Download & NGO Lookup | Browse verified NGOs in your city & download directly | [Open phonkblaster.me/downloads](https://phonkblaster.me/downloads) |
| **Windows Intel / AMD (x64)** | `PlateLink-5.0.2-Setup.exe` | Standard per-user install (no admin rights needed) | [Download Installer (109.7 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v5.0.2/PlateLink-5.0.2-Setup.exe) |
| **Windows Intel / AMD (x64)** | `PlateLink-5.0.2-Windows-x64.zip` | Portable extract-and-run folder / updater payload | [Download ZIP (151.4 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v5.0.2/PlateLink-5.0.2-Windows-x64.zip) |
| **Windows ARM64** | `PlateLink-5.0.2-Setup-arm64.exe` | Snapdragon / ARM64 Windows 11 PCs | [Download ARM64 Installer (102.0 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v5.0.2/PlateLink-5.0.2-Setup-arm64.exe) |
| **Windows ARM64** | `PlateLink-5.0.2-Windows-arm64.zip` | Portable ARM64 extract-and-run folder | [Download ARM64 ZIP (149.2 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v5.0.2/PlateLink-5.0.2-Windows-arm64.zip) |
| **Android 14+ (API 34+)** | `PlateLink-5.0.2.apk` | Release-signed APK for Android 14, 15 & 16+ | [Download v5.0.2 APK (358 KB)](https://github.com/Denvex-CV/PlateLink/releases/download/v5.0.2/PlateLink-5.0.2.apk) |

---

## What's New in v5.0.2

- **Google Maps & 3D Aerial Studio:** Live Street, Satellite, and Terrain views with GPS/network fallback, address autocomplete, and 3D Aerial flyovers.
- **NAAC / CSR Audit Dossier:** Period filters in Ledger with CSV export, SHA-256 checksum, and printable traceability table.
- **Procurement & Dish Waste Intelligence:** Private donor-only ₹/kg cost rate in Ledger tracking rescued vs. unrecovered food value, recurring dishes, and peak weekdays.
- **Auto-Split Batches & Escalation Alerts:** Atomic split publishing across 2–3 verified NGOs within 5 km, plus configurable overdue pickup alerts in Settings.
- **Zero-Waste Public Partner Seal:** Opt-in privacy-safe public impact page (90-day rescued kg, meals, signed handoffs, CO2e estimate) with zero personal contact or financial data exposed.
- **Cleaner Mobile & Desktop UI:** Bottom-pinned footer, fixed filter pill wrapping, sleek Kitchens panel, inline email verification feedback, and dedicated verification rate limiting.
- **Separate Desktop & Mobile Update Notes:** Centered dialog on Desktop and bottom-sheet checklist on Mobile, shown once per update and accessible in **Settings → Updates → What’s new**.

---

## Verify Downloads (SHA-256)

| File | SHA-256 |
| :--- | :--- |
| `PlateLink-5.0.2-Setup.exe` | `a5767aa8fe660c8c80bf114b120e8e1f899835b861fd65a08af1aa9518d2514a` |
| `PlateLink-5.0.2-Windows-x64.zip` | `042b604487d526bf824a62c1ef75745b1fefab7c9a52f45748cdda3f2dbd5d6b` |
| `PlateLink-5.0.2-Setup-arm64.exe` | `5dbebaf2df19e3434d2343cd2ce0ac722be8b1922166ee350767a7f9635e02b5` |
| `PlateLink-5.0.2-Windows-arm64.zip` | `8683e9b14641ee286ebb43dd8379ff16e567c66e8720f59e25044bedd607e17b` |
| `PlateLink-5.0.2.apk` | `170fa6b53a81731599efe21995cbdf2614de8e8964b031cc20cb51663822477f` |

<details>
<summary><strong>Verify on Windows (PowerShell)</strong></summary>

``powershell
Get-FileHash -Algorithm SHA256 .\PlateLink-5.0.2-Setup.exe
Get-FileHash -Algorithm SHA256 .\PlateLink-5.0.2-Windows-x64.zip
``

</details>

---

## Automatic Updates

- **Windows (x64 & ARM64):** Installed apps check `latest.json` (or `latest-win32-arm64.json` on ARM64) over HTTPS, verify the SHA-256 digest, install cleanly on restart, and open **What’s New**.
- **Android 14+:** Installed apps (v4.0+ / v5.0.0) check `latest-android.json` over HTTPS, verify the SHA-256 digest, display **What’s New**, and install in place cleanly.

---

## Notices

- **Food-safety responsibility:** Donor kitchens and NGOs remain physically responsible for inspecting food quality, safe holding temperatures, container labels, allergens, and compliance with applicable FSSAI surplus-food regulations.
- **Unsigned Windows installers:** Windows Defender SmartScreen may display an *Unknown publisher* prompt on first run until code signing is configured.
- **Privacy & terms:** Read the [Privacy Policy](https://phonkblaster.me/privacy) anytime. Signed-in accounts can export or delete their data inside **Account → Delete account**.

<div align="center">
  <small>PlateLink &nbsp;·&nbsp; Compiled binaries &amp; SHA-256 verified update manifests only &nbsp;·&nbsp; <a href="https://github.com/Denvex-CV/PlateLink/releases">All Releases</a></small>
</div>