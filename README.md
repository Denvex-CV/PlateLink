> [!CAUTION]
> **Proprietary & Closed Source — All Rights Reserved.**
> **PlateLink** and its source code are **NOT open source**. No source code is published here, and **no permission is granted to copy, fork, modify, redistribute, mirror, reverse engineer, or reuse** this software, its binaries, branding, assets, or documentation without prior written permission from the owner.

<div align="center">

<img src="assets/logo.png" alt="PlateLink logo" width="92" height="92" />

# PlateLink

**Surplus vegetarian food redistribution for India — fast matching, verified custody, and audit-ready traceability.**

<p>
  <a href="https://github.com/Denvex-CV/PlateLink/releases/tag/v5.5.0">
    <img src="https://img.shields.io/badge/release-v5.5.0-C62828?style=for-the-badge&labelColor=141111" alt="PlateLink v5.5.0" />
  </a>
  <img src="https://img.shields.io/badge/Windows-x64-1F1E1D?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Android-14%2B%20(API%2034%2B)-1F1E1D?style=for-the-badge&logo=android&logoColor=white" alt="Android 14+" />
  <img src="https://img.shields.io/badge/Region-India%20Only-C62828?style=for-the-badge" alt="India Only" />
  <img src="https://img.shields.io/badge/Integrity-SHA--256%20Verified-15803D?style=for-the-badge" alt="SHA-256 Verified" />
</p>

<p>
  <a href="#downloads-v550"><strong>Downloads</strong></a> &nbsp;·&nbsp;
  <a href="#whats-new-in-v550">What’s New</a> &nbsp;·&nbsp;
  <a href="#how-it-works">How It Works</a> &nbsp;·&nbsp;
  <a href="#verify-downloads-sha-256">Verify Checksums</a> &nbsp;·&nbsp;
  <a href="https://phonkblaster.me">Verified NGO Directory</a> &nbsp;·&nbsp;
  <a href="https://phonkblaster.me/privacy-policy">Privacy</a>
</p>

</div>

---

## Downloads (`v5.5.0`)

