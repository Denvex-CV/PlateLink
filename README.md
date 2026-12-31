> [!CAUTION]
> **Proprietary & Closed Source — All Rights Reserved.**
> **PlateLink** and its source code are **NOT open source**. No source code is published in this repository, and **no permission is granted to copy, fork, modify, redistribute, mirror, decompile, reverse engineer, or reuse** this software, its installers, APKs, artwork, branding, or documentation without prior written authorization from the owner.

<div align="center">

<img src="assets/logo.png" alt="PlateLink logo" width="96" height="96" />

# PlateLink

**Production-grade surplus vegetarian food rescue for India — verified NGO matching, tamper-evident custody chains, thermal safety guidance, and audit-ready impact reporting.**

<p>
  <a href="https://github.com/Denvex-CV/PlateLink/releases/tag/v5.6.0-rc.2">
    <img src="https://img.shields.io/badge/release-v5.6.0--rc.2%20(Latest)-C62828?style=for-the-badge&labelColor=141111" alt="PlateLink v5.6.0-rc.2" />
  </a>
  <img src="https://img.shields.io/badge/Windows-x64-1F1E1D?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Android-14%2B%20(API%2034%2B)-1F1E1D?style=for-the-badge&logo=android&logoColor=white" alt="Android 14+" />
  <img src="https://img.shields.io/badge/Region-India%20Only-C62828?style=for-the-badge" alt="India Only" />
  <img src="https://img.shields.io/badge/Custody-Ed25519%20Hash--Chained-15803D?style=for-the-badge" alt="Ed25519 Hash-Chained" />
  <img src="https://img.shields.io/badge/License-Proprietary-141111?style=for-the-badge" alt="Proprietary License" />
</p>

<p>
  <a href="#downloads-v560-rc1"><strong>Downloads</strong></a> &nbsp;·&nbsp;
  <a href="#rescue-engines">Rescue Engines</a> &nbsp;·&nbsp;
  <a href="#whats-new-in-v560-rc1">What’s New</a> &nbsp;·&nbsp;
  <a href="#architecture--platform-boundaries">Architecture</a> &nbsp;·&nbsp;
  <a href="#verify-integrity-sha-256--certificate">Verify Checksums</a> &nbsp;·&nbsp;
  <a href="https://phonkblaster.me">Web Directory</a> &nbsp;·&nbsp;
  <a href="https://phonkblaster.me/guides">Guides</a>
</p>

</div>

---

## Downloads (`v5.6.0-rc.2`)

> **Channel notice:** `v5.6.0-rc.2` is named as a pre-release while published as GitHub **`Latest`** so existing Windows and Android installations can update automatically. No `.zip` archives are shipped — direct installers and signed APKs only.

