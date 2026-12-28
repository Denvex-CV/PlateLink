<div align="center">

# PlateLink

**From campus kitchens to local tables — fast, verifiable surplus food redistribution for India.**

<p>
  <a href="https://github.com/Denvex-CV/PlateLink/releases/tag/v0.3.5">
    <img src="https://img.shields.io/badge/Pre--release-v0.3.5-B83226?style=for-the-badge&labelColor=31576A" alt="PlateLink v0.3.5 Pre-release" />
  </a>
  <img src="https://img.shields.io/badge/Windows-x64%20%7C%20ARM64-31576A?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows x64 and ARM64" />
  <img src="https://img.shields.io/badge/Android-14%2B%20(API%2034%2B)-31576A?style=for-the-badge&logo=android&logoColor=white" alt="Android 14+" />
  <img src="https://img.shields.io/badge/Region-India%20Only-B83226?style=for-the-badge" alt="India Only" />
  <img src="https://img.shields.io/badge/Updates-SHA--256%20Verified-31576A?style=for-the-badge" alt="SHA-256 Verified Updates" />
</p>

<p>
  <a href="https://platelink-source.onrender.com"><strong>Open Web App / PWA</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Denvex-CV/PlateLink/releases/tag/v0.3.5"><strong>Download v0.3.5</strong></a>
  &nbsp;·&nbsp;
  <a href="#how-it-works">How It Works</a>
  &nbsp;·&nbsp;
  <a href="#quick-start">Quick Start</a>
  &nbsp;·&nbsp;
  <a href="#verify-downloads">Verify Checksums</a>
  &nbsp;·&nbsp;
  <a href="https://platelink-source.onrender.com/privacy">Privacy Policy</a>
</p>

</div>

---

> **Official Releases Repository** — This public repository hosts compiled **PlateLink** installers, portable archives, Android APKs, SHA-256 checksums, and update manifests only. No source code is published here.

---

## Downloads (`v0.3.5` Pre-release)

