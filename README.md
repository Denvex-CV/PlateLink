<div align="center">

# PlateLink

**From campus kitchens to local tables — fast, verifiable surplus food redistribution for India.**

<p>
  <a href="https://github.com/Denvex-CV/PlateLink/releases/tag/v4.0.2">
    <img src="https://img.shields.io/badge/Latest%20Release-v4.0.2-B83226?style=for-the-badge&labelColor=31576A" alt="PlateLink v4.0.2 Latest Release" />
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
  <a href="https://github.com/Denvex-CV/PlateLink/releases/tag/v4.0.2"><strong>Release v4.0.2</strong></a>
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
>
> **Evaluation Build Notice:** PlateLink is currently an evaluation build for synthetic/fictional testing until qualified food-safety, legal/DPDP, and independent security sign-offs are completed. Payments/Razorpay remain paused.

---

## Downloads (`v4.0.2` Latest · Windows & Android 14+)

| Platform | File | Best For | Direct Link |
| :--- | :--- | :--- | :--- |
| **Website (`/downloads`)** | Direct Download & NGO Lookup | Check verified NGOs in your city & download directly | [Open phonkblaster.me/downloads](https://phonkblaster.me/downloads) |
| **Windows Intel / AMD (x64)** | `PlateLink-4.0.2-Setup.exe` | Standard per-user install (no admin rights needed) | [Download Installer (143.0 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v4.0.2/PlateLink-4.0.2-Setup.exe) |
| **Windows Intel / AMD (x64)** | `PlateLink-4.0.2-Windows-x64.zip` | Portable extract-and-run folder / updater payload | [Download ZIP (195.3 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v4.0.2/PlateLink-4.0.2-Windows-x64.zip) |
| **Windows ARM64** | `PlateLink-4.0.2-Setup-arm64.exe` | Snapdragon / ARM64 Windows 11 PCs | [Download ARM64 Installer (134.4 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v4.0.2/PlateLink-4.0.2-Setup-arm64.exe) |
| **Windows ARM64** | `PlateLink-4.0.2-Windows-arm64.zip` | Portable ARM64 extract-and-run folder | [Download ARM64 ZIP (192.3 MB)](https://github.com/Denvex-CV/PlateLink/releases/download/v4.0.2/PlateLink-4.0.2-Windows-arm64.zip) |
| **Android 14+ (API 34+)** | `PlateLink-4.0.1.apk` | Current release-signed APK for Android 14, 15 & 16+ *(4.0.2 APK pending keystore build)* | [Download v4.0.1 APK (349 KB)](https://github.com/Denvex-CV/PlateLink/releases/download/v4.0.1/PlateLink-4.0.1.apk) |

> **On Android 13 or older?** The APK strictly targets **Android 14+ (`minSdk 34`, `targetSdk 36`)**, so older Android versions will show *"problem while parsing the package"*. Full workspace coordination, sign-in, and uploads run in the **Windows** and **Android 14+** apps; browsers on [phonkblaster.me](https://phonkblaster.me) show the read-only city NGO directory and direct `/downloads`.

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

## What's New in `v4.0.2`

- **Security & Access-Control Hardening:**
  - Password reset revokes passkeys, linked OAuth/phone identities, pending challenges, and extra reset tokens in one transaction.
  - Admin-rejected NGO reviews cannot be bypassed by donors, automated checks, FSSAI edits, duplicate accounts, or delete + re-registration, with automatic idempotent startup seeding and an audited admin unblock recovery path.
  - Enforced PostgreSQL/Supabase TLS certificate verification by default, fail-closed production origin checks, sibling session revocation on passkey removal, SSE stream limits with automatic reconnect backoff, shared server-keyed password rate limiting, serialized `409` conflict checks on concurrent settings writes, and iOS/Android external URL scheme allowlisting.
- **In-App Update Release Notes & Splash:**
  - Added an opening native splash screen on Desktop & Android, plus automatic **What's New** release notes expanded during updates and shown once after restarting (`v4.0.2+`).
- **Website & Infrastructure:**
  - Dedicated [`/downloads`](https://phonkblaster.me/downloads) page synced from GitHub Releases with direct installer streaming, read-only public NGO directory (`GET /api/public/ngos`), `/health` & `/ready` probes, and multi-instance advisory-locked refresh polling.

---

## Quick Start

### Windows (Installer — Recommended)
1. Download `PlateLink-4.0.2-Setup.exe` (Intel/AMD) or `PlateLink-4.0.2-Setup-arm64.exe` (ARM64).
2. Run the wizard — installs per-user under `%LOCALAPPDATA%\Programs\PlateLink` (no admin rights required).
3. Launch **PlateLink** from the Start menu or Desktop shortcut.

### Windows (Portable)
1. Download and extract the entire `PlateLink-4.0.2-Windows-x64.zip` (or ARM64 ZIP) folder together.
2. Double-click `PlateLink\PlateLink.exe` (keep all DLLs, `locales/`, and `resources/` beside it).

### Android 14+ (Direct APK)
1. Download `PlateLink-4.0.1.apk` (release-signed `v4.0.1`) on an **Android 14, 15, or 16** phone and install it.
2. If upgrading from the older debug-signed `v0.3.5` APK, uninstall `v0.3.5` once first. It connects pre-configured to `https://phonkblaster.me`.

---

## Verify Downloads

| File | SHA-256 |
| :--- | :--- |
| `PlateLink-4.0.2-Setup.exe` | `01303360b21dbe9c722b43174a9d4983ca3640e68c7c534224dab325e53ee2d5` |
| `PlateLink-4.0.2-Windows-x64.zip` | `454fa6d1bc817f421d0ed7f154d53a39229b7930946faecd251f590cf20d7436` |
| `PlateLink-4.0.2-Setup-arm64.exe` | `483a1b08caff7dcc99a3bc72a613a167bba01dbac0cb1b66d71e8bf9d21a5a7a` |
| `PlateLink-4.0.2-Windows-arm64.zip` | `383627a8a811ff9ff51c59209e1a468578ea24cdd5e7bd502292599d4890a410` |
| `PlateLink-4.0.1.apk` | `8930293ffc12e0fe425bc12fe74442f9c5250544395a42bdb92631cb2a21f695` |

<details>
<summary><strong>Verify on Windows (PowerShell)</strong></summary>

```powershell
Get-FileHash -Algorithm SHA256 .\PlateLink-4.0.2-Setup.exe
Get-FileHash -Algorithm SHA256 .\PlateLink-4.0.2-Windows-x64.zip
```

</details>

---

## Automatic Updates

- **Windows (`v4.0.1` → `v4.0.2+`):** Open **Settings → Check for updates** inside your installed app (or wait for the background check) to download, verify SHA-256 against `latest.json` (`latest-win32-arm64.json` on ARM64), read **What's New**, and relaunch automatically. *(Note: older `0.3.5` / `4.0.0` Windows installs must run `PlateLink-4.0.2-Setup.exe` once because their built-in launcher had an exit-relaunch bug fixed in `v4.0.1`.)*
- **Android (`v4.0.1+`):** Checks `latest-android.json` over HTTPS, verifies SHA-256, and displays What's New release notes before launching the installer.

---

## Evaluation & Security Notices

- **Evaluation draft:** Verify checksums before running. Do not rely on PlateLink as food-safety certification or legal clearance prior to qualified review.
- **Unsigned Windows installers:** Windows Defender SmartScreen may show an *Unknown publisher* warning on first launch until an Authenticode signing certificate is configured. ARM64 builds are verified structurally and still awaiting testing on ARM64 hardware.
- **Privacy & account deletion:** Read the full [Privacy Policy](https://phonkblaster.me/privacy). You can permanently delete your account inside **Account → Delete account**.

<div align="center">
  <small>PlateLink &nbsp;·&nbsp; Compiled binaries &amp; SHA-256 verified update manifests only &nbsp;·&nbsp; <a href="https://github.com/Denvex-CV/PlateLink/releases">All Releases</a></small>
</div>