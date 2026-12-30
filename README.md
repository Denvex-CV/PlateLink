<div align="center">

# PlateLink

**From campus kitchens to local tables — fast, verifiable surplus food redistribution for India.**

<p>
  <a href="https://github.com/Denvex-CV/PlateLink/releases/tag/v5.0.0">
    <img src="https://img.shields.io/badge/Latest%20Release-v5.0.0-B83226?style=for-the-badge&labelColor=31576A" alt="PlateLink v5.0.0 Latest Release" />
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
  <a href="https://github.com/Denvex-CV/PlateLink/releases/tag/v5.0.0"><strong>Release v5.0.0</strong></a>
  &nbsp;·&nbsp;
  <a href="#how-it-works">How It Works</a>
  &nbsp;·&nbsp;
  <a href="#quick-start">Quick Start</a>
  &nbsp;·&nbsp;
  <a href="#verify-downloads">Verify Checksums</a>
  &nbsp;·&nbsp;
  <a href="https://phonkblaster.me/privacy">Privacy Policy</a>
</p>

</div>

---

> **Official Releases Repository** — This public repository hosts compiled **PlateLink** installers, portable archives, Android APKs, SHA-256 checksums, and update manifests only. No source code is published here.

---

## Downloads (5.0.0 Latest · Windows & Android 14+)

