<div align="center">

<h1>PlateLink</h1>

<p><strong>From campus kitchens to local tables — fast, verifiable surplus food redistribution.</strong></p>

<p>
  <a href="https://github.com/Denvex-CV/PlateLink/releases/latest">
    <img src="https://img.shields.io/github/v/release/Denvex-CV/PlateLink?style=for-the-badge&color=B83226&labelColor=31576A&label=Latest" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Windows-x64-31576A?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Android-Direct%20APK-31576A?style=for-the-badge&logo=android&logoColor=white" alt="Android APK" />
  <img src="https://img.shields.io/badge/Updates-Automatic%20%7C%20SHA--256-B83226?style=for-the-badge" alt="Automatic SHA-256 Verified Updates" />
</p>

<p>
  <a href="https://github.com/Denvex-CV/PlateLink/releases/latest"><strong>Download Latest Release</strong></a>
  &nbsp;·&nbsp;
  <a href="#quick-start">Quick Start</a>
  &nbsp;·&nbsp;
  <a href="#features">Features</a>
  &nbsp;·&nbsp;
  <a href="#automatic-updates">Auto-Updates</a>
  &nbsp;·&nbsp;
  <a href="#verify-downloads">Verify Checksums</a>
</p>

</div>

---

> **Official Releases Repository** — This repository distributes compiled **PlateLink** installers, portable archives, Android APKs, SHA-256 checksums, and update manifests only. No source code is published here.

---

## Downloads

Install **once** — every future update is detected, downloaded, SHA-256 verified, and applied automatically inside the app.

