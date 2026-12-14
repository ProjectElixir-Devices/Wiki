<p align="center">
  <img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/banner_device_wiki.svg" alt="Project Elixir v7.0 Installation Guide" width="100%" />
</p>

## Installation Guide — Redmi Note 13 Pro 5G / POCO X6 5G (`garnet`) シ

> *"Redefine Simplicity with your Android experience on our minimalistic custom ROM — where Material 3 Expressive design meets robust security, performance, and stability."*

<p>
  <a href="https://projectelixiros.com/download"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_download.svg" alt="Download Builds" height="38" /></a>&nbsp;
  <a href="https://github.com/ProjectElixir-Devices/Changelogs/blob/cb/garnet.md"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_changelog.svg" alt="Changelog" height="38" /></a>&nbsp;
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

2. Download Your Regional Frimware:
   - **Frimware Download Link**: [DOWNLOAD](https://www.xmfirmwareupdater.com/firmware/garnet/)

2. Download the Project Elixir ROM for from a reliable source.
   - **Project Elixir ROM Link**: [DOWNLOAD](https://projectelixiros.com/device/garnet)

3. Download the Recovery from the link below:
   - **Recovery Link [ For Android 17 (Cinnamon Bun) ]:** [Recovery](https://projectelixiros.com/device/garnet)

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

### Step 3: Flash Recovery using Fastboot
1. Once your device is in Fastboot Mode, use the following command to check if Fastboot still detects your device:
```
fastboot devices
```
> [!Note] 
> If your device is listed, you are ready and If you don’t get any output or an error:
> * **On Windows:** Download [latest fastboot driver](https://xdaforums.com/t/official-tool-windows-adb-fastboot-and-drivers-15-seconds-adb-installer-v1-4-3.2588979/) and copy the folder into your desktop, then go again in Device Manager, locate your device, right-click on your device and choose "Update driver", choose "Browse my computer for driver software", then “Browse…” and select the folder you copied in your desktop. Click “ok” and then on “next”.
> * **on Linux or macOS:** If you see no permissions fastboot try running fastboot as root. When the output is empty, check your USB cable and port!

2. download the latest recovery file, named recovery.img (`.img` file will be in zip) from the link provided in Step 1.
3. Place the downloaded  Recovery image (`.img` file) in the same location as the platform-tools folder on your computer.
4. Now, flash the  Recovery using the following command:
```
fastboot flash recovery recovery.img
```
> [!Important]
> Replace `recovery_file_name.img` with the actual name of the  Recovery image you downloaded if needed.
5. After flashing the recovery, use the following command to reboot your Recovery:
```
fastboot reboot recovery
```
6. Your device will reboot with Recovery installed.
> [!Note]
> If your recovery does not show the logo, then you have ccidentally booted into the wrong recovery. Please start at the top of this section!

### Step 5: Flash Frimware
1. Download the Frimware package that you would like to install
2. If you are not in recovery, reboot into recovery: hold `Volume Up + Power`
3. Sideload the `Firmware.zip` package 
> [!CAUTION]
> Do not reboot before you read/followed the rest of the instructions!
4. On the device, select “Apply Update”, then “Apply from ADB” to begin sideload.
5. On the host machine, sideload the package using:
```
adb  sideload <frimware.zip>
```
6. After the package is installed, recovery will inform you that reboot to recovery to flash the Project Elixir Rom

> [!Tip]
> Normally, adb will report `Total xfer: 1.00x`, but in some cases, even if the process succeeds the output will stop at 47% and report `Total xfer: 0.98x` or `adb: failed to read command: Success`. In some cases it will report `adb: failed to read command: No error` or `adb: failed to read command: Undefined error: 0` which is also fine.

### Step 5: Flash Project Elixir ROM
1. Download the Elixir installation package that you would like to install
2. If you are not in recovery, reboot into recovery: hold `Volume Up + Power`
3. Now tap Factory Reset, then Format data / factory reset and continue with the formatting process.
> [!Warning]
> This will remove encryption and **will delete all files stored** in the internal storage, as well as format your cache partition (if you have one).
4. Return to the main menu
5. Sideload the `Elixir.zip` package 
> [!CAUTION]
> Do not reboot before you read/followed the rest of the instructions!
6. On the device, select “Apply Update”, then “Apply from ADB” to begin sideload.
7. On the host machine, sideload the package using:
```
adb -d sideload <filename.zip>
```
8. After the package is installed, recovery will inform you that reboot to recovery is required to install add-ons.
9. In case you want to do that, please select “Yes,” otherwise “No”.

> [!Tip]
> Normally, adb will report `Total xfer: 1.00x`, but in some cases, even if the process succeeds the output will stop at 47% and report `Total xfer: 0.98x` or `adb: failed to read command: Success`. In some cases it will report `adb: failed to read command: No error` or `adb: failed to read command: Undefined error: 0` which is also fine.

10. **All set!**
- Once you have installed everything successfully, you can now reboot your device into the OS for the first time!
- Click the back arrow in the top left of the screen, then “Reboot system now”.

> [!Important]
> **May Required Files:**
> * Android 17 (Cinnamon Bun) Recovery Link : [Tap here for link](https://projectelixiros.com/download)
> * Any Extra File link if required : [Tap Here for link](https://sourceforge.net/projects/project-elixir/files/seventeen)

<br>

> [!Note] 
> **Notes specific to device build**
> * Gapps is already included in zip no need to flash additionally
> * First boot usually takes no longer than 15 minutes, depending on the device. If it takes longer, you may have missed a step.
> * If you are coming from PORTs then you need to Format Data and flash latest firmware [depending on the device]
> * If you are coming from Android 12/13/14/15/16 to Android 17 (Cinnamon Bun) then clean flash is compulsory and format data.
> * If you are encrypted do format Data before flashing build to avoid bugs.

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