| Platform | File | Best For | Direct Link |
| :--- | :--- | :--- | :--- |
| **Web / PWA (Any Device)** | Browser / Home Screen | Android 14 & older, iPhone Safari, Chromebooks — zero install fee | [Open PlateLink](https://platelink-source.onrender.com) |
| **Windows Intel / AMD (x64)** | `PlateLink-0.3.5-Setup.exe` | Standard per-user install (no admin rights needed) | [Download Installer (149.7 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v0.3.5/PlateLink-0.3.5-Setup.exe) |
| **Windows Intel / AMD (x64)** | `PlateLink-0.3.5-Windows-x64.zip` | Portable extract-and-run folder | [Download ZIP (204.5 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v0.3.5/PlateLink-0.3.5-Windows-x64.zip) |
| **Windows ARM64** | `PlateLink-0.3.5-Setup-arm64.exe` | Snapdragon / ARM64 Windows laptops | [Download ARM64 Installer (140.6 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v0.3.5/PlateLink-0.3.5-Setup-arm64.exe) |
| **Windows ARM64** | `PlateLink-0.3.5-Windows-arm64.zip` | Portable ARM64 extract-and-run folder | [Download ARM64 ZIP (201.4 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v0.3.5/PlateLink-0.3.5-Windows-arm64.zip) |
| **Android 14+ (API 34+)** | `PlateLink-0.3.5.apk` | Direct install on Android 14, 15 & 16 phones (pre-configured) | [Download APK (6.4 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v0.3.5/PlateLink-0.3.5.apk) |

> **On Android 13 or older?** The APK strictly targets **Android 14+ (`minSdk 34`)**, so older Android versions will show *"problem while parsing the package"*. Open [platelink-source.onrender.com](https://platelink-source.onrender.com) in Chrome and tap **Add to Home Screen** instead.

---

## How It Works

```text
  1. Kitchen Lists Surplus    2. India NGO Verifies       3. 1-Click City Connect     4. Accept & Track Handoff
 ┌────────────────────────┐  ┌────────────────────────┐  ┌────────────────────────┐  ┌────────────────────────┐
 │ Donor registers with   │  │ NGO submits 14-digit   │  │ Same city · within     │  │ Accept / Decline offer,│
 │ city & pickup point,   ├─►│ FSSAI, expiry date &   ├─►│ 5 km — connect with    ├─►│ inspection, photo,     │
 │ posts food batch       │  │ certificate (PDF/img)  │  │ 1 click (or invite)    │  │ sign-off & ledger      │
 └────────────────────────┘  └────────────────────────┘  └────────────────────────┘  └────────────────────────┘
```

---

## What's New in `v0.3.5`

- **India-only mandatory NGO verification:** Requires a 14-digit FSSAI license number, future expiry date, and PDF/JPG/PNG certificate upload (optional NGO Darpan ID) directly inside `Join as NGO` Step 3 and at the top of `Account`. Official-domain submissions passing all 7 checks activate with an honest **Auto-Checked** badge; webmail or flagged submissions queue for Admin review.
- **1-click same-city Donor ↔ Verified NGO connect:** Verified standalone NGOs can connect directly to donor kitchens in the same city within 5 km (no invite code required), and donors can add nearby verified NGOs with 1 click. Waiting `Unmatched` donations match automatically on connect.
- **GPS city auto-fill & cleaner Google Maps:** `Use GPS`, map clicks, and pin drags auto-fill the **City** field via Google Maps Geocoder. The `Map | Satellite | Aerial | Reset` bar sits cleanly above the map with zero overlap on Google branding or terms.
- **Launch & safety upgrades:** Zero-`401` session check (`0` console errors in Lighthouse), public [`/privacy`](https://platelink-source.onrender.com/privacy) page, self-service **Account → Delete account** (preserving invited NGOs if a donor deletes), React crash fallback screen, and optional scrubbed Sentry error reporting.

---

## Quick Start

### Windows (Installer — Recommended)
1. Download `PlateLink-0.3.5-Setup.exe` (Intel/AMD) or `PlateLink-0.3.5-Setup-arm64.exe` (ARM64).
2. Run the wizard — installs per-user under `%LOCALAPPDATA%\Programs\PlateLink` (no admin rights required).
3. Launch **PlateLink** from the Start menu or Desktop shortcut.

### Windows (Portable)
1. Download and extract the entire `PlateLink-0.3.5-Windows-x64.zip` (or ARM64 ZIP) folder together.
2. Double-click `PlateLink\PlateLink.exe` (keep all DLLs, `locales/`, and `resources/` beside it).

### Android 14+ (Direct APK)
1. Download `PlateLink-0.3.5.apk` on an **Android 14, 15, or 16** phone and install it.
2. It opens pre-configured to the live PlateLink server (`https://platelink-source.onrender.com`) — sign in with the same account used on web or Windows.

---

## Verify Downloads

| File | SHA-256 |
| :--- | :--- |
| `PlateLink-0.3.5-Setup.exe` | `6b8af438d4d6dcb7a9f5fa32cb9a1135f0b0eab893f7b0b6ac351af3a56b8d2c` |
| `PlateLink-0.3.5-Windows-x64.zip` | `cea6b3b677a8819ce3a8da29a5705449c90726cc021874fe6b86270ef9bf41c2` |
| `PlateLink-0.3.5-Setup-arm64.exe` | `67ca5da85fc5f0e00c8bab4a0b630d337f0947830fc211bd4fa092faf8d6becb` |
| `PlateLink-0.3.5-Windows-arm64.zip` | `5dcd2f68310da5d5550687c116cfec48d96848c4aabe573700e975e279d4b469` |
| `PlateLink-0.3.5.apk` | `8989b0d8c820aaa2e86dac25150a7bd7e267e828ba0c2caf413e0aadc6eca2cf` |

<details>
<summary><strong>Verify on Windows (PowerShell)</strong></summary>

```powershell
Get-FileHash -Algorithm SHA256 .\PlateLink-0.3.5-Setup.exe
Get-FileHash -Algorithm SHA256 .\PlateLink-0.3.5-Windows-x64.zip
```

</details>

---

## Automatic Updates

Once installed from a **non-prerelease** release, PlateLink checks its platform-specific manifest (`latest.json`, `latest-win32-arm64.json`, or `latest-android.json`), verifies the package's SHA-256 digest over HTTPS, and prompts you to update inside the app.

> *Note:* Because `v0.3.5` is currently published as a **Pre-release**, existing builds won't auto-update to it until it is marked **Latest**.

---

## Evaluation & Security Notices

- **Evaluation build:** Verify checksums before running. Do not rely on PlateLink as food-safety certification or your only backup of operational records.
- **Unsigned Windows installers:** Windows Defender SmartScreen may show an *Unknown publisher* warning on first launch until a code-signing certificate is configured. ARM64 builds are verified structurally and still awaiting testing on ARM64 hardware.
- **Android signing:** `PlateLink-0.3.5.apk` is currently debug-signed and requires **Android 14+ (`minSdk 34`)**. Uninstall any differently signed older APK before installing.
- **Privacy & account deletion:** Read the full [Privacy Policy](https://platelink-source.onrender.com/privacy). You can permanently delete your account inside **Account → Delete account**.

<div align="center">
  <small>PlateLink &nbsp;·&nbsp; Compiled binaries &amp; SHA-256 verified update manifests only &nbsp;·&nbsp; <a href="https://github.com/Denvex-CV/PlateLink/releases">All Releases</a></small>
</div>