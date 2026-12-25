# Carbonum Official Releases

Official distribution repository for **Carbonum** signed Android APKs and SHA-256 checksums.

> **Proprietary Software Notice:** Carbonum is closed-source commercial software. This repository hosts **official compiled releases and checksums only** — no source code is hosted here.

## How to Install & Verify

1. **Download** the latest signed `.apk` (and its `.sha256` checksum file) from the **[Releases](https://github.com/carbonum-ai/carbonum-releases/releases)** page.
   - Only install **signed release** APKs published in this repository. Do not download APKs from unofficial mirrors.
2. **Verify SHA-256 checksum** before installing:
   ```bash
   sha256sum Carbonum-v*.apk
   # Compare the output with the matching .sha256 file in the release assets
   ```
   *(On Windows PowerShell: `Get-FileHash Carbonum-v*.apk -Algorithm SHA256`)*

## Important License Notes (Founder's Pass Beta)

- **Back up your offline `CRB1....` key:** Store your Founder's Pass license key in a safe place outside the app. Clearing app data, resetting storage, or uninstalling the app resets Carbonum to the Free tier until you re-enter your key.
- **Switching to the Termux engine:** The optional Termux engine uses a separate `DATA_DIR` from the embedded Android runtime. If you switch engines, simply re-enter the same `CRB1....` license key.

## Support & Contact

- Official Contact: **`Carbonum2027@gmail.com`**
- SkillTrust Security Registry: **[https://skilltrust.pages.dev/](https://skilltrust.pages.dev/)**
