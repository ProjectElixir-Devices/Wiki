<p align="center">
  <img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/banner_device_wiki.svg" alt="Project Elixir v7.0 Installation Guide" width="100%" />
</p>

## Installation Guide — Redmi K20 Pro / Mi 9T Pro (`raphael`) シ

> *"Redefine Simplicity with your Android experience on our minimalistic custom ROM — where Material 3 Expressive design meets robust security, performance, and stability."*

<p>
  <a href="https://projectelixiros.com/download"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_download.svg" alt="Download Builds" height="38" /></a>&nbsp;
  <a href="https://github.com/ProjectElixir-Devices/Changelogs/blob/cb/raphael.md"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_changelog.svg" alt="Changelog" height="38" /></a>&nbsp;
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
   - **Recovery Link [ For Android 14 ]:** [OFOX Recovery](https://sourceforge.net/projects/project-elixir/files/seventeen/raphael/recovery/)

3. Download the Project Elixir ROM for Redmi K20 Pro/Mi 9T Pro aka Raphael/Raphaelin from a reliable source.
   - **Project Elixir ROM Link**: [DOWNLOAD](https://projectelixiros.com/device/raphael)

### Step 2: Install ADB and Boot into Fastboot Mode
1. Make sure you have ADB (Android Debug Bridge) installed on your computer. 

2. Extract the downloaded platform-tools zip file on your computer.

3. Connect your device to your computer using a USB cable.

4. Open a command prompt (Windows) or terminal (macOS and Linux) on your computer.

5. Navigate to the location where you extracted the platform-tools.

6. Enter the following command to check if your device is connected and detected by ADB:

```
adb devices
```
> [!Important]
> If your device is listed, proceed to the next step. If not, make sure your device is connected properly and that USB debugging is enabled in the developer options.

7. Now, reboot your device into Fastboot Mode using the following command:

```
adb reboot bootloader
```

### Step 3: Flash OFOX Recovery using Fastboot
1. Once your device is in Fastboot Mode, use the following command to check if Fastboot still detects your device:

```
fastboot devices
```

If your device is listed, you are ready to flash the TWRP Recovery.

2. Download the OFOX Recovery ZIP (`.img` file will be in zip) from the link provided in Step 1.

3. Place the downloaded OFOX Recovery image (`.img` file) in the same location as the platform-tools folder on your computer.

4. Now, flash the OFOX Recovery using the following command:

```
fastboot flash recovery recovery_file_name.img
```
> [!Important]
> Replace `recovery_file_name.img` with the actual name of the OFOX Recovery image you downloaded if needed.

5. After flashing the recovery, use the following command to reboot your Recovery:

```
fastboot reboot recovery
```

Your device will reboot with OFOX Recovery installed.

### Step 4: Wipe Data
1. In OFOX Recovery, use the touch screen to navigate.

2. Select "Wipe" from the main menu.

3. Wipe Data and Davlik & cache and then proceed to format data by typing yes. And reboot to recovery again.

### Step 5: Flash Project Elixir ROM

**Retrofit Dynamic Partitions** `(v4.0 and above versions)` - Clean Flash
```
- Download the latest build (Need to clean flash if you are on 4.2 or below)
- Take a backup for safe side (If you are coming from 4.2 or below you need to do a clean flash)
- Flash provided recovery Retrofit Supported Recovery
- Boot to Retrofit Supported Recovery
- Wipe dalvik-cache-sytem-vendor-data (wipe only dalvik-cache-data if coming from other dynamic roms)
- Flash legacy to retrofit dynamic by @raphael_alpha.zip (skip if coming from other dynamic roms)
- Flash latest a11 firmware (If coming from miui or a10 fw based rom)
- Flash Elixir rom
- Flash DFE NEO (if you want to be decrypted or already decrypted)
- Format Data (if your data on ext4 then change it to f2fs instead of format data)
- Reboot to system
- Enjoy
```

**Retrofit Dynamic Partitions** `(v4.0 and above versions)` - Dirty Flash
```
- Boot to Retrofit Supported Recovery
- Wipe only Dalvik/cache
- Flash or sideload the ROM zip
﻿﻿- Note if you want to decryption or already decrypted then only flash DFE NEO
- Reboot System
```
> [!Warning]
> **NOTE: We have Switched Retrofit Dynamic Partitions from v4.0 or above**


**Legacy ROM** `(v3.13 or below versions)` - **Clean Flash**
```
1. Copy the Project Elixir ROM (v3.13 or below) file to Internal storage or use OTG
2. Boot In the recovery that supports Legacy ROM Android 13
3. Wipe dalvik-cache-system-vendor-data
4. Flash latest a11 firmware (If coming from miui or a10 fw based rom)
5. Go to Install and Navigate to the location where you have kept the Project Elixir ROM.
6. Select the ROM file and swipe the slider to confirm the installation.
7. If you want decryption then only Flash DFE (optional)
8. After insatlling successfully reboot to system.
```

**Legacy ROM** `(v3.13 or below versions)` - **Dirty Flash**

Encryption to Encryption :
```
1. Download the Latest Build
2. Boot to Android 13 recovery that support encryption
3. Flash ROM zip
4. Clear Dalvik and Cache in advance wipe
5. Reboot
```

Decryption to Decryption `(Android 13 to Android 13)`
```
1. Download the Latest Build
2. Boot to Android 13 recovery that support decryption
3. Clear Dalvik and Cache in advance wipe
3. Flash ROM zip
4. Flash DFE (Compulsory)
5. Reboot
```

> [!Important]
> **May Required Files:**
> * Retrofit Supported Recovery : [Tap Here for link](https://sourceforge.net/projects/project-elixir/files/seventeen/raphael/recovery/)
> * Android 13 Legacy Recovery (For encrypted user's): [Tap here for link](https://t.me/Al_Arabis_Cloud/104)
> * Android 13 Legacy Recovery (For decrypted user's): [Tap here for link](https://t.me/Al_Arabis_Cloud/107)
> * Legacy2Retrofit.zip : [Tap Here for link](https://t.me/Al_Arabis_Cloud/108)
> * A11 Firmware.zip : [Tap Here for link](https://t.me/ElixerRaphael/7390)
> * DFE.zip (for a13) : [Tap Here for link](https://t.me/Al_Arabis_Cloud/299)
> * DFE NEO.zip (for a14) : [Tap Here for link](https://t.me/Al_Arabis_Cloud/298)


> [!Note] 
> **Notes specific to device build**
> * We have Switched Retrofit Dynamic Partitions from v4.0 or above
> * ROM comes with retrofit dynamic partition and erofs system, and uses fbev2 (casefolding) encryption type.
> * Gapps are already included in zip no need to flash additionally
> * If you are coming from Miui rom/ports or Older AOSP roms = Format Data and flash latest firmware
> * If you are coming from Android 12 or 13 to Android 14 then clean flash is compulsory and format data.
> * If you are encrypted do format Data before flashing build to avoid bugs.
> * If you want to flash with decryption (DFE NEO) then do that your own risk.
> * If you're facing storage permission issues in certain apps/games after clean flash, [Follow this](https://t.me/ElixerRaphael/8707)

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