| Platform | Artifact | Size | Version / Code | Direct Download |
| :--- | :--- | :--- | :--- | :--- |
| **Windows Intel / AMD (x64)** | `PlateLink-5.6.0-rc.2-Setup.exe` | 109.6 MB (`114,886,293 B`) | `5.6.0-rc.2` | [Download Installer](https://github.com/Denvex-CV/PlateLink/releases/download/v5.6.0-rc.2/PlateLink-5.6.0-rc.2-Setup.exe) |
| **Android 14+ (API 34+)** | `PlateLink-5.6.0-rc.2.apk` | 293 KB (`300,214 B`) | `5.6.0-rc.2` (`50601`) | [Download APK](https://github.com/Denvex-CV/PlateLink/releases/download/v5.6.0-rc.2/PlateLink-5.6.0-rc.2.apk) |
| **Web Directory & Guides** | Public read-only portal | Browser | Live | [phonkblaster.me/downloads](https://phonkblaster.me/downloads) |

| Release Metadata | Purpose | Link |
| :--- | :--- | :--- |
| `latest.json` | Windows x64 auto-update feed (SHA-256 verified) | [Download JSON](https://github.com/Denvex-CV/PlateLink/releases/download/v5.6.0-rc.2/latest.json) |
| `latest-android.json` | Android in-place auto-update feed (`version_code: 50601`) | [Download JSON](https://github.com/Denvex-CV/PlateLink/releases/download/v5.6.0-rc.2/latest-android.json) |
| `SHA256SUMS.txt` | Windows installer SHA-256 digest | [View File](https://github.com/Denvex-CV/PlateLink/releases/download/v5.6.0-rc.2/SHA256SUMS.txt) |
| `PlateLink-5.6.0-rc.2-android-SHA256SUMS.txt` | Android APK SHA-256 digest | [View File](https://github.com/Denvex-CV/PlateLink/releases/download/v5.6.0-rc.2/PlateLink-5.6.0-rc.2-android-SHA256SUMS.txt) |

**Minimum requirements:** Windows 10/11 (64-bit x64) or Android 14+ (API 34+). Windows ARM64 and macOS builds are not included in `v5.6.0-rc.2`.

---

## Rescue Engines

PlateLink ships **five purpose-built operational engines** engineered specifically for surplus food coordination across Indian cities:

| Engine | What It Does | Output & Safeguards |
| :--- | :--- | :--- |
| **1. Tamper-Evident Custody Ledger** | Chains handoff records with **SHA-256 hash links** and **Ed25519 digital signatures** per event | Public `/verify/:hash` verification page flags `Cryptographically Verified` or `Tampering Detected` (`CHAIN BROKEN`) if any historical row is modified |
| **2. Photo Integrity & Quality Guard** | Computes **64-bit perceptual `dHash`** fingerprints, luminance brightness, and Laplacian sharpness on pickup/inspection images | Flags duplicate/reused photos (`Hamming distance <= 5`), overly dark shots, and blurry images before acceptance |
| **3. Thermal Safety Decay Model** | Models time-temperature exposure across the **5°C–60°C bacterial danger zone** using batch prep time and holding condition | Dynamic decision-support guidance only — never replaces physical visual, aroma, or FSSAI inspection |
| **4. Bayesian NGO Reliability Scoring** | Tracks city-wide pickup completion using Beta-smoothed priors (`α₀ = 4, β₀ = 1`) derived from real `claim → sign` timestamps | Prevents new partners from being unfairly penalized while surfacing consistent turnaround performance |
| **5. Surplus Waste Forecasting** | Groups closed batches by **dish × weekday × meal shift** (`>= 3` samples required) with leave-last-out z-score spike detection | Conservative trim-kg suggestions and private `₹/kg` monthly savings estimates for donor kitchens |

---

## What’s New in `v5.6.0-rc.2`

- **Startup Animations Fixed (PC, Android & Web):** Desktop, Android, and Web intros now follow PlateLink’s own **Reduce motion** setting instead of freezing when Windows visual-effects flags (`Adjust for best performance`) or Android `Animator duration scale = 0` are active.
- **Working Global `Reduce motion` Setting:** Turning on **Settings → Reduce motion** now disables the startup intro (shortening desktop launch wait to ~450 ms), CSS transitions, skeleton shimmers, map loaders, and ambient particles across the entire app, persisted to Electron and Android preferences.
- **Seamless Windows Title Bar Backdrop:** Modal backdrops now start cleanly below the 34px caption strip so the white `— □ ×` controls blend seamlessly with zero harsh cutout.

- **Five Custom Rescue Engines:** End-to-end rollout of the `Ed25519` hash-chained custody ledger (`/verify/:hash`), `dHash` photo integrity & quality checks, 5°C–60°C thermal safety model, Bayesian NGO reliability scoring, and dish-level waste forecasting.
- **Native Android Startup Intro:** Full-bleed warm off-white (`#FAF7F5`) and crimson (`#C62828`) 4-act native splash matching the web and Windows startup choreography without double-playing.
- **Zero-Waste Partner Seal Fixes:** Synchronous clipboard copy fallback (reliable inside Electron and Android WebView), same-origin Electron clipboard permission allowlist, non-wrapping action buttons, and proper `Preview` info-window routing for `/partner/:id`.
- **Google Maps Dialog Fix:** Scoped PlateLink modal and sticky `<header>` styles to `dialog.pl-dialog` so Google Maps’ native `Map Data` popup renders unclipped across desktop, Android, and web.
- **Web Info-Window Routing (Windows):** Fixed footer and legal cross-links (`Privacy`, `Terms`, `Refunds`, `Contact`, `About`, `Disclaimer`, `Guides`, `Downloads`, `/verify/:hash`, `/partner/:id`) to open cleanly inside a sandboxed child window sharing parent session state.
- **Browser Email Verification & Password Reset:** Public `/auth/verify-email` and `/auth/reset-password` flows remain reachable under read-only web mode while stripping URL tokens immediately via `history.replaceState`.
- **Website Clarity & Compliance Upgrades:** Removed the redundant downloads banner from the homepage; added plain-HTML operational surplus guides (`/guides`), `/disclaimer`, `/robots.txt`, `/sitemap.xml`, and Google personalized-ad opt-out disclosures in the Privacy Policy. **Pricing remains web-only and hidden inside Windows and Android apps.**

---

## Architecture & Platform Boundaries

| Surface | Role | Write Access & Isolation |
| :--- | :--- | :--- |
| **Windows Desktop App** | Full donor, NGO, and admin workspace | Isolated sandboxed renderer, session cookie flushing, native auto-updater via `latest.json` |
| **Android 14+ App** | Full mobile donor, NGO, and admin workspace | Native WebView (`minSdk 34`, `targetSdk 36`), release-signed APK, camera/GPS prompts, in-place updater via `latest-android.json` |
| **Public Web Portal (`phonkblaster.me`)** | NGO directory, `/downloads`, `/guides`, `/pricing`, `/partner/:id`, `/verify/:hash`, `/relay`, and legal pages | Read-only web directory by default; workspace writes require the desktop or Android app |

### End-to-End Rescue Workflow

| Stage | Action | Record Created |
| :--- | :--- | :--- |
| **1. List** | Donor posts surplus vegetarian batch with quantity, holding temperature, allergens, and use-by deadline | Atomic offer dispatch (or auto-split across 2–3 verified NGOs within 5 km) |
| **2. Verify & Claim** | Admin-approved, same-city FSSAI-verified NGO claims the batch | Timestamped claim event chained into the custody ledger |
| **3. Inspect & Handover** | Pickup inspection checklist, EXIF-stripped & `dHash`-checked evidence photo, optional expiring `/relay` volunteer link | Signed `Ed25519` handoff record verifiable at `/verify/:hash` |
| **4. Reconcile & Report** | Distribution/disposal logging, period filtering, and private `₹/kg` cost tracking | Audit-ready NAAC/CSR CSV export with SHA-256 digest & opt-in `/partner/:id` Zero-Waste Seal |

---

## Verify Integrity (SHA-256 & Certificate)

Always verify release hashes before installing binaries downloaded outside automatic in-app updates.

| File | SHA-256 Digest |
| :--- | :--- |
| `PlateLink-5.6.0-rc.2-Setup.exe` | `9ab18f1371ed7adc134f7d9d04500e006242a010cf548d304083f95cad953af0` |
| `PlateLink-5.6.0-rc.2.apk` | `f952e0d442e9220743fa06354c3db9a751d1e16b2c239638ffa9f7518c39af6b` |
| **Android Signing Certificate (APK v2/v3)** | `fa4eddee8f934c020aa47f4f56c246669863f769d0c77859bf32f09103ae66ac` |

<details>
<summary><strong>Windows verification commands (PowerShell / cmd)</strong></summary>

```powershell
# PowerShell
Get-FileHash -Algorithm SHA256 .\PlateLink-5.6.0-rc.2-Setup.exe
Get-FileHash -Algorithm SHA256 .\PlateLink-5.6.0-rc.2.apk
```

```cmd
:: Command Prompt
certutil -hashfile PlateLink-5.6.0-rc.2-Setup.exe SHA256
certutil -hashfile PlateLink-5.6.0-rc.2.apk SHA256
```

</details>

<details>
<summary><strong>Linux / macOS & Android APK signature verification</strong></summary>

```bash
sha256sum PlateLink-5.6.0-rc.2-Setup.exe PlateLink-5.6.0-rc.2.apk
apksigner verify --print-certs PlateLink-5.6.0-rc.2.apk
```

Confirm `Signer #1 certificate SHA-256 digest` equals:
`fa4eddee8f934c020aa47f4f56c246669863f769d0c77859bf32f09103ae66ac`

</details>

---

## Automatic Updates & Upgrading

- **Windows x64:** Installed `v5.5.0+` builds poll `https://github.com/Denvex-CV/PlateLink/releases/latest/download/latest.json`, verify the SHA-256 digest of `Setup.exe`, and apply updates with **no `.zip` archives**. *(Legacy `v5.0.2` installs only support `.zip` updates — run ``PlateLink-5.6.0-rc.2-Setup.exe` once manually to switch.)*
- **Android 14+:** Installed APKs poll `https://github.com/Denvex-CV/PlateLink/releases/latest/download/latest-android.json`, verify the APK SHA-256 digest, and install in place using the same release signing certificate (`version_code: 50601 > 50600 > 50500`).
- **Troubleshooting stale Windows desktop icons:** Windows Explorer may cache an older shortcut thumbnail after upgrading. Run `ie4uinit.exe -show`, press `F5` on the desktop, or restart Windows Explorer to display the updated crimson/white icon.

---

## Security, Trust & Public Policies

- **Application Security:** Argon2id password hashing, strict nonce Content Security Policy, SSRF-guarded outbound fetches, EXIF metadata stripping on uploads, persistent device sessions, fail-closed KYC/FSSAI NGO review, and SHA-256 verified updates.
- **Unsigned Windows Installer Notice:** Windows Defender SmartScreen may display an *Unknown publisher* prompt on first install until EV/OV Authenticode signing is enabled. Always match SHA-256 checksums above.
- **Operational & Food-Safety Disclaimer:** PlateLink is a software coordination and record-keeping tool — **not** a food-safety authority. Thermal decay alerts, meal/CO₂e estimates, and waste forecasts are decision-support estimates only. Donor kitchens and NGOs remain independently responsible for physical food inspection, holding temperatures, allergen disclosures, and compliance with applicable FSSAI surplus-food regulations.
- **Privacy & Account Controls:** Users can withdraw optional consent or permanently remove their account inside **Settings → Delete My Account** (or via `/delete-account`).

| Resource | Public URL |
| :--- | :--- |
| Operational Surplus Guides | [phonkblaster.me/guides](https://phonkblaster.me/guides) |
| About Us | [phonkblaster.me/about](https://phonkblaster.me/about) |
| Contact & Support | [phonkblaster.me/contact](https://phonkblaster.me/contact) |
| Privacy Policy | [phonkblaster.me/privacy-policy](https://phonkblaster.me/privacy-policy) |
| Terms of Service | [phonkblaster.me/terms-of-service](https://phonkblaster.me/terms-of-service) |
| Refund & Cancellation Policy | [phonkblaster.me/refund-policy](https://phonkblaster.me/refund-policy) |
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
