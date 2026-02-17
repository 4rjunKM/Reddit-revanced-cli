# 👽 Reddit ReVanced — CLI ARM64 Builds

![Build](https://img.shields.io/badge/build-ReVanced%20CLI-orange)
![Android](https://img.shields.io/badge/android-6.0%2B-green)
![Architecture](https://img.shields.io/badge/arch-arm64--v8a-blue)
![License](https://img.shields.io/badge/license-GPL--3.0-blue)

Unofficial Reddit ReVanced builds generated using a reproducible **ReVanced CLI** pipeline.

This repository distributes ARM64 APK releases patched using supported ReVanced patches for the official Reddit client.

---

## ⬇️ Download

👉 **Latest Release**  
https://github.com/4rjunKM/reddit-revanced-cli/releases/latest

| Architecture | Device Type | File |
|---|---|---|
| arm64-v8a | Modern 64-bit Android devices | reddit-revanced-arm64-v8a.apk |

✔ ARM64 only  
✔ nodpi universal build  
✔ Built from supported base version

---

## ✨ Applied ReVanced Patches (Reddit)

This build targets the official Reddit package:

`com.reddit.frontpage`

The following patches were applied using ReVanced CLI:

### 🚫 Ads & Feed Cleanup
- **Hide Ads**
  - Removes promoted posts and sponsored content from feeds when supported.

### 🔗 Privacy Improvements
- **Sanitize Sharing Links**
  - Removes tracking parameters such as `utm_source`, `utm_medium`, and similar analytics tags from shared URLs.

### 📸 UI Behaviour Tweaks
- **Disable Screenshot Popup**
  - Prevents the “Share this post” popup that normally appears when taking screenshots.

### ⭐ Premium Interface Support
- **Premium Icon Unlock Support**
  - Enables supported premium-style interface elements and icon visibility.
  - This affects UI only and does not enable server-side subscription benefits.

---

## 🛠 Installation

1. Disable or uninstall the original Reddit app.
2. Download the ARM64 APK from Releases.
3. Install the APK manually.
4. Open the app and sign in.
5. Disable Play Store auto-updates for Reddit.

---

## 📦 Build Information

| Field | Value |
|---|---|
| Base App | Reddit (supported version) |
| Patch Engine | ReVanced CLI |
| Integrations | Included |
| Architecture | arm64-v8a |
| DPI | nodpi |
| Min Android | 6.0+ |

---

## 🧰 Build Stack

ReVanced CLI  
https://github.com/revanced/revanced-cli

ReVanced Patches  
https://github.com/revanced/revanced-patches

ReVanced Integrations  
https://github.com/revanced/revanced-integrations

---

## 🔄 Project Purpose

This repository is a **release distribution hub**, not a development project.

Goals:

- Provide verified Reddit ReVanced builds
- Track version history
- Maintain a reproducible CLI build process
- Offer a stable download endpoint

---

## ⚠ Disclaimer

This is an **unofficial modification**.

- Not affiliated with Reddit
- Not affiliated with the ReVanced team
- All trademarks belong to their respective owners
- Patches modify client-side behaviour only
- Use at your own risk