| Platform | Package | Recommended For | Download |
| :--- | :--- | :--- | :--- |
| **Windows x64** | `PlateLink-<version>-Setup.exe` | Standard per-user install (Start Menu & Desktop shortcuts, no admin rights) | [Download Installer](https://github.com/Denvex-CV/PlateLink/releases/latest) |
| **Windows x64** | `PlateLink-<version>-Windows-x64.zip` | Portable extract-and-run folder (`PlateLink\PlateLink.exe`) | [Download Portable ZIP](https://github.com/Denvex-CV/PlateLink/releases/latest) |
| **Android (8.0+)** | `PlateLink-<version>.apk` | Direct phone install with built-in in-app updater | [Download APK](https://github.com/Denvex-CV/PlateLink/releases/latest) |

> Check the **[Latest Release](https://github.com/Denvex-CV/PlateLink/releases/latest)** page for the exact filenames, release notes, and SHA-256 checksums attached to each build.

---

## How PlateLink Works

```text
  Campus Kitchen              5 km Ranked Match             Verified Handoff            Distribution Ledger
 ┌────────────────┐         ┌──────────────────┐          ┌──────────────────┐         ┌────────────────────┐
 │ Post surplus   │  ────▶  │ Rank eligible    │  ────▶   │ Evidence photo,  │  ────▶  │ Track distributed, │
 │ batch & expiry │         │ NGOs by distance,│          │ checks & dual    │         │ discarded & open   │
 │ ceiling        │         │ capacity & rate  │          │ actor sign-off   │         │ quantities         │
 └────────────────┘         └──────────────────┘          └──────────────────┘         └────────────────────┘
```

---

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Smart 5 km PostGIS Matching</h3>
      <p>Calculates real geodesic distances and available NGO storage capacity automatically, cascading offers one partner at a time without resetting expiry deadlines.</p>
    </td>
    <td width="50%" valign="top">
      <h3>Custody &amp; Audit Ledger</h3>
      <p>Separates listing photos from handoff evidence, enforces two-party verification on pickups, and reconciles distributed and discarded weights transparently.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Google Maps, GPS &amp; Aerial View</h3>
      <p>Interactive pin picker with address search, OS GPS with network geolocation fallback, satellite toggle, multi-kitchen management, and Google 3D Aerial View previews where supported.</p>
    </td>
    <td width="50%" valign="top">
      <h3>Mobile-First Phone UX</h3>
      <p>Edge-to-edge Android layout with safe-area padding, bottom tab navigation, full-width bottom-sheet dialogs, native camera/gallery photo uploads, and predictive back support.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Offline-Resilient Desktop App</h3>
      <p>Runs a local loopback workspace with PGlite/PostGIS on Windows x64 — zero Node.js, database, PATH edits, or environment variable setup required.</p>
    </td>
    <td width="50%" valign="top">
      <h3>Zero-Config In-App Updates</h3>
      <p>Checks for updates quietly in the background, verifies SHA-256 checksums before touching installed files, fails silently when offline, and relaunches cleanly after updating.</p>
    </td>
  </tr>
</table>

---

## Automatic Updates

You never need to revisit GitHub, run terminal commands, or edit Windows environment variables after your first install.

| Platform | Experience | Update Feed |
| :--- | :--- | :--- |
| **Windows** | Downloads silently in the background with live progress, then shows a clean **`Restart to update` / `Later`** pill (or installs cleanly on exit). Works for **both** `Setup.exe` and portable `PlateLink.exe`. | [`latest.json`](https://github.com/Denvex-CV/PlateLink/releases/latest/download/latest.json) |
| **Android** | Checks automatically on launch, prompts with release notes, verifies SHA-256, and opens Android's native 1-tap installer. *(One-time **"Allow from this source"** toggle required on first self-update.)* | [`latest-android.json`](https://github.com/Denvex-CV/PlateLink/releases/latest/download/latest-android.json) |
| **Web / Hosted** | Detects server redeploys automatically via `/api/version` and shows a subtle **`New version available — Reload`** notice. | Built into server |

---

## Quick Start

### Windows (Installer — Recommended)
1. Download `PlateLink-<version>-Setup.exe` from the [Latest Release](https://github.com/Denvex-CV/PlateLink/releases/latest).
2. Run the setup wizard — it installs for your Windows account inside `%LOCALAPPDATA%\Programs\PlateLink` (no administrator rights needed).
3. Launch **PlateLink** from the Start menu or Desktop shortcut.
4. Future updates appear automatically inside the app (`Settings → Updates` also lets you check manually anytime).

### Windows (Portable)
1. Download `PlateLink-<version>-Windows-x64.zip` and extract the **entire** `PlateLink` folder together.
2. Double-click `PlateLink\PlateLink.exe` (keep all adjacent DLLs, `locales/`, and `resources/` in the same folder).
3. Future updates replace the folder safely in place while keeping your local database and photos untouched.

### Android (Direct APK)
1. Download `PlateLink-<version>.apk` on your Android 8.0+ phone and install it.
2. On first launch, enter your **hosted HTTPS PlateLink server URL** *(Android connects to a hosted HTTPS backend — it does not run PostgreSQL/PostGIS locally on the phone).*
3. When a future update ships, tap **Update now** in the in-app prompt.

---

## Verify Downloads

Every release ships with `SHA256SUMS.txt` (Windows) and `PlateLink-<version>-android-SHA256SUMS.txt` (Android).

<details>
<summary><strong>How to verify SHA-256 on Windows (PowerShell)</strong></summary>

```powershell
Get-FileHash -Algorithm SHA256 .\PlateLink-<version>-Setup.exe
Get-FileHash -Algorithm SHA256 .\PlateLink-<version>-Windows-x64.zip
```

Compare the output hash against the matching line in `SHA256SUMS.txt` on the release page.

</details>

<details>
<summary><strong>How to verify SHA-256 on macOS / Linux</strong></summary>

```bash
sha256sum -c SHA256SUMS.txt
```

</details>

---

## Evaluation & Security Notices

- **Evaluation build:** PlateLink is currently an evaluation application — use synthetic records only and do not rely on it as food-safety certification or sole record storage.
- **Unsigned Windows builds:** Until a Windows code-signing certificate is configured, Microsoft Defender SmartScreen may display an *Unknown publisher* prompt on first launch. Verify the SHA-256 checksum before running.
- **Data location:** Desktop data lives under your Windows user profile (`%APPDATA%\PlateLink`), completely separate from the install directory, so updates and uninstalls never erase your local records.
- **Keyboard shortcuts (Desktop):** `Ctrl+1` focuses the main local workspace; `Ctrl+2` opens a separate second sign-in window.

---

<div align="center">
  <small>PlateLink &nbsp;·&nbsp; Compiled binaries &amp; signed update manifests only &nbsp;·&nbsp; <a href="https://github.com/Denvex-CV/PlateLink/releases">All Releases</a></small>
</div>
