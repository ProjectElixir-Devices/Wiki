<p align="center">
  <img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/banner_device_wiki.svg" alt="Project Elixir v7.0 Installation Guide" width="100%" />
</p>

## Installation Guide — OnePlus 12R (`aston`) シ

> *"Redefine Simplicity with your Android experience on our minimalistic custom ROM — where Material 3 Expressive design meets robust security, performance, and stability."*

<p>
  <a href="https://projectelixiros.com/download"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_download.svg" alt="Download Builds" height="38" /></a>&nbsp;
  <a href="https://github.com/ProjectElixir-Devices/Changelogs/blob/cb/aston.md"><img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/svg/btn_changelog.svg" alt="Changelog" height="38" /></a>&nbsp;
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
1. **Android Platform Tools:** [Download latest Platform Tools](https://developer.android.com/tools/releases/platform-tools)
2. **Project Elixir v7.0 ROM (`aston`):** [Download from projectelixiros.com](https://projectelixiros.com/device/aston)
3. **Device Recovery / Boot Images:** [Project Elixir Downloads](https://projectelixiros.com/device/aston)
4. **Device Changelog:** [Changelogs/aston.md](https://github.com/ProjectElixir-Devices/Changelogs/blob/cb/aston.md)

### Step 2: Clean Flash Instructions
1. Ensure your bootloader is unlocked and your **OnePlus 12R** is on the latest stock firmware before flashing.
2. Reboot into **Bootloader / Fastboot** and flash the provided Android 17 recovery/boot images for `aston`, then reboot into **Recovery**.
3. Select **Factory Reset -> Format data / factory reset** (mandatory when coming from stock or an older Android version).
4. Select **Apply Update -> Apply from ADB** and sideload the ROM zip from your PC:
   ```bash
   adb sideload ProjectElixir_7.0_aston-17.0-*.zip
   ```
5. Reboot to System. First boot typically completes within 3–8 minutes.

### Step 3: Post-Install Notes
- **System Health & Updates:** Use **Elixir Updater** for signed OTA updates and system compatibility refreshes.
- **Automated Depth Clock:** Disabled by default on fresh install; enable anytime under **Settings -> Essence -> Themes -> Lockscreen clocks** (Pro).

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
