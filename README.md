<div align="center">

# PlateLink

**From campus kitchens to local tables — fast, verifiable surplus food redistribution for India.**

<p>
  <a href="https://github.com/Denvex-CV/PlateLink/releases/tag/v4.2.1">
    <img src="https://img.shields.io/badge/Latest%20Release-v4.2.1-B83226?style=for-the-badge&labelColor=31576A" alt="PlateLink v4.2.1 Latest Release" />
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
  <a href="https://github.com/Denvex-CV/PlateLink/releases/tag/v4.2.1"><strong>Release v4.2.1</strong></a>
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

## Downloads (`v4.2.1` Latest · Windows & Android 14+)

| Platform | File | Best For | Direct Link |
| :--- | :--- | :--- | :--- |
| **Website (`/downloads`)** | Direct Download & NGO Lookup | Check verified NGOs in your city & download directly | [Open phonkblaster.me/downloads](https://phonkblaster.me/downloads) |
| **Windows Intel / AMD (x64)** | `PlateLink-4.2.1-Setup.exe` | Standard per-user install (no admin rights needed) | [Download Installer (143.0 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v4.2.1/PlateLink-4.2.1-Setup.exe) |
| **Windows Intel / AMD (x64)** | `PlateLink-4.2.1-Windows-x64.zip` | Portable extract-and-run folder / updater payload | [Download ZIP (195.3 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v4.2.1/PlateLink-4.2.1-Windows-x64.zip) |
| **Windows ARM64** | `PlateLink-4.2.1-Setup-arm64.exe` | Snapdragon / ARM64 Windows 11 PCs | [Download ARM64 Installer (134.4 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v4.2.1/PlateLink-4.2.1-Setup-arm64.exe) |
| **Windows ARM64** | `PlateLink-4.2.1-Windows-arm64.zip` | Portable ARM64 extract-and-run folder | [Download ARM64 ZIP (192.4 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v4.2.1/PlateLink-4.2.1-Windows-arm64.zip) |
| **Android 14+ (API 34+)** | `PlateLink-4.2.1.apk` | Release-signed APK for Android 14, 15 & 16+ | [Download v4.2.1 APK (356 KB)](https://github.com/Denvex-CV/PlateLink/releases/download/v4.2.1/PlateLink-4.2.1.apk) |

> **On Android 13 or older?** The APK strictly targets **Android 14+ (`minSdk 34`, `targetSdk 36`)**, so older Android versions will show *"problem while parsing the package"*. Full workspace coordination, sign-in, and uploads run in the **Windows** and **Android 14+** apps; browsers on [phonkblaster.me](https://phonkblaster.me) show the verified city NGO directory, direct `/downloads`, and delegated `/relay` volunteer pickup portal.

---

## How It Works

```text
  1. Kitchen Lists Surplus    2. India NGO Verifies       3. 1-Click City Connect     4. Accept & Track Handoff
 ┌────────────────────────┐  ┌────────────────────────┐  ┌────────────────────────┐  ┌────────────────────────┐
 │ Donor registers with   │  │ NGO submits 14-digit   │  │ Same city · within     │  │ Accept / Decline offer,│
 │ city, address & pickup │─►│ FSSAI, expiry date &   ├─►│ 5 km — connect with    ├─►│ inspection, photo,     │
 │ point, posts batch     │  │ certificate (PDF/img)  │  │ 1 click (or invite)    │  │ relay/sign & ledger    │
 └────────────────────────┘  └────────────────────────┘  └────────────────────────┘  └────────────────────────┘
```

---

## What's New in `v4.2.1`

- **Startup & Strict CSP Reliability Fix:**
  - Fixed CSP nonce injection (`injectHtmlNonces`) and `/sw.js` worker CSP rules so the live website, desktop app, and Android app mount cleanly without script parsing or fetch failures.
- **OWASP ASVS Level 2 Security Hardening:**
  - Argon2id password hashing (`m=47104 KiB`, automatic legacy `scrypt` rehash on login), 30-minute session idle expiry & rotation, SSRF-hardened outbound fetchers, image EXIF stripping on NGO documents and photos, replay-safe Razorpay webhooks, and Host-header CSRF enforcement.
- **FSSAI Schedule II Traceability & DPDP Retention:**
  - Captures donor street address, optional donor 14-digit FSSAI ID, NGO street address, NGO FSSAI ID, and batch distribution area on printed container labels and Schedule II CSV exports, plus 90-day automatic pruning of expired NGO certificates.
- **Verified Volunteer / Student Relay (`/relay`) & Weekly Surplus Forecasting:**
  - Claimed NGOs can issue time-limited, single-batch, revocable pickup passes (`#t=...` capability tokens) without sharing NGO credentials or creating extra donations; revoking preserves previously recorded custody steps.
  - Ledger analytics adds an advisory 3-week rolling weekly surplus forecast with walk-forward held-out baseline MAE validation.
- **Production UI, Layout & Support Contact:**
  - Full-width NGO network panel, bottom-anchored desktop & mobile footers, production Terms of Use & Privacy Policy, Electron `mailto:` support handling, and footer support contact placeholder (`support@platelink.example`).

---

## Quick Start

### Windows (Installer — Recommended)
1. Download `PlateLink-4.2.1-Setup.exe` (Intel/AMD) or `PlateLink-4.2.1-Setup-arm64.exe` (ARM64).
2. Run the wizard — installs per-user under `%LOCALAPPDATA%\Programs\PlateLink` (no admin rights required).
3. Launch **PlateLink** from the Start menu or Desktop shortcut.

### Windows (Portable)
1. Download and extract the entire `PlateLink-4.2.1-Windows-x64.zip` (or ARM64 ZIP) folder together.
2. Double-click `PlateLink\PlateLink.exe` (keep all DLLs, `locales/`, and `resources/` beside it).

### Android 14+ (Direct APK)
1. Download `PlateLink-4.2.1.apk` (release-signed `v4.2.1`) on an **Android 14, 15, or 16** phone and install it.
2. Updates from `v4.0.0+` install in place cleanly; older debug-signed `v0.3.5` APKs must be uninstalled once first. Connects pre-configured to `https://phonkblaster.me`.

---

## Verify Downloads

| File | SHA-256 |
| :--- | :--- |
| `PlateLink-4.2.1-Setup.exe` | `489054be5afbf30bfd8251f4043f7d06683b1889bf337d4b1d718086c74d410a` |
| `PlateLink-4.2.1-Windows-x64.zip` | `e89ad103ade49b0276888429af7d761fa8174b7cc1fb89f37f835b90fda3c780` |
| `PlateLink-4.2.1-Setup-arm64.exe` | `5a4e09d3b0a0b0f8cb0fcf874d6e77e7be11148a7b902a5045de6debb9a83277` |
| `PlateLink-4.2.1-Windows-arm64.zip` | `5267f88240ea9886d23565017f3eb6321985393c35f9ef482c4663f9c12fcb1f` |
| `PlateLink-4.2.1.apk` | `049500cf98951bc62097ba11ab9ba1084fe23c68869f6481d0094e02d70a61e7` |

<details>
<summary><strong>Verify on Windows (PowerShell)</strong></summary>

```powershell
Get-FileHash -Algorithm SHA256 .\PlateLink-4.2.1-Setup.exe
Get-FileHash -Algorithm SHA256 .\PlateLink-4.2.1-Windows-x64.zip
```

</details>

---

## Automatic Updates

- **Windows (`v4.0.1+` → `v4.2.1`):** Open **Settings → Check for updates** inside your installed app (or wait for the background check) to download, verify SHA-256 against `latest.json` (`latest-win32-arm64.json` on ARM64), read **What's New**, and relaunch automatically.
- **Android (`v4.0.0+` → `v4.2.1`):** Checks `latest-android.json` over HTTPS, verifies SHA-256, and displays What's New release notes before launching the installer.

---

## Security & Support

- **Food-safety responsibility:** Donor kitchens and NGOs remain physically responsible for inspecting food quality, safe holding temperatures, container labels, allergens, and compliance with the FSSAI Recovery and Distribution of Surplus Food Regulations, 2019.
- **Unsigned Windows installers:** Windows Defender SmartScreen may show an *Unknown publisher* warning on first launch until an Authenticode signing certificate is configured.
- **Support & privacy:** Read the full [Privacy Policy](https://phonkblaster.me/privacy) or reach placeholder support contact [`support@platelink.example`](mailto:support@platelink.example). Signed-in accounts can export or delete their data anytime inside **Account → Delete account**.

<div align="center">
  <small>PlateLink &nbsp;·&nbsp; Compiled binaries &amp; SHA-256 verified update manifests only &nbsp;·&nbsp; <a href="https://github.com/Denvex-CV/PlateLink/releases">All Releases</a></small>
</div>
