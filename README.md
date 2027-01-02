> [!CAUTION]
> **Proprietary & Closed Source — All Rights Reserved.**
> **PlateLink** and its source code are **NOT open source**. No source code is published in this repository, and **no permission is granted to copy, fork, modify, redistribute, mirror, decompile, reverse engineer, or reuse** this software, its installers, APKs, artwork, branding, or documentation without prior written authorization from the owner.

<div align="center">

<img src="assets/logo.png" alt="PlateLink logo" width="96" height="96" />

# PlateLink

**Share extra food with verified local NGOs in India (₹0 free) and track daily kitchen food waste in the browser.**

<p>
  <a href="https://github.com/Denvex-CV/PlateLink/releases/tag/v5.7.0">
    <img src="https://img.shields.io/badge/release-v5.7.0%20(Latest)-C62828?style=for-the-badge&labelColor=141111" alt="PlateLink v5.7.0" />
  </a>
  <img src="https://img.shields.io/badge/Windows-x64-1F1E1D?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Android-12%2B%20(API%2031%2B)-1F1E1D?style=for-the-badge&logo=android&logoColor=white" alt="Android 12+" />
  <img src="https://img.shields.io/badge/Region-India%20Only-C62828?style=for-the-badge" alt="India Only" />
  <img src="https://img.shields.io/badge/License-Proprietary-141111?style=for-the-badge" alt="Proprietary License" />
</p>

<p>
  <a href="#downloads-v570"><strong>Downloads</strong></a> &nbsp;·&nbsp;
  <a href="#whats-new-in-v570">What’s New</a> &nbsp;·&nbsp;
  <a href="#verify-integrity-sha-256--certificate">Verify Checksums</a> &nbsp;·&nbsp;
  <a href="#automatic-updates--upgrading">Auto-Updates</a> &nbsp;·&nbsp;
  <a href="https://phonkblaster.me">Website</a> &nbsp;·&nbsp;
  <a href="https://phonkblaster.me/find-ngos">Find NGOs</a> &nbsp;·&nbsp;
  <a href="https://phonkblaster.me/whats-new">Release Notes</a>
</p>

</div>

---

## Downloads (`v5.7.0`)

Release bundles ship **direct installers and signed APKs only** (no `.zip` archives starting from `v5.5.0`).