| Platform | File | Best For | Direct Link |
| :--- | :--- | :--- | :--- |
| **Website (/downloads)** | Direct Download & NGO Lookup | Check verified NGOs in your city & download directly | [Open phonkblaster.me/downloads](https://phonkblaster.me/downloads) |
| **Windows Intel / AMD (x64)** | PlateLink-5.0.0-Setup.exe | Standard per-user install (no admin rights needed) | [Download Installer (109.7 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v5.0.0/PlateLink-5.0.0-Setup.exe) |
| **Windows Intel / AMD (x64)** | PlateLink-5.0.0-Windows-x64.zip | Portable extract-and-run folder / updater payload | [Download ZIP (151.4 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v5.0.0/PlateLink-5.0.0-Windows-x64.zip) |
| **Windows ARM64** | PlateLink-5.0.0-Setup-arm64.exe | Snapdragon / ARM64 Windows 11 PCs | [Download ARM64 Installer (101.9 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v5.0.0/PlateLink-5.0.0-Setup-arm64.exe) |
| **Windows ARM64** | PlateLink-5.0.0-Windows-arm64.zip | Portable ARM64 extract-and-run folder | [Download ARM64 ZIP (149.2 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v5.0.0/PlateLink-5.0.0-Windows-arm64.zip) |
| **Android 14+ (API 34+)** | PlateLink-5.0.0.apk | Release-signed APK for Android 14, 15 & 16+ | [Download v5.0.0 APK (356 KB)](https://github.com/Denvex-CV/PlateLink/releases/download/v5.0.0/PlateLink-5.0.0.apk) |

> **On Android 13 or older?** The APK strictly targets **Android 14+ (minSdk 34, 	argetSdk 36)**, so older Android versions will show *"problem while parsing the package"*. Full workspace coordination, sign-in, and uploads run in the **Windows** and **Android 14+** apps; browsers on [phonkblaster.me](https://phonkblaster.me) show the verified city NGO directory, direct /downloads, and delegated /relay volunteer pickup portal.

---

## How It Works

`	ext
  1. Kitchen Lists Surplus    2. India NGO Verifies       3. 1-Click City Connect     4. Accept & Track Handoff
 ┌────────────────────────┐  ┌────────────────────────┐  ┌────────────────────────┐  ┌────────────────────────┐
 │ Donor registers with   │  │ NGO submits 14-digit   │  │ Same city · within     │  │ Accept / Decline offer,│
 │ city, address & pickup │─►│ FSSAI, expiry date &   ├─►│ 5 km — connect with    ├─►│ inspection, photo,     │
 │ point, posts batch     │  │ certificate (PDF/img)  │  │ 1 click (or invite)    │  │ relay/sign & ledger    │
 └────────────────────────┘  └────────────────────────┘  └────────────────────────┘  └────────────────────────┘
`

---

## What's New in 5.0.0

- **OWASP ASVS Level 2 Security Hardening:**
  - Enforces Argon2id password hashing (m=47104 KiB, automatic legacy scrypt rehash on login), strict nonce-based CSP, SSRF-hardened outbound fetchers, EXIF stripping on NGO documents and photos, replay-safe Razorpay webhooks, and Host-header CSRF enforcement.
- **Persistent Sessions Across App Restarts:**
  - Windows desktop (Electron) and Android 14+ WebView flush session cookies cleanly when closing or backgrounding so signed-in accounts stay logged in across restarts.
- **Verified Volunteer / Student Relay (/relay) & Weekly Forecasting (FR-13):**
  - Claimed NGOs can issue time-limited, single-batch, revocable volunteer pickup passes (#t=... capability tokens) without sharing NGO credentials, while Ledger analytics adds an advisory 3-week rolling surplus forecast with held-out validation.
- **FSSAI Schedule II Traceability & Retention:**
  - Captures donor street address, optional donor FSSAI ID, NGO street address, NGO FSSAI ID, container label metadata, and distribution area across forms/exports, plus 90-day automatic pruning of expired NGO certificates.
- **Slim Hosted Desktop Client & Auto-Update Feeds:**
  - Hosted Windows packages ship a streamlined Electron client connected to https://phonkblaster.me, reducing installer download size (~110 MB) while keeping full SHA-256 verified auto-updates and What's New release notes.

---

## Quick Start

### Windows (Installer — Recommended)
1. Download PlateLink-5.0.0-Setup.exe (Intel/AMD) or PlateLink-5.0.0-Setup-arm64.exe (ARM64).
2. Run the wizard — installs per-user under %LOCALAPPDATA%\Programs\PlateLink (no admin rights required).
3. Launch **PlateLink** from the Start menu or Desktop shortcut.

### Windows (Portable)
1. Download and extract the entire PlateLink-5.0.0-Windows-x64.zip (or ARM64 ZIP) folder together.
2. Double-click PlateLink\PlateLink.exe (keep all DLLs, locales/, and esources/ beside it).

### Android 14+ (Direct APK)
1. Download PlateLink-5.0.0.apk (release-signed 5.0.0) on an **Android 14, 15, or 16** phone and install it.
2. Updates from 4.0.0+ / 4.2.1 install in place cleanly (CN=PlateLink signing key); older debug-signed 0.3.5 APKs must be uninstalled once first. Connects pre-configured to https://phonkblaster.me.

---

## Verify Downloads

| File | SHA-256 |
| :--- | :--- |
| PlateLink-5.0.0-Setup.exe | $x64ExeSha |
| PlateLink-5.0.0-Windows-x64.zip | $x64ZipSha |
| PlateLink-5.0.0-Setup-arm64.exe | $armExeSha |
| PlateLink-5.0.0-Windows-arm64.zip | $armZipSha |
| PlateLink-5.0.0.apk | $apkSha |

<details>
<summary><strong>Verify on Windows (PowerShell)</strong></summary>

`powershell
Get-FileHash -Algorithm SHA256 .\PlateLink-5.0.0-Setup.exe
Get-FileHash -Algorithm SHA256 .\PlateLink-5.0.0-Windows-x64.zip
`

</details>

---

## Automatic Updates for Installed Apps

- **Windows (4.0.1 / 4.0.2 / 4.2.1 → 5.0.0):** Open **Settings → Check for updates** inside your installed app (or wait for the background check) to download, verify SHA-256 against latest.json (latest-win32-arm64.json on ARM64), read **What's New**, and relaunch automatically.
- **Android (4.0.0 / 4.0.1 / 4.2.1 → 5.0.0):** Checks latest-android.json over HTTPS, verifies SHA-256, displays **What's New**, and launches the in-place Android installer.

---

## Security & Support

- **Food-safety responsibility:** Donor kitchens and NGOs remain physically responsible for inspecting food quality, safe holding temperatures, container labels, allergens, and compliance with the FSSAI Recovery and Distribution of Surplus Food Regulations, 2019.
- **Unsigned Windows installers:** Windows Defender SmartScreen may show an *Unknown publisher* warning on first launch until an Authenticode signing certificate is configured.
- **Support & privacy:** Read the full [Privacy Policy](https://phonkblaster.me/privacy) or reach operator support at [platelink@phonkblaster.me](mailto:platelink@phonkblaster.me). Signed-in accounts can export or delete their data anytime inside **Account → Delete account**.

<div align="center">
  <small>PlateLink &nbsp;·&nbsp; Compiled binaries &amp; SHA-256 verified update manifests only &nbsp;·&nbsp; <a href="https://github.com/Denvex-CV/PlateLink/releases">All Releases</a></small>
</div>