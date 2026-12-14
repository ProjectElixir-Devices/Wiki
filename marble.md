<p align="center">
  <img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/banner_device_wiki.svg" alt="Project Elixir v7.0 Installation Guide" width="100%" />
</p>

## Installation Guide — Redmi Note 12 Turbo / Poco F5 (`marble`) シ

> *"Redefine Simplicity with your Android experience on our minimalistic custom ROM — where Material 3 Expressive design meets robust security, performance, and stability."*

<p>
  <a href="https://projectelixiros.com/download"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_download.svg" alt="Download Builds" height="38" /></a>&nbsp;
  <a href="https://github.com/ProjectElixir-Devices/Changelogs/blob/cb/marble.md"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_changelog.svg" alt="Changelog" height="38" /></a>&nbsp;
  <a href="https://projectelixiros.com/documentation"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_docs.svg" alt="Maintainers Code" height="38" /></a>
</p>

> [!CAUTION]
> - Unlocking the bootloader may void your device warranty. Always back up your important data before flashing.
> - Project Elixir is not responsible for damage caused by improper flashing, third-party kernels, or unauthorized mods.

> [!WARNING]
> **Branch Map:** `A12 = v2.0 (snow)` · `A13 = v3.0 (Tiramisu)` · `A14 = v4.0 (UNO)` · `A15 = v5.0 (vany)` · `A16 = v6.0 (bkl)` · **`A17 = v7.0 (cb)`**

> [!TIP]
> - These instructions apply to **Project Elixir v7.0 (Android 17 · Cinnamon Bun)**.
> - **GApps are pre-included** in the ROM zip — do not flash separate GApps.
> - Upgrading from an older Android release requires a **Clean Flash (Format Data)**.

### Step 1: Download Required Files
1. Download the latest Android platform tools for Windows from the link below:
   - **Platform Tools Link (Windows)**: [platform-tools-latest-windows.zip](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)

2. Download the Recovery from the link below:
   - **Recovery Link**: [Tap here to download](https://github.com/Ctapchuk/android_device_xiaomi_marble-OFRP/releases/download/2025-02-15/OFRP-R11.1_7_RECOVERY-Beta-marble.img)

3. Download the Project Elixir ROM for Poco F5 / Redmi Note 12T from a reliable source.
   - **Project Elixir ROM Link**: [DOWNLOAD](https://projectelixiros.com/device/marble/)


### How To Flash Recovery
```
- Download Recovery From link Below
- Open platform Tools Folder in pc/laptop
- Open Command Prompt 
- fastboot flash recovery_ab recoveryimagename.img 
- congrats Recovery is flashed 
- Now reboot to Recovery and follow further steps
```

### Clean Flash
```
- Download the latest build
- Take a backup for safe side
- Boot to Recovery - must use A15 recovery - link below
- Wipe Dalvik/Cache, Metadata, cache, data, FRP, metadata
- Flash the Rom
- Reflash the recovery or You can simply tick on Flash current recovery while flashing
- Format Data
- Reboot to system
```

### Dirty Flashing Steps
```
- Wipe dalvik cache
- Flash the ROM (Update of the same ROM!)
- Flash current recovery (You can tick on flash current recovery)
- Clean cache (Not necessary)
- Reboot to System
```

> [!Important]
> - A15 recovery: [Tap here for link](https://github.com/Ctapchuk/android_device_xiaomi_marble-OFRP/releases/download/2025-02-15/OFRP-R11.1_7_RECOVERY-Beta-marble.img)
> - Flash [This](https://sourceforge.net/projects/marble-builds/files/losksunext/) For kernelSU-Next also check which date to flash according to changelogs

> [!Note] 
> - ROM comes with Gapps inbuilt no need to flash gapps.
> - If you are coming from another rom or non los trees based elixir clean flash is compulsory.
> - Firmware is not required it's shipped with rom now
> - Wait For atleat 1 day for the rom to settle down.

<br>

### Project Links

<p>
  <a href="https://projectelixiros.com"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_website.svg" alt="Official Website" height="38" /></a>&nbsp;
  <a href="https://projectelixiros.com/team"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_team.svg" alt="Meet the Team" height="38" /></a>&nbsp;
  <a href="https://projectelixiros.com/download"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_download.svg" alt="Download Builds" height="38" /></a><br/>
  <a href="https://projectelixiros.com/changelog"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_changelog.svg" alt="Changelog" height="38" /></a>&nbsp;
  <a href="https://t.me/Elixir_Updates"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_updates.svg" alt="Telegram Updates" height="38" /></a>&nbsp;
  <a href="https://t.me/Elixir_Discussion"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_support.svg" alt="Support Group" height="38" /></a>
</p>

### Support Project Elixir

Project Elixir is independently maintained and community-driven. Support ongoing development and server infrastructure:

<p>
  <a href="https://www.patreon.com/ProjectElixir"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_patreon.svg" alt="Patreon Early Access" height="38" /></a>&nbsp;
  <a href="https://projectelixiros.com/donate"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_bmc.svg" alt="Buy Me a Coffee" height="38" /></a>&nbsp;
  <a href="https://projectelixiros.com/donate"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_paypal.svg" alt="PayPal" height="38" /></a>
</p>

UPI ID *(click the copy button on the right to copy directly to clipboard)*

```text
dwarmachine24@oksbi
```

---

<p align="center">
  <img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/footer_copyright.svg" alt="Project Elixir Copyright Banner" width="100%" />
</p>
