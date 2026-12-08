<!--
  HOW TO USE
  1. Find & replace every {{PLACEHOLDER}} (ROM_NAME, VERSION, DEVICE, CODENAME, etc.)
  2. Delete any section you don't need
  3. Paste into the GitHub release description, or run:
     gh release create vX.X -F RELEASE_TEMPLATE.md rom.zip boot.img
-->

<div align="center">

# 🌌 {{ROM_NAME}}
### {{ANDROID_VERSION}} · {{BASE}} · v{{VERSION}}

![Android](https://img.shields.io/badge/Android-{{ANDROID_VERSION}}-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Device](https://img.shields.io/badge/Device-{{CODENAME}}-0A84FF?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-{{Stable|Beta|Alpha}}-brightgreen?style=for-the-badge)
![Build](https://img.shields.io/badge/Build-{{YYYYMMDD}}-8A2BE2?style=for-the-badge)
![Downloads](https://img.shields.io/github/downloads/{{USER}}/{{REPO}}/{{TAG}}/total?style=for-the-badge&color=orange)

*{{One-line tagline about your ROM, e.g. "Clean. Smooth. Yours."}}*

</div>

---

## 📸 Screenshots

<div align="center">

| Lock Screen | Home | Quick Settings | Settings |
|:-:|:-:|:-:|:-:|
| <img src="{{IMG_URL_1}}" width="200"> | <img src="{{IMG_URL_2}}" width="200"> | <img src="{{IMG_URL_3}}" width="200"> | <img src="{{IMG_URL_4}}" width="200"> |

</div>

> 💡 Tip: drag & drop images into the release editor, then copy the generated URLs here.

---

## ⬇️ Downloads

| File | Description | Size | SHA256 |
|:--|:--|:-:|:--|
| 📦 **[{{ROM_ZIP_NAME}}.zip]({{DIRECT_LINK}})** | Full ROM (flash via recovery) | {{SIZE}} MB | `{{SHA256}}` |
| 🥾 [boot.img]({{LINK}}) | Boot image (if needed) | {{SIZE}} MB | `{{SHA256}}` |
| 🔧 [vendor_boot.img]({{LINK}}) | Vendor boot (if needed) | {{SIZE}} MB | `{{SHA256}}` |
| 🛟 [recovery.img]({{LINK}}) | Recommended recovery | {{SIZE}} MB | `{{SHA256}}` |

**Mirrors:** [SourceForge]({{SF_LINK}}) · [Mega]({{MEGA_LINK}}) · [Google Drive]({{GDRIVE_LINK}})

---

## ✨ What's New

### 🎨 UI / UX
- {{Feature or change}}
- {{Feature or change}}

### ⚡ Performance & Battery
- {{Improvement}}
- {{Improvement}}

### 🔐 Security
- Security patch updated to **{{YYYY-MM-DD}}**
- {{Change}}

### 🐛 Fixes
- Fixed {{bug}}
- Fixed {{bug}}

### 🧩 Device / Kernel / Vendor
- {{Change}}
- {{Change}}

<details>
<summary><b>📜 Full changelog (click to expand)</b></summary>

```text
{{Paste git log or detailed changelog here}}
```

</details>

---

## 📲 Installation

> [!WARNING]
> Flashing a custom ROM **will wipe your data** on first install. Back up everything first.
> You are solely responsible for what happens to your device.

### Requirements
- ✅ Unlocked bootloader
- ✅ Latest stock firmware ({{FIRMWARE_VERSION}}) flashed on both slots
- ✅ Compatible recovery ({{RECOVERY_NAME}})
- ✅ At least 60% battery

### 🆕 Clean install (first time / coming from another ROM)
1. Download the files above and verify the checksums.
2. Reboot to **bootloader**:
   ```bash
   adb reboot bootloader
   ```
3. Flash required images:
   ```bash
   fastboot flash boot boot.img
   fastboot flash vendor_boot vendor_boot.img
   ```
4. Boot to **recovery** → **Format Data / Factory Reset**.
5. Choose **Apply Update → ADB Sideload** and run:
   ```bash
   adb sideload {{ROM_ZIP_NAME}}.zip
   ```
6. *(Optional)* Flash GApps / extras **before** the first boot.
7. Reboot to system and enjoy. First boot can take up to 10 minutes.

### 🔄 Update (dirty flash from previous {{ROM_NAME}} build)
1. Reboot to recovery.
2. Sideload the new zip.
3. Reboot. No wipe needed.

> [!NOTE]
> If you hit problems after a dirty flash, do a clean install before reporting bugs.

---

## 🐞 Known Issues

- [ ] {{Issue 1}}
- [ ] {{Issue 2}}
- [x] ~~{{Fixed issue from previous build}}~~

Found something new? [Open an issue]({{REPO_URL}}/issues/new) with:
- Device & build version
- Steps to reproduce
- Logs (`adb logcat`, `adb shell dmesg`) if possible

---

## ✅ Verify your download

```bash
# Linux / macOS / Termux
sha256sum {{ROM_ZIP_NAME}}.zip

# Windows (PowerShell)
Get-FileHash {{ROM_ZIP_NAME}}.zip -Algorithm SHA256
```

---

## 🛠️ Build Info

| | |
|:--|:--|
| **Base** | {{LineageOS / AOSP / Evolution X / ...}} |
| **Android** | {{ANDROID_VERSION}} |
| **Kernel** | {{KERNEL_VERSION}} |
| **Security patch** | {{YYYY-MM-DD}} |
| **Build date** | {{YYYY-MM-DD}} |
| **Build type** | {{userdebug / user}} |
| **GApps** | {{Included / Vanilla / MindTheGapps}} |

---

## 🔗 Links

<div align="center">

[![Telegram](https://img.shields.io/badge/Telegram-Support_Group-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)]({{TG_GROUP}})
[![Channel](https://img.shields.io/badge/Telegram-Updates-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)]({{TG_CHANNEL}})
[![Source](https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)]({{ORG_URL}})
[![Donate](https://img.shields.io/badge/Support-Donate-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)]({{DONATE_LINK}})

</div>

---

## 🙏 Credits

Huge thanks to:
- **[LineageOS](https://lineageos.org)** and the AOSP team
- **{{Device tree / kernel maintainers}}**
- **{{Other ROMs you took features from}}**
- All testers and contributors ❤️

---

<div align="center">

**If you like {{ROM_NAME}}, drop a ⭐ on the repo!**

<sub>{{ROM_NAME}} is provided "as is" without warranty of any kind.</sub>

</div>