| Platform | Artifact | Size | Version / Code | Direct Download |
| :--- | :--- | :--- | :--- | :--- |
| **Windows Intel / AMD (x64)** | `PlateLink-5.7.0-Setup.exe` | 109.6 MB (`114,917,640 B`) | `5.7.0` | [Download Installer](https://github.com/Denvex-CV/PlateLink/releases/download/v5.7.0/PlateLink-5.7.0-Setup.exe) |
| **Android 12+ (API 31+)** | `PlateLink-5.7.0.apk` | 307 KB (`314,046 B`) | `5.7.0` (`50700`) | [Download APK](https://github.com/Denvex-CV/PlateLink/releases/download/v5.7.0/PlateLink-5.7.0.apk) |
| **Web Site & Directory** | Browser app & NGO lookup | Browser | Live | [phonkblaster.me/downloads](https://phonkblaster.me/downloads) |

| Release Metadata | Purpose | Link |
| :--- | :--- | :--- |
| `latest.json` | Windows x64 auto-update feed (SHA-256 verified) | [Download JSON](https://github.com/Denvex-CV/PlateLink/releases/download/v5.7.0/latest.json) |
| `latest-android.json` | Android in-place auto-update feed (`version_code: 50700`) | [Download JSON](https://github.com/Denvex-CV/PlateLink/releases/download/v5.7.0/latest-android.json) |
| `SHA256SUMS.txt` | Windows installer SHA-256 digest | [View File](https://github.com/Denvex-CV/PlateLink/releases/download/v5.7.0/SHA256SUMS.txt) |
| `PlateLink-5.7.0-android-SHA256SUMS.txt` | Android APK SHA-256 digest | [View File](https://github.com/Denvex-CV/PlateLink/releases/download/v5.7.0/PlateLink-5.7.0-android-SHA256SUMS.txt) |

**Minimum requirements:** Windows 10/11 (64-bit x64) or **Android 12+ (API 31+)**. Windows ARM64 and macOS builds are not included in `v5.7.0`.

---

## What’s New in `v5.7.0`

- **Android 12+ Support (`minSdk 31`, `targetSdk 36`):** Lowered minimum Android version from Android 14 to Android 12 so phones on Android 12, 13, 14, 15, and 16+ can install and update PlateLink.
- **Smoother Android 16 Startup & Mobile Fixes:** Improved splash animation smoothness, edge-to-edge top status bar inset handling, auth polling reliability, and the mobile What’s New sheet.
- **Cleaner Website & Downloads:** Unified top navigation (`Find NGOs`, `Downloads`, `Pricing`, `About`, `Contact`), simplified `/downloads` and `/pricing`, and restored **Find NGOs nearby** on the homepage with a ≥1.5 s radar animation.
- **Kitchen Waste Tracking (Free Pilot):** Daily meal-shift waste logs, historical ₹/kg cost snapshots (missing rates stay *Unknown*), corrective actions, and frozen monthly report snapshots. Billing is **OFF** during the pilot.
- **Windows Packaging & Integrity Fixes:** Populated `CompanyName`, `ProductVersion`, and `LegalCopyright` PE metadata on the installer, and published clean UTF-8 no-BOM LF checksums and update manifests.

Full timeline and routing benchmark notes: [phonkblaster.me/whats-new](https://phonkblaster.me/whats-new).

---

## Verify Integrity (SHA-256 & Certificate)

| Item | SHA-256 Digest |
| :--- | :--- |
| `PlateLink-5.7.0-Setup.exe` | `13e3615633d0d9dea637af87a9dfbd46cdef92ab23ff107938cf9f52c2eedfda` |
| `PlateLink-5.7.0.apk` | `2b4cd59d5416d322ff7d698f9a921ebe6b01b1977ba0c6d12fac2ce0e24b72ce` |
| Android signing certificate (`CN=PlateLink, C=IN`) | `fa4eddee8f934c020aa47f4f56c246669863f769d0c77859bf32f09103ae66ac` |

<details>
<summary><strong>Windows verification commands (PowerShell / cmd)</strong></summary>

```powershell
# PowerShell
Get-FileHash -Algorithm SHA256 .\PlateLink-5.7.0-Setup.exe
Get-FileHash -Algorithm SHA256 .\PlateLink-5.7.0.apk
```

```cmd
:: Command Prompt
certutil -hashfile PlateLink-5.7.0-Setup.exe SHA256
certutil -hashfile PlateLink-5.7.0.apk SHA256
```

</details>

<details>
<summary><strong>Linux / macOS & Android APK signature verification</strong></summary>

```bash
sha256sum PlateLink-5.7.0-Setup.exe PlateLink-5.7.0.apk
apksigner verify --print-certs PlateLink-5.7.0.apk
```

Confirm `Signer #1 certificate SHA-256 digest` equals:
`fa4eddee8f934c020aa47f4f56c246669863f769d0c77859bf32f09103ae66ac`

</details>

---

## Automatic Updates & Upgrading

- **Windows x64:** Installed `v5.5.0+` builds poll `https://github.com/Denvex-CV/PlateLink/releases/latest/download/latest.json`, verify the SHA-256 digest of `Setup.exe`, and launch the streamlined `/UPDATE=1` installer (no `.zip` archives).
- **Android 12+:** Installed APKs poll `https://github.com/Denvex-CV/PlateLink/releases/latest/download/latest-android.json`, verify the APK SHA-256 digest, and install in place using the same release signing certificate (`version_code: 50700 > 50604 > 50601`).
- **First-time Android update:** Android asks once to allow installing updates from PlateLink (*Allow from this source*).

---

## Security, Food-Safety & Policies

- **Security:** Argon2id password hashing, strict nonce Content Security Policy, SSRF-guarded outbound fetches, EXIF metadata stripping on uploads, persistent device sessions, fail-closed KYC/FSSAI NGO review, and SHA-256 verified updates.
- **Unsigned Windows Installer Notice:** Windows Defender SmartScreen may display an *Unknown publisher* prompt until Authenticode signing is configured. Always verify the SHA-256 checksum above before running.
- **Food-Safety Disclaimer:** PlateLink is a software coordination and record-keeping tool — **not** a food-safety authority. Alerts, forecasts, and estimates are decision-support only. Donor kitchens and NGOs remain independently responsible for physical food inspection, holding temperatures, allergen disclosures, and compliance with applicable FSSAI surplus-food regulations (safe, unserved surplus only — never plate waste or expired food).
- **Billing Status:** Food sharing is ₹0. Kitchen waste tracking is ₹0 during the free pilot with billing turned **OFF**.
- **Privacy & Deletion:** Manage optional consent or delete your account under **Settings → Delete My Account** (or `/delete-account`).

| Resource | Public URL |
| :--- | :--- |
| Find Verified NGOs | [phonkblaster.me/find-ngos](https://phonkblaster.me/find-ngos) |
| Downloads | [phonkblaster.me/downloads](https://phonkblaster.me/downloads) |
| What’s New | [phonkblaster.me/whats-new](https://phonkblaster.me/whats-new) |
| Pricing & Pilot | [phonkblaster.me/pricing](https://phonkblaster.me/pricing) |
| About Us | [phonkblaster.me/about](https://phonkblaster.me/about) |
| Contact & Support | [phonkblaster.me/contact](https://phonkblaster.me/contact) |
| Privacy Policy | [phonkblaster.me/privacy-policy](https://phonkblaster.me/privacy-policy) |
| Terms of Service | [phonkblaster.me/terms-of-service](https://phonkblaster.me/terms-of-service) |
| Refund Policy | [phonkblaster.me/refund-policy](https://phonkblaster.me/refund-policy) |
| Disclaimer | [phonkblaster.me/disclaimer](https://phonkblaster.me/disclaimer) |
| Delete Account | [phonkblaster.me/delete-account](https://phonkblaster.me/delete-account) |

*Policy pages are operational drafts provided for transparency and are not legal advice.*

---

## License & Proprietary Notice

- **Not Open Source — All Rights Reserved.** PlateLink (compiled binaries, backend services, UI, artwork, logo, copy, and release infrastructure) is strictly proprietary software.
- **Strictly Prohibited:** Copying, redistributing, re-hosting, modifying, decompiling, reverse engineering, scraping, or publishing derivative works without explicit written permission from the owner is prohibited.
- This repository exists exclusively to distribute official compiled **PlateLink** releases, SHA-256 checksums, and auto-update manifests.

<div align="center">
  <small>PlateLink &nbsp;·&nbsp; Official Release Distribution Only &nbsp;·&nbsp; <a href="https://github.com/Denvex-CV/PlateLink/releases">All Releases</a> &nbsp;·&nbsp; <a href="https://phonkblaster.me">phonkblaster.me</a></small>
</div>