| Platform | File | Size | Direct Download |
| :--- | :--- | :--- | :--- |
| **Windows Intel / AMD (x64)** | `PlateLink-5.5.0-Setup.exe` | 109.7 MB | [Download Installer](https://github.com/Denvex-CV/PlateLink/releases/download/v5.5.0/PlateLink-5.5.0-Setup.exe) |
| **Android 14+ (API 34+)** | `PlateLink-5.5.0.apk` | 289 KB | [Download APK](https://github.com/Denvex-CV/PlateLink/releases/download/v5.5.0/PlateLink-5.5.0.apk) |
| **Web Directory** | Public lookup & downloads | Browser | [phonkblaster.me/downloads](https://phonkblaster.me/downloads) |

*(Upgrading from `v5.0.2` on Windows? Run `PlateLink-5.5.0-Setup.exe` directly — `.zip` update bundles were removed per release policy. Android 14+ installs update in place automatically via `latest-android.json`.)*

## What’s New in `v5.5.0`

- **Bespoke 4.2s Startup Intro:** Full-bleed warm canvas with converging crimson arcs, exact vector bowl-and-handshake stroke drawing, crimson flood-fill lock, masked `PlateLink` wordmark reveal, and curved upward curtain handoff (reduced-motion safe, plays once per session).
- **Animated What’s New Carousel:** Paginated 3-card update dialog and mobile bottom sheet featuring a floating PlateLink phone hero illustration, themed icon badges, smooth dot transitions, and **Explore What’s New** CTA.
- **Refined Bright Light UI & Finalized Mark:** Cohesive light palette across web, desktop, and Android with the finalized open-bowl handshake icon and crisp `Plate` / `Link` spacing.
- **Symmetrically Curved Modals & Floating Pill Scrollbars:** Rounded left and right corners across every popup and sheet with thin pill scrollbars and zero native square arrows.
- **Sticky Top Bar & Fixed Mobile Nav:** Header remains pinned while scrolling on desktop and mobile, desktop nav tabs stay on one line, and mobile bottom navigation stays anchored at the bottom.
- **Balanced Dashboard & 4-Column Footer:** Unstretched empty `Food Share` cards, unclipped `Nearby NGOs` hints, streamlined Settings, and a calm 4-column footer (`PlateLink`, `Platform`, `Company`, `Terms & Policies`).
- **Draft Plans Preview (`/pricing`):** UI-only INR comparison preview (`Community Free`, `Donor Pro ₹299/mo`, `Multi-Branch ₹799/mo`) with no live payment collection yet.
- **Performance & Responsiveness:** Removed heavy full-screen SVG noise filters and GPU-expensive `backdrop-filter` blurs over live maps, headers, and dialogs while preserving live SSE reconnects and session reliability.

## How It Works

| Step | Action | Outcome |
| :--- | :--- | :--- |
| **1. List** | Donor kitchen posts surplus vegetarian food with quantity, holding temperature, and use-by time | Large lots auto-split atomically across 2–3 verified NGOs within 5 km |
| **2. Match & Verify** | Same-city verified NGOs receive live offers | Fail-closed KYC/FSSAI admin review ensures only approved partners receive offers |
| **3. Handover** | Pickup inspection checklist, EXIF-stripped evidence photo, and scoped volunteer relay (`/relay`) | Signed timestamps establish custody from kitchen to NGO |
| **4. Reconcile** | Distribution/disposal logging and Ledger period filters | Export NAAC/CSR audit CSVs with SHA-256 checksums or share an opt-in partner seal (`/partner/:id`) |

## Verify Downloads (SHA-256)

| File | SHA-256 |
| :--- | :--- |
| `PlateLink-5.5.0-Setup.exe` | `bab7295ac4786bd7df90cba11a261637e13fec5685a35e56983efefaf25a2b9a` |
| `PlateLink-5.5.0.apk` | `0248dac850bfa3983da74c6dbc187664cbf03695b8ef0db03a718839a4f8eed8` |

<details>
<summary><strong>Verify checksums on Windows (PowerShell)</strong></summary>

```powershell
Get-FileHash -Algorithm SHA256 .\PlateLink-5.5.0-Setup.exe
Get-FileHash -Algorithm SHA256 .\PlateLink-5.5.0.apk
```

Compare against `SHA256SUMS.txt` and `PlateLink-5.5.0-android-SHA256SUMS.txt` attached to the release.

</details>

## Updates

- **Android 14+:** Checks `https://github.com/Denvex-CV/PlateLink/releases/latest/download/latest-android.json` over HTTPS, verifies the APK SHA-256 digest, shows **What’s New**, and updates in place cleanly (signed with the same release certificate across upgrades).
- **Windows x64:** Starting with `v5.5.0`, Windows checks `https://github.com/Denvex-CV/PlateLink/releases/latest/download/latest.json`, verifies the SHA-256 digest of `Setup.exe`, and installs updates automatically with **no `.zip` archives**. *(Existing `v5.0.2` installs only support `.zip` updates — run `PlateLink-5.5.0-Setup.exe` once manually to switch to `.exe` auto-updates.)*

## Security, Privacy & Notices

- **Security:** Argon2id password hashing, strict nonce CSP, SSRF-protected outbound fetches, EXIF stripping on uploaded photos/certificates, persistent device sessions, and SHA-256 verified Android updates.
- **Food-safety responsibility:** Donor kitchens and NGOs remain physically responsible for inspecting food quality, safe holding temperatures, allergen labeling, and complying with applicable FSSAI surplus-food regulations.
- **Unsigned Windows installers:** Windows Defender SmartScreen may show an *Unknown publisher* prompt on first launch until code signing is configured.
- **Policies:** [Privacy Policy](https://phonkblaster.me/privacy-policy) · [Terms of Service](https://phonkblaster.me/terms-of-service) · [Refund Policy](https://phonkblaster.me/refund-policy) · [Contact Us](https://phonkblaster.me/contact) · [About Us](https://phonkblaster.me/about). Signed-in users can delete their account and associated data directly inside **Settings → Delete My Account**.


## License & Proprietary Notice

- **Not Open Source — All Rights Reserved.** PlateLink (application binaries, backend, UI, artwork, logo, and documentation) is strictly proprietary software.
- **Strictly Prohibited:** Copying, redistributing, re-hosting, modifying, decompiling, reverse engineering, or publishing derivative works without explicit written authorization is prohibited.
- This repository exists solely to distribute official compiled **PlateLink** releases, SHA-256 checksums, and Android update manifests to end users.

<div align="center">
  <small>PlateLink &nbsp;·&nbsp; Compiled installers, signed APKs &amp; SHA-256 checksums only &nbsp;·&nbsp; <a href="https://github.com/Denvex-CV/PlateLink/releases">All Releases</a></small>
</div>
