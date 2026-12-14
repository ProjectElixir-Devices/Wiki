<p align="center">
  <img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/banners/release_banner_v7_warm_16x9.png" alt="Project Elixir v7.0 Android 17 Cinnamon Bun" />
</p>

<br>

### Introducing Project Elixir v7.0 — Android 17 (Cinnamon Bun · `cb`) シ

> *"Redefine Simplicity with your Android experience on our minimalistic custom ROM — where Material 3 Expressive design meets robust security, performance, and stability."*

### Installation Guide for Redmi Note 11E Pro / 11 Pro 5G / 11 Pro+ 5G / Poco X4 Pro 5G (veux/peux) (`veux`)

> [!CAUTION]
> - Your warranty may be void after unlocking the bootloader.
> - Project Elixir is not responsible for any damage caused by improper flashing, third-party kernels, or mods. Always back up your data before flashing.

> [!WARNING]
> **Branch Reference:** `A12 = v2.0 (snow)` · `A13 = v3.0 (Tiramisu)` · `A14 = v4.0 (UNO)` · `A15 = v5.0 (vany)` · `A16 = v6.0 (bkl)` · **`A17 = v7.0 (cb)`**

> [!TIP]
> **Basic Requirements:**
> - These instructions apply to **Project Elixir v7.0 (Android 17 · Cinnamon Bun)**.
> - Your device must have an **unlocked bootloader** and latest **Android Platform Tools** installed on your PC.
> - Upgrading from Android 12/13/14/15/16 or any other ROM requires a **Clean Flash (Format Data)**.
> - **GApps are pre-included** in the ROM zip.

### Step 1: Download Required Files
1. **Android Platform Tools:** [Download latest Platform Tools](https://developer.android.com/tools/releases/platform-tools)
2. **Project Elixir v7.0 ROM (`veux`):** [Download from projectelixiros.com](https://projectelixiros.com/device/veux)
3. **Device Recovery / Boot Images:** [Project Elixir Downloads](https://projectelixiros.com/download)
4. **Device Changelog:** [Changelogs/veux.md](https://github.com/ProjectElixir-Devices/Changelogs/blob/cb/veux.md)

### Step 2: Clean Flash Instructions
1. Reboot your **Redmi Note 11E Pro / 11 Pro 5G / 11 Pro+ 5G / Poco X4 Pro 5G (veux/peux)** into **Bootloader / Fastboot** or **Custom Recovery**.
2. Wipe **Dalvik / ART Cache, Cache, Data** (or **Factory Reset -> Format Data**).
3. Sideload the ROM zip from PC:
   ```bash
   adb sideload ProjectElixir_7.0_veux-17.0-*.zip
   ```
4. Format Data (type `yes`) if coming from another ROM or older Android version.
5. Reboot to System. First boot typically completes within 5–10 minutes.

### Step 3: Post-Install Notes
- **Play Integrity:** Open **Updater** -> tap **Update Play Integrity**, clear Google Play Store data, and reboot once.
- **Automated Depth Clock:** Disabled by default on fresh install; enable anytime under **Settings -> Essence -> Themes -> Automated Depth Clock**.

---

### Essential Project Elixir Links

- **Official Website:** [projectelixiros.com](https://projectelixiros.com)
- **Official Downloads:** [projectelixiros.com/download](https://projectelixiros.com/download)
- **Full Changelogs:** [projectelixiros.com/changelog](https://projectelixiros.com/changelog)
- **Maintainers Code & Documentation:** [projectelixiros.com/documentation](https://projectelixiros.com/documentation)
- **Apply for Maintainership:** [Maintainer Application Form](https://docs.google.com/forms/d/1eme8i0nXFNpv2fEfbskoANIwLUGy4KcYXssluWv6obE)
- **Telegram Updates Channel:** [@Elixir_Updates](https://t.me/Elixir_Updates)
- **Telegram Community Group:** [@Elixir_Discussion](https://t.me/Elixir_Discussion)
- **Support / Buy Me a Coffee:** [projectelixiros.com/donate](https://projectelixiros.com/donate)

<p align="center">
  <img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/banners/buymeacoffee_cover_4x1_bmc_light.png" alt="Project Elixir Android 17" />
</p>
