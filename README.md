# DualCFW-NX

Switch cleanly between an online-capable `sysMMC CFW` and an unrestricted offline `emuMMC CFW` on a single Nintendo Switch microSD card—no SD swaps, no kernel or Atmosphère hacks.

![Version](https://img.shields.io/badge/Version-v0.3.7-blue)
![Target](https://img.shields.io/badge/TegraExplorer--Ext-v4.2.2-0078D4)
![Platform](https://img.shields.io/badge/Switch-Hekate_%2B_Atmosph%C3%A8re-E60012)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

## Why DualCFW-NX Exists

Atmosphère always boots from hardcoded paths on your microSD card (`sd:/atmosphere` and `sd:/switch`). If you want both a clean, online-capable **`sysMMC CFW`** (for overlays, performance tuning, and legitimate online play) and an unrestricted offline **`emuMMC CFW`** on the same SD card, sharing those two directories risks leaking signature patches (`sys-patch`), `.nsp` installers, cheats, or risky sysmodules into your online `sysMMC CFW`.

**DualCFW-NX** solves this cleanly before Horizon OS ever starts. Its pre-boot TegraScript (`sd:/startup.te`) swaps FAT32 directory pointers (`_sys` <-> `_emu`) and updates `sd:/bootloader/hekate_ipl.ini` in milliseconds with zero SD wear—so Hekate's Launch menu only ever exposes the currently active CFW environment.

## Table of Contents

- [Ban-Safety Notice](#ban-safety-notice)
- [Interactive Main Menu](#interactive-main-menu)
- [Install](#install)
  - [Prerequisites](#prerequisites)
  - [Step 1: Deploy DualCFW-NX Files](#step-1-deploy-dualcfw-nx-files)
  - [Step 2: Build a Clean sysMMC CFW Base](#step-2-build-a-clean-sysmmc-cfw-base)
  - [Step 3: Install sysMMC CFW Sysmodules, Overlays, and Applet Apps](#step-3-install-sysmmc-cfw-sysmodules-overlays-and-applet-apps)
  - [Step 4: Harden Configuration Files](#step-4-harden-configuration-files)
  - [Step 5: Reboot Hekate and Verify](#step-5-reboot-hekate-and-verify)
- [Updating Firmware & CFW](#updating-firmware--cfw)
- [How It Works](#how-it-works)
  - [SD Card Layout](#sd-card-layout)
  - [Editing hekate_ipl.ini](#editing-hekate_iplini)
  - [TegraExplorer-Ext v4.2.2 vs. TegraExplorer v4.2.0](#tegraexplorer-ext-v422-vs-tegraexplorer-v420)
- [Ban-Safety Architecture](#ban-safety-architecture)
- [Downloads](#downloads)
- [Repository Contents](#repository-contents)
- [Changelog](#changelog)
- [License & Credits](#license--credits)

---

## Ban-Safety Notice

> [!WARNING]
> **No CFW setup can guarantee 0% ban risk when connecting to Nintendo servers.** DualCFW-NX strictly isolates your `sysMMC CFW` from your `emuMMC CFW` so signature patches (`sys-patch`), `.nsp` installers, and cheats never touch `sysMMC CFW`. You remain responsible for what you install and run on your console.  
> See [Ban-Safety Architecture](#ban-safety-architecture) below for the exact safeguards and why cheats and Title-Override are intentionally excluded from `sysMMC CFW`.

---

## Interactive Main Menu

Selecting **`[Switch to sysMMC CFW]`** or **`[Switch to emuMMC CFW]`** from Hekate launches TegraExplorer-Ext, which immediately executes `sd:/startup.te` in a fast, two-press workflow:

### 1. Launch Switcher (`emuMMC CFW` active)

![DualCFW-NX Switcher with emuMMC CFW active](docs/01_emuMMC_CFW.jpg)

- **Instant Visual Distinction:** Active **`emuMMC CFW`** renders in a warm **Sunset-Orange-to-Magenta** vertical gradient, while the menu entries adopt the cool **Ice-Blue** gradient of the target **`sysMMC CFW`**. On launch, **`Activate sysMMC CFW`** is pre-selected.
- **Normal TegraExplorer Access:** Selecting **`Exit to TegraExplorer Menu`** (or pressing **`[B]`**) exits the switcher cleanly into the regular TegraExplorer menu without changing anything.

### 2. Press `[A]` to Switch (`sysMMC CFW` active)

![DualCFW-NX Switcher with sysMMC CFW active](docs/02_sysMMC_CFW.jpg)

- **Pre-Flight Validation & Full Rollback:** Pressing **`[A]`** validates directory parity (`validate_environment()`), rejects ambiguous dual-parked states (`_sys` and `_emu` existing simultaneously), and atomically swaps `/atmosphere`, `/switch`, and `hekate_ipl.ini`. If any I/O error occurs during steps 1–5 (including `hekate_ipl.ini` replacement), `switch_environment()` performs a full rollback.
- **Ready to Boot:** Once swapped, the banner flips to cool **Ice-Cyan-to-Blue** and the cursor automatically jumps to **`Return to Hekate`**.

### 3. Press `[A]` Again to Return to Hekate

![Hekate Launch menu with sysMMC CFW active](docs/03_hekate_launch.jpg)

- **Failsafe Hekate Launch Menu:** A second **`[A]`** press chainloads `sd:/bootloader/update.bin` straight back into Hekate. Only the currently active CFW profile (**`sysMMC CFW`**) is bootable alongside **`sysMMC Semi-Stock`**, **`LineageOS`**, and **`Switch to emuMMC CFW`**—making accidental cross-boots impossible.

---

## Install

### Prerequisites

- **MicroSD Card:** Formatted as **FAT32** *(exFAT is strongly discouraged on Nintendo Switch due to corruption risks)*.
- **Starting State:** Your SD card already has a working **`emuMMC CFW`** setup currently active in `sd:/atmosphere` and `sd:/switch`. This guide builds a fresh, clean **`sysMMC CFW`** alongside it inside `sd:/atmosphere_sys` and `sd:/switch_sys`.
- **Hekate & Payloads:** Hekate installed with `sd:/bootloader/update.bin` present, plus **[TegraExplorer-Ext v4.2.2](https://github.com/sthetix/TegraExplorer-Ext/releases)** *(standard TegraExplorer v4.2.0 also works; see [TegraExplorer-Ext v4.2.2 vs. TegraExplorer v4.2.0](#tegraexplorer-ext-v422-vs-tegraexplorer-v420))*.
- **PC Connection:** Boot your Switch into **Hekate**, open **Tools → USB Tools → SD Card**, and connect it to your PC via USB-C.
- **Backup:** Before making any changes, back up your existing `sd:/atmosphere/`, `sd:/switch/`, and `sd:/bootloader/hekate_ipl.ini` to your PC—just to be safe.

### Step 1: Deploy DualCFW-NX Files

This repository mirrors the Nintendo Switch microSD card layout 1:1. Copy its core bootloader and script files into the matching paths on your SD card:

1. Copy `startup.te` to the SD root:
   - `sd:/startup.te`
2. Copy the Hekate INI templates and boot icons into `sd:/bootloader/`:
   - `sd:/bootloader/hekate_ipl_sys.ini`
   - `sd:/bootloader/hekate_ipl_emu.ini`
   - `sd:/bootloader/res/stock_boot.bmp`
   - `sd:/bootloader/res/sys_cfw_boot.bmp`
   - `sd:/bootloader/res/emu_boot.bmp`
   - `sd:/bootloader/res/icon_android_hue.bmp`
3. Overwrite your active `sd:/bootloader/hekate_ipl.ini` with a copy of **`hekate_ipl_emu.ini`** *(matching your currently active `emuMMC CFW` state)*.
   > **Note on Hekate INI entries:** Both templates include `[sysMMC Semi-Stock]`, `kip1=atmosphere/kips/*` (for optional KIPs), and a `[LineageOS]` boot entry. If you do not use Switchroot Android, you can leave or comment out the `[LineageOS]` block with `;`. To install LineageOS on Switch, see the official [LineageOS Switch Installation Guide](https://wiki.lineageos.org/devices/nx_tab/).
4. Place **[TegraExplorer-Ext v4.2.2](https://github.com/sthetix/TegraExplorer-Ext/releases)** at:
   - `sd:/bootloader/payloads/TegraExplorer.bin`
5. Verify that Hekate's reboot chainload payload exists at:
   - `sd:/bootloader/update.bin`

*(You will copy DualCFW-NX's `SaltySD/exceptions.txt` right after extracting SaltyNX in Step 3 so SaltyNX's default file cannot accidentally overwrite it.)*

### Step 2: Build a Clean sysMMC CFW Base

1. Create two empty directories in the root of your SD card:
   - `sd:/atmosphere_sys`
   - `sd:/switch_sys`
2. Download the latest official **[Atmosphère](https://github.com/Atmosphere-NX/Atmosphere/releases)** `.zip` release.
3. Extract the contents of the archive's `atmosphere/` directory into **`sd:/atmosphere_sys/`** *(so `sd:/atmosphere_sys/package3`, `sd:/atmosphere_sys/hbl.nsp`, `sd:/atmosphere_sys/config_templates/`, etc. are in place)*.
4. Ensure `hbmenu.nro` from the Atmosphère release is present at `sd:/hbmenu.nro`.

### Step 3: Install sysMMC CFW Sysmodules, Overlays, and Applet Apps

> [!IMPORTANT]
> **Extraction Rule:** Most homebrew `.zip` releases contain `atmosphere/...` and `switch/...` folders. Extract every `atmosphere/...` path into **`sd:/atmosphere_sys/...`** and every `switch/...` path into **`sd:/switch_sys/...`** *(while `emuMMC CFW` is currently active)*. Shared directories (`SaltySD/`, `config/`, `emuiibo/`) go straight to the SD root (`sd:/`).

#### Sysmodules & Overlays

Download the latest releases from the centralized [Downloads](#downloads) section below. The core stack equips your clean `sysMMC CFW` with an in-game overlay menu (**Ultrahand**), performance and frame-rate tuning (**sys-clk**, **SaltyNX**, **FPSLocker**, **ReverseNX-RT**, **Status Monitor**), display/audio/battery utilities (**Fizeau**, **MasterVolume**, **ChargeCap**), background FTP (**sys-ftpd**), and virtual Amiibo (**emuiibo**)—without signature patches or cheat modules.

| Tool                                                       | Target Paths (`_sys` & Shared)                                                                                                                                                      |
| ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **nx-ovlloader** *(Ultrahand fork — required host loader)* | `sd:/atmosphere_sys/contents/420000000007E51A/`, `sd:/atmosphere_sys/contents/420000000007E51B/`                                                                                    |
| **Ultrahand Overlay** *(overlay menu UI)*                  | `sd:/switch_sys/.overlays/ovlmenu.ovl` *(Tip: `sdout.zip` bundles both `nx-ovlloader` and `ovlmenu.ovl` + `sd:/config/ultrahand/`)*                                                 |
| **ovlSysmodules** *(runtime toggler)*                      | `sd:/switch_sys/.overlays/ovlSysmodules.ovl`                                                                                                                                        |
| **SaltyNX** *(core)*                                       | `sd:/atmosphere_sys/contents/0000000000534C56/`, `sd:/atmosphere_sys/exefs_patches/SaltyNX_Fixes/`, `sd:/SaltySD/`                                                                  |
| **FPSLocker**                                              | `sd:/switch_sys/.overlays/FPSLocker.ovl`                                                                                                                                            |
| **ReverseNX-RT**                                           | `sd:/switch_sys/.overlays/ReverseNX-RT-ovl.ovl`                                                                                                                                     |
| **sys-clk** *(clock & fan profiles)*                       | `sd:/atmosphere_sys/contents/00FF0000636C6BFF/`, `sd:/switch_sys/.overlays/sys-clk-overlay.ovl`, `sd:/config/sys-clk/`                                                              |
| **Status Monitor Overlay**                                 | `sd:/switch_sys/.overlays/Status-Monitor-Overlay.ovl`                                                                                                                               |
| **Fizeau** *(screen color profiles)*                       | `sd:/atmosphere_sys/contents/0100000000000F12/`, `sd:/atmosphere_sys/exefs_patches/nvnflinger_cmu/`, `sd:/switch_sys/.overlays/Fizeau.ovl`, `sd:/config/Fizeau/`                    |
| **MasterVolume** *(audio boost)*                           | `sd:/atmosphere_sys/exefs_patches/audio_mastervolume/`, `sd:/switch_sys/.overlays/MasterVolume.ovl`                                                                                 |
| **ChargeCap** *(battery charge limiter)*                   | `sd:/atmosphere_sys/contents/42000000000000C0/`, `sd:/switch_sys/.overlays/ChargeCap.ovl`                                                                                           |
| **sys-ftpd** *(background FTP)*                            | `sd:/atmosphere_sys/contents/420000000000000E/`, `sd:/config/sys-ftpd/`                                                                                                             |
| **emuiibo** *(virtual Amiibo)*                             | From `SdOut/`: `sd:/atmosphere_sys/contents/0100000000000352/`, `sd:/switch_sys/.overlays/emuiibo.ovl`, `sd:/emuiibo/` *(download/manage Amiibos via `amiigo.nro` in `emuMMC CFW`)* |

> [!IMPORTANT]
> **Apply DualCFW-NX's SaltyNX Exceptions:** After extracting SaltyNX, copy **`SaltySD/exceptions.txt`** from this repository to **`sd:/SaltySD/exceptions.txt`**, overwriting SaltyNX's default file so all Nintendo first-party online titles are excluded from injection.  
> **Keep `sd:/switch_sys/` Minimal:** Skip any optional companion `.nro` apps bundled in the archives above (such as `Ultrahand-Reload.nro`, `sys-clk-manager.nro`, or `Fizeau.nro`)—everything is controlled through overlays, leaving only `JKSV` and `NX-Activity-Log` inside `sd:/switch_sys/`.

#### Applet-Mode Homebrew Utilities (`sd:/switch_sys/`)

Both utilities below run cleanly in **Applet Mode** via the Album—no Title-Override required (links in [Downloads](#downloads)):

- **JKSV** *(save manager)* → `sd:/switch_sys/JKSV/JKSV.nro`
- **NX-Activity-Log** *(playtime stats)* → `sd:/switch_sys/NX-Activity-Log/NX-Activity-Log.nro`

Do **not** install `.nsp` installers (`DBI`, `Tinfoil`, `Sphaira`) or cheat tools (`EdiZon`, `Breeze`) inside `sd:/switch_sys/`.

### Step 4: Harden Configuration Files

1. **Edit `sd:/exosphere.ini`:**  
   `exosphere.ini` is intentionally not bundled in this repository so you do not overwrite future Atmosphère defaults. Open your existing `sd:/exosphere.ini` (or create it in the SD root) and verify `blank_prodinfo_sysmmc=0` and `blank_prodinfo_emummc=1`:
   ```ini
   [exosphere]
   debugmode=1
   debugmode_user=0
   disable_user_exception_handlers=0
   enable_user_pmu_access=0
   blank_prodinfo_sysmmc=0
   blank_prodinfo_emummc=1
   allow_writing_to_cal_sysmmc=0
   log_port=0
   log_baud_rate=115200
   log_inverted=0
   ```
2. **Disable Title-Override (`sd:/atmosphere_sys/config/override_config.ini`):**  
   Copy `override_config.ini` from `sd:/atmosphere_sys/config_templates/` into `sd:/atmosphere_sys/config/` and set `override_any_app=false` under `[hbl_config]`:
   ```ini
   [hbl_config]
   override_any_app=false
   ```
   *(Atmosphère's built-in Album default—tapping Album opens the Homebrew Menu in Applet Mode, holding `R` opens the regular Album—remains active automatically without setting `override_key_0`.)*
3. **Keep Hosts Clean (`sd:/atmosphere_sys/hosts/`):**  
   Ensure there is **no** `sysmmc.txt` or custom `default.txt` blocking general Nintendo domains (`*nintendo.com` / `*nintendo.net`). Leaving `sd:/atmosphere_sys/hosts/` empty lets Atmosphère automatically create its built-in telemetry-only `default.txt` on first boot (see [DNS.mitm & Hosts](#5-dnsmitm--hosts-atmospherehosts) below for details).

### Step 5: Reboot Hekate and Verify

1. Verify that your SD root contains these exact entries:
   - `sd:/atmosphere` *(active `emuMMC CFW`)*
   - `sd:/atmosphere_sys` *(parked `sysMMC CFW`)*
   - `sd:/switch` *(active `emuMMC CFW`)*
   - `sd:/switch_sys` *(parked `sysMMC CFW`)*
   - `sd:/startup.te`
2. Safely eject USB in Hekate, return to the Hekate Home screen, and select **Reboot → Normal** *(on modchipped **Mariko** / **Erista** consoles)* or re-inject Hekate *(on unpatched **Erista** RCM consoles without AutoRCM)*. Simply mounting and unmounting the SD card via USB Tools does **not** reload `sd:/bootloader/hekate_ipl.ini` in memory.
3. Open **Launch** and select **`[Switch to sysMMC CFW]`**.
4. The switcher launches displaying the **`emuMMC CFW`** banner with **`Activate sysMMC CFW`** pre-selected. Press **`[A]`**.
5. The banner flips to **`sysMMC CFW`** (Ice-Blue) and the cursor moves to **`Return to Hekate`**. Press **`[A]`** again to chainload back into Hekate—your Launch menu now displays **`[sysMMC CFW]`** and **`[Switch to emuMMC CFW]`**.

---

## Updating Firmware & CFW

##### New Firmware released by Nintendo. What to do now?

> [!IMPORTANT]
> **Golden Rule for DualCFW-NX:** Always update **Hekate** and **both Atmosphère profiles** (`sd:/atmosphere/` and `sd:/atmosphere_sys/`) **before** updating Horizon OS firmware.

### Starting State: Switch to `emuMMC CFW` First

Before starting, make sure **`emuMMC CFW` is currently active** (if not, switch to it via DualCFW-NX first). This keeps every folder path below unambiguous:
- **`sd:/atmosphere/`** & **`sd:/switch/`** = **`emuMMC CFW`** *(active)*
- **`sd:/atmosphere_sys/`** & **`sd:/switch_sys/`** = **`sysMMC CFW`** *(parked)*

### Step 1: Download Updated Releases on PC

Download the latest Horizon OS–compatible releases from the [Downloads](#downloads) section below:
- **Required:** Hekate & Nyx, Atmosphère
- **Strongly recommended:** SaltyNX, sys-clk, nx-ovlloader, Ultrahand Overlay
- **Check for firmware updates:** Fizeau, MasterVolume, FPSLocker, ReverseNX-RT, Status Monitor Overlay, ovlSysmodules, ChargeCap, sys-ftpd, emuiibo
- **Optional (`emuMMC CFW` only):** NXThemesInstaller *(if you use custom themes)*

### Step 2: Connect the microSD Card to Your PC

Choose either method (and optionally back up `sd:/atmosphere/`, `sd:/atmosphere_sys/`, `sd:/switch/`, `sd:/switch_sys/`, and `sd:/bootloader/` first):
- **Hekate USB:** Boot into Hekate, open **Tools → USB Tools → SD Card**, and connect via USB-C.
- **USB 3.0 SD Card Reader *(recommended for large updates & backups)*:** Power off the Switch, remove the microSD card, and insert it into a USB 3.0 card reader on your PC—dramatically faster than USB 2.0, especially when taking backups.

### Step 3: Remove Custom Themes (`emuMMC CFW` Only)

If you use a custom Home Menu theme inside `emuMMC CFW`, remove it before updating Horizon OS to prevent a boot crash *(no custom themes should exist in `sd:/atmosphere_sys/` / `sysMMC CFW`)*:
- **Option A (via app, before mounting the SD card):** Open **NXThemesInstaller** inside `emuMMC CFW` and uninstall your custom theme.
- **Option B (via PC / USB or SD card reader):** Delete `sd:/atmosphere/contents/0100000000001000/` *(your active `emuMMC CFW` folder)*.

### Step 4: Update Hekate (Applies to Both Profiles)

1. Extract the `bootloader/` folder from the Hekate `.zip` to your SD root (`sd:/`) and overwrite existing files. Your `hekate_ipl*.ini` templates, icons (`bootloader/res/`), and `TegraExplorer.bin` remain intact, while `sd:/bootloader/update.bin` is updated automatically.
2. *(Optional)* Copy the new `hekate_ctcaer_*.bin` to `sd:/payload.bin` if your modchip or RCM loader boots from `sd:/payload.bin` (and update `fusee.bin` in `sd:/bootloader/payloads/` if used).

*(See [Editing `hekate_ipl.ini`](#editing-hekate_iplini) below before modifying any Hekate boot entries.)*

### Step 5: Update Atmosphère in Both Profiles

1. Copy the new `hbmenu.nro` to `sd:/hbmenu.nro`.
2. Copy the contents of the `atmosphere/` folder from the Atmosphère `.zip` **twice** (merge & overwrite):
   - Into **`sd:/atmosphere/`** *(`emuMMC CFW`)*
   - Into **`sd:/atmosphere_sys/`** *(`sysMMC CFW`)*
3. Copy Atmosphère's built-in utilities (`switch/daybreak.nro`, `switch/haze.nro`, and `switch/reboot_to_payload.nro`) into **`sd:/switch/`** *(`emuMMC CFW` only—leave them out of `sd:/switch_sys/` to keep `sysMMC CFW` minimal)*.

### Step 6: Update Sysmodules, Overlays, and Shared Folders

Update each component across **both** profiles (`sd:/atmosphere/` + `sd:/atmosphere_sys/`, and `sd:/switch/.overlays/` + `sd:/switch_sys/.overlays/`). Companion `.nro` apps (`Ultrahand-Reload.nro`, `sys-clk-manager.nro`, `Fizeau.nro`) may be copied into **`sd:/switch/`** (`emuMMC CFW`) if you use them there, but should be **omitted from `sd:/switch_sys/`** to keep `sysMMC CFW` minimal.

- **nx-ovlloader** & **Ultrahand Overlay:** Copy `atmosphere/contents/420000000007E51A/` and `420000000007E51B/` into both `atmosphere` folders, and `ovlmenu.ovl` into both `.overlays` folders *(or extract `sdout.zip` accordingly + `sd:/config/ultrahand/`)*. Optionally copy `switch/Ultrahand-Reload/` to `sd:/switch/` only (`emuMMC CFW`). Both `nx-ovlloader` (host loader) and `ovlmenu.ovl` (overlay UI) are required together.
- **ovlSysmodules:** Copy `ovlSysmodules.ovl` into both `.overlays` folders.
- **SaltyNX:** Copy `atmosphere/contents/0000000000534C56/` and `atmosphere/exefs_patches/SaltyNX_Fixes/` into both `atmosphere` folders. Copy the entire `SaltySD/` folder to `sd:/SaltySD/` **WITHOUT `exceptions.txt`** so DualCFW-NX's online blacklist stays intact.
- **FPSLocker** & **ReverseNX-RT:** Copy `FPSLocker.ovl` and `ReverseNX-RT-ovl.ovl` into both `.overlays` folders.
- **sys-clk:** Copy `atmosphere/contents/00FF0000636C6BFF/` into both `atmosphere` folders, `sys-clk-overlay.ovl` into both `.overlays` folders, `config/sys-clk/` into `sd:/config/sys-clk/`, and optionally `switch/sys-clk-manager.nro` into `sd:/switch/` only (`emuMMC CFW`).
- **Status Monitor Overlay:** Copy `Status-Monitor-Overlay.ovl` into both `.overlays` folders.
- **Fizeau:** Copy `atmosphere/contents/0100000000000F12/` and `atmosphere/exefs_patches/nvnflinger_cmu/` into both `atmosphere` folders, `Fizeau.ovl` into both `.overlays` folders, `config/Fizeau/` into `sd:/config/Fizeau/`, and optionally `switch/Fizeau/Fizeau.nro` into `sd:/switch/Fizeau/` only (`emuMMC CFW`).
- **MasterVolume:** Copy `atmosphere/exefs_patches/audio_mastervolume/` into both `atmosphere` folders and `MasterVolume.ovl` into both `.overlays` folders.
- **ChargeCap:** Copy `atmosphere/contents/42000000000000C0/` into both `atmosphere` folders and `ChargeCap.ovl` into both `.overlays` folders.
- **sys-ftpd:** Copy `atmosphere/contents/420000000000000E/` into both `atmosphere` folders and `config/sys-ftpd/` into `sd:/config/sys-ftpd/`.
- **emuiibo:** From `SdOut/`, copy `atmosphere/contents/0100000000000352/` into both `atmosphere` folders, `emuiibo.ovl` into both `.overlays` folders, and `emuiibo/` into `sd:/emuiibo/`.
- **NXThemesInstaller *(optional, `emuMMC CFW` only)*:** Copy `NXThemesInstaller.nro` into `sd:/switch/`.

> [!CAUTION]
> **Verify `sd:/SaltySD/exceptions.txt` before ejecting!** Open `sd:/SaltySD/exceptions.txt` on your PC and confirm that it still contains the full list of Nintendo first-party online titles (`X0100...`)—**not** just the short default YouTube entry from SaltyNX's `.zip`. If it was overwritten, re-copy `SaltySD/exceptions.txt` from DualCFW-NX immediately before booting `sysMMC CFW` online.

### Step 7: Reboot into Hekate

- **If using Hekate USB:** Safely eject on PC, return to the Hekate Home screen, and select **Reboot → Normal** *(on modchipped Mariko / Erista consoles)* or re-inject Hekate *(on unpatched Erista RCM consoles without AutoRCM)*.
- **If using an SD card reader:** Safely eject on PC, reinsert the microSD card into your Switch, and boot into Hekate.
- Verify the updated Hekate version in the top-left corner.

### Step 8: Update `sysMMC` Firmware (Official)

1. Boot **`[sysMMC Semi-Stock]`** in Hekate *(available directly even while `emuMMC CFW` is active; **Reboot → OFW** also works)*.
2. Run the official update via **System Settings → System → System Update**.
3. After the console reboots back into Hekate, launch **`[Switch to sysMMC CFW]`** (DualCFW-NX), activate **`sysMMC CFW`**, and select **`Return to Hekate`**.
4. Boot **`[sysMMC CFW]`** and confirm the new firmware and Atmosphère version (`... | AMS ... | S`) under **System Settings → System**.

### Step 9: Update `emuMMC` Firmware (Offline via Daybreak)

1. Reboot back into Hekate, launch **`[Switch to emuMMC CFW]`** (DualCFW-NX), and select **`Exit to TegraExplorer Menu`**.
2. Open **`Browse SD`**, navigate to your scripts folder (e.g., `sd:/bootloader/payloads/scripts/` or `sd:/tegraexplorer/scripts/`), and run **`FirmwareDump.te`** (`Dump sysmmc`) to dump the updated firmware to `sd:/tegraexplorer/Firmware/`.
   > **Note:** Dumping and decrypting ~200+ NCA files on the Switch's BPMP processor can take **2–5 minutes** (longer on slower SD cards). This is normal—wait until it finishes.
3. From TegraExplorer, reboot back into Hekate (`Reboot to Hekate` / launch `sd:/bootloader/update.bin`).
4. Launch DualCFW-NX, activate **`emuMMC CFW`**, select **`Return to Hekate`**, and boot **`[emuMMC CFW]`**.
5. Open the Homebrew Menu (Album) and launch **Daybreak**:
   - **Install** → select `sd:/tegraexplorer/Firmware/` → **Continue** → **Preserve settings** → **Install (FAT32 + exFAT)** → **Continue** → **Reboot**.
6. Confirm the new firmware and Atmosphère version (`... | AMS ... | E`) under **System Settings → System**.

### Step 10: Clean Up & Verify

1. Delete the temporary firmware dump (`sd:/tegraexplorer/Firmware/`) to reclaim SD space.
2. Switch back and forth between `sysMMC CFW` and `emuMMC CFW` with DualCFW-NX to confirm both `sysMMC CFW` and `emuMMC CFW` boot cleanly. *(If a sysmodule crashes with a Program ID on boot, check whether that sysmodule has a newer release for the updated firmware.)*

---

## How It Works

### SD Card Layout

Only the two profile-specific directories (`sd:/atmosphere` and `sd:/switch`) plus `sd:/bootloader/hekate_ipl.ini` are swapped. Shared directories (`sd:/config`, `sd:/SaltySD`, and `sd:/emuiibo`) remain in the SD root so common settings do not have to be duplicated—unused sysmodule configs in `sd:/config` are never loaded if their sysmodule is absent from `sd:/atmosphere/contents/`, while overlays inside `sd:/switch/.overlays/` are automatically isolated per profile.

```text
sd:/
├── startup.te                      # DualCFW-NX switcher (auto-run by TegraExplorer)
├── exosphere.ini                   # Shared: PRODINFO blanking per MMC (user-edited)
├── hbmenu.nro                      # Shared: Homebrew Menu binary
├── atmosphere/                     # ACTIVE profile (swapped with _sys or _emu)
├── atmosphere_sys/ (or _emu/)      # PARKED profile (never both simultaneously)
├── switch/                         # ACTIVE homebrew & .overlays (swapped with _sys
│                                   # or _emu)
├── switch_sys/ (or _emu/)          # PARKED homebrew & .overlays
├── config/                         # Shared tool configs (sys-clk, Ultrahand,
│                                   # Fizeau, sys-ftpd)
├── emuiibo/                        # Shared virtual Amiibo data & overlay languages
├── SaltySD/
│   └── exceptions.txt              # Global SaltyNX online-game blacklist
└── bootloader/
    ├── hekate_ipl.ini              # Active Hekate menu (overwritten on each switch)
    ├── hekate_ipl_sys.ini          # Template used when sysMMC CFW is active
    ├── hekate_ipl_emu.ini          # Template used when emuMMC CFW is active
    ├── update.bin                  # Hekate chainload payload for reboot
    ├── payloads/
    │   └── TegraExplorer.bin       # TegraExplorer-Ext v4.2.2 (or TegraExplorer v4.2.0)
    └── res/
        ├── stock_boot.bmp          # Hekate icon: sysMMC Semi-Stock
        ├── sys_cfw_boot.bmp        # Hekate icon: sysMMC CFW
        ├── emu_boot.bmp            # Hekate icon: emuMMC CFW
        └── icon_android_hue.bmp    # Hekate icon: LineageOS (optional)
```

### Editing `hekate_ipl.ini`

Always apply permanent changes to **`sd:/bootloader/hekate_ipl_sys.ini`** and **`sd:/bootloader/hekate_ipl_emu.ini`**—never only to `sd:/bootloader/hekate_ipl.ini`, because `startup.te` overwrites `hekate_ipl.ini` on every profile switch. *(For updating Horizon OS, Atmosphère, and Hekate, see [Updating Firmware & CFW](#updating-firmware--cfw).)*

### TegraExplorer-Ext v4.2.2 vs. TegraExplorer v4.2.0

- **[TegraExplorer-Ext v4.2.2](https://github.com/sthetix/TegraExplorer-Ext/releases)** *(recommended):* Launches `sd:/startup.te` immediately with no extra prompts.
- **[TegraExplorer v4.2.0](https://github.com/suchmememanyskill/TegraExplorer/releases)** *(also supported):* Works properly as well, but due to its different startup key-handling mechanism it pauses before running `sd:/startup.te` and requires one extra button press (`[A]`) to dismiss the prompt—which is why `v4.2.2` is recommended.

---

## Ban-Safety Architecture

### 1. No `sys-patch` and No `.nsp` Installers in `sysMMC CFW`

`sys-patch` (`420000000000000B`) patches Horizon OS signature/ticket checks (`fs`, `es`, `ldr`, `ncm`) to run unsigned `.nsp`/`.xci` titles and forwarders. Atmosphère runs `.nro` homebrew and `.ovl` overlays natively without signature patches. Keep `sys-patch` and `.nsp` installers (`DBI`, `Tinfoil`, `Sphaira`) strictly inside `emuMMC CFW`.

### 2. No Cheats in `sysMMC CFW`

Do **not** install cheat tools (`EdiZon`, `Breeze`) or place cheat files inside `sd:/atmosphere_sys/contents/<TitleID>/cheats/`. The mere presence of cheat files under `atmosphere/contents/<TitleID>/cheats/` causes Atmosphère's cheat module (`dmnt:cht`) to hook the game process, and master cheat blocks enclosed in curly braces `{...}` are activated **automatically** on launch—even if `dmnt_cheats_enabled_by_default = u8!0x0` is set in `system_settings.ini`. In first-party Nintendo online titles such as *Mario Kart 8 Deluxe* or *Splatoon 3*, that alone can trigger an automatic ban. DualCFW-NX therefore keeps `sysMMC CFW` completely free of cheats.

### 3. Title-Override Disabled (Applet Mode Only)

Setting `override_any_app=false` in `sd:/atmosphere_sys/config/override_config.ini` prevents hijacking legitimate games to launch the Homebrew Menu. The clean `sysMMC CFW` utilities (`JKSV` and `NX-Activity-Log`) only require **Applet Mode** via the Album.

### 4. Serial Number Blanking (`sd:/exosphere.ini`)

- **`blank_prodinfo_sysmmc=0`** keeps your genuine serial number intact in `sysMMC` for Nintendo Switch Online (NSO), eShop, and Cloud Saves.
- **`blank_prodinfo_emummc=1`** blanks PRODINFO in `emuMMC` as a failsafe against accidental online exposure.

### 5. DNS.mitm & Hosts (`atmosphere/hosts/`)

Per [Atmosphère's official `dns_mitm` documentation](https://github.com/Atmosphere-NX/Atmosphere/blob/master/docs/features/dns_mitm.md), Atmosphère automatically creates `/atmosphere/hosts/default.txt` if missing and prepends its built-in telemetry redirections by default:

```text
# Nintendo telemetry servers
127.0.0.1 receive-%.dg.srv.nintendo.net receive-%.er.srv.nintendo.net
```

- **In `sysMMC CFW`:** Keep Atmosphère's auto-generated `default.txt` intact. It blocks only crash/diagnostic telemetry servers while leaving NSO, eShop, and matchmaking untouched. Do **not** add full Nintendo domain blocks (`*nintendo.com`, `*nintendo.net`).
- **In `emuMMC CFW`:** Use `emummc.txt` inside your `emuMMC` `hosts/` directory to block **all** Nintendo servers completely.

### 6. SaltyNX Online Exceptions (`sd:/SaltySD/exceptions.txt`)

SaltyNX (`0000000000534C56`) injects into games at launch for **FPSLocker** and **ReverseNX-RT**. The included [SaltySD/exceptions.txt](SaltySD/exceptions.txt) uses the `X<TitleID>` prefix to disable SaltyNX injection completely for major Nintendo first-party online titles (*Mario Kart 8 Deluxe*, *Super Smash Bros. Ultimate*, *Splatoon 2/3*, *Animal Crossing: New Horizons*, *Pokémon*, *Super Mario Maker 2*, *Mario Party*, *Switch Sports*, etc.), along with the standard YouTube infinite-loop workaround.

### 7. Virtual Amiibo (`emuiibo`)

`emuiibo` emulates Amiibo figures at the NFC system service level without injecting into or modifying game code, making it invisible to games and safe to leave loaded by default in `sysMMC CFW`. Because `sd:/emuiibo/` is shared between both profiles, keep downloading and managing virtual Amiibos (e.g., via `amiigo.nro`) inside **`emuMMC CFW`** so `sysMMC CFW` contains only the absolute minimum `.nro` apps.

---

## Downloads

All official third-party releases referenced in [Install](#install) and [Updating Firmware & CFW](#updating-firmware--cfw) in one place:

### Bootloader, CFW & Payloads

| Tool                                         | Official Releases                                                                              |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **Hekate & Nyx**                             | [CTCaer/hekate](https://github.com/CTCaer/hekate/releases)                                     |
| **Atmosphère**                               | [Atmosphere-NX/Atmosphere](https://github.com/Atmosphere-NX/Atmosphere/releases)               |
| **TegraExplorer-Ext v4.2.2** *(recommended)* | [sthetix/TegraExplorer-Ext](https://github.com/sthetix/TegraExplorer-Ext/releases)             |
| **TegraExplorer v4.2.0** *(upstream)*        | [suchmememanyskill/TegraExplorer](https://github.com/suchmememanyskill/TegraExplorer/releases) |

### Sysmodules, Overlays & Applet Utilities

| Tool                       | Purpose                                                           | Official Releases                                                                                    |
| -------------------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **nx-ovlloader**           | Overlay host loader *(Ultrahand fork — required with Ultrahand)*  | [ppkantorski/nx-ovlloader](https://github.com/ppkantorski/nx-ovlloader/releases)                     |
| **Ultrahand Overlay**      | In-game overlay menu *(note: `sdout.zip` bundles `nx-ovlloader`)* | [ppkantorski/Ultrahand-Overlay](https://github.com/ppkantorski/Ultrahand-Overlay/releases)           |
| **ovlSysmodules**          | Runtime sysmodule toggler overlay                                 | [WerWolv/ovl-sysmodules](https://github.com/WerWolv/ovl-sysmodules/releases)                         |
| **SaltyNX**                | Core plugin framework for FPSLocker & ReverseNX-RT                | [masagrator/SaltyNX](https://github.com/masagrator/SaltyNX/releases)                                 |
| **FPSLocker**              | Frame-rate target & patch overlay                                 | [masagrator/FPSLocker](https://github.com/masagrator/FPSLocker/releases)                             |
| **ReverseNX-RT**           | Real-time handheld/docked mode toggle overlay                     | [masagrator/ReverseNX-RT](https://github.com/masagrator/ReverseNX-RT/releases)                       |
| **sys-clk**                | CPU/GPU/MEM clock & fan profile sysmodule + overlay               | [retronx-team/sys-clk](https://github.com/retronx-team/sys-clk/releases)                             |
| **Status Monitor Overlay** | Live hardware telemetry overlay                                   | [ppkantorski/Status-Monitor-Overlay](https://github.com/ppkantorski/Status-Monitor-Overlay/releases) |
| **Fizeau**                 | Screen color profile sysmodule + overlay                          | [averne/Fizeau](https://github.com/averne/Fizeau/releases)                                           |
| **MasterVolume**           | System-wide audio volume boost IPS patch + overlay                | [averne/MasterVolume](https://github.com/averne/MasterVolume/releases)                               |
| **ChargeCap**              | Battery charge limiter sysmodule + overlay                        | [aoihera/ChargeCap](https://github.com/aoihera/ChargeCap/releases)                                   |
| **sys-ftpd**               | Background FTP server sysmodule                                   | [Sven-Dawitz/sys-ftpd](https://github.com/Sven-Dawitz/sys-ftpd/releases)                             |
| **emuiibo**                | Virtual Amiibo NFC emulation sysmodule + overlay                  | [XorTroll/emuiibo](https://github.com/XorTroll/emuiibo/releases)                                     |
| **JKSV**                   | Applet-mode save manager                                          | [J-D-K/JKSV](https://github.com/J-D-K/JKSV/releases)                                                 |
| **NX-Activity-Log**        | Applet-mode playtime statistics                                   | [aoihera/NX-Activity-Log](https://github.com/aoihera/NX-Activity-Log/releases)                       |
| **NXThemesInstaller**      | Custom Home Menu theme manager *(optional, `emuMMC CFW` only)*    | [exelix11/SwitchThemeInjector](https://github.com/exelix11/SwitchThemeInjector/releases)             |

---

## Repository Contents

Files being part of Sven-Dawitz/DualCFW-NX:

| Path                                                           | Description                                                                                                   |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| [startup.te](startup.te)                                       | TegraScript v3 pre-boot environment switcher                                                                  |
| [bootloader/hekate_ipl_sys.ini](bootloader/hekate_ipl_sys.ini) | Hekate Launch config for active `sysMMC CFW` (`sysMMC Semi-Stock`, `sysMMC CFW`, `LineageOS`, switch trigger) |
| [bootloader/hekate_ipl_emu.ini](bootloader/hekate_ipl_emu.ini) | Hekate Launch config for active `emuMMC CFW` (`sysMMC Semi-Stock`, `emuMMC CFW`, `LineageOS`, switch trigger) |
| `bootloader/res/*.bmp`                                         | Hekate boot icons (`stock_boot.bmp`, `sys_cfw_boot.bmp`, `emu_boot.bmp`, `icon_android_hue.bmp`)              |
| [SaltySD/exceptions.txt](SaltySD/exceptions.txt)               | SaltyNX injection blacklist for Nintendo first-party online titles & YouTube fix                              |
| `docs/*.jpg`                                                   | README screenshots *(documentation only—do not copy to SD card)*                                              |
| [LICENSE](LICENSE)                                             | MIT License                                                                                                   |

---

## Changelog

### v0.3.7 (2026-12-20)

- README.md: added:
  - what if Nintendo releases new firmware
    - under "[Updating Firmware & CFW](#updating-firmware--cfw)" Section
- Bumped `startup.te` version string to `v0.3.7`.

### v0.3.6 (2026-12-02)
- Added comprehensive `README.md` covering installation, clean `sysMMC CFW` setup, ban-safety architecture, SD card layout, update guidance, and full changelog.
- Added real hardware screenshots of both switcher states and the Hekate Launch menu under `docs/`.
- Bumped `startup.te` version string to `v0.3.6`.

### v0.3.5 (2026-11-25)
- Restructured the repository to mirror the Switch microSD card layout 1:1 (`bootloader/hekate_ipl_sys.ini`, `bootloader/hekate_ipl_emu.ini`).
- Bundled all four referenced Hekate `.bmp` boot icons under `bootloader/res/`.
- Updated the `[LineageOS]` icon path in both Hekate INIs to `bootloader/res/icon_android_hue.bmp`.

### v0.3.4 (2026-11-24)
- Mapped menu index `0` to `Exit to TegraExplorer Menu` so pressing `[B]` never accidentally triggers a profile swap.
- Extracted `update_globals()` so both `validate_environment()` and `throw_fatal()` display a live filesystem state snapshot.
- Deduplicated `switch_environment()` and added full rollback support on Step 5 (`hekate_ipl.ini` copy failure).
- Fixed a TegraScript v3 array-literal parser bug (`unsolvedArrayClass.c`) by passing pure literal arrays inline to `menu()`.
- Aligned UI frames and right-aligned author credit to 69 characters (accounting for TegraScript `println()` auto-spacing), added target-profile menu color gradients, and calmed the `throw_fatal()` error palette.
- Added MIT `LICENSE`.

### v0.3.3 (2026-11-20)
- Finalized the interactive main menu layout and color polish.

### v0.3.2 (2026-11-20)
- Refined main menu colors and visual styling.

### v0.3.1 (2026-11-20)
- Iterative layout and usability improvements to the interactive main menu.

### v0.3.0 (2026-11-20)
- Added the interactive, colored main menu loop while keeping core validation and directory-swap logic unchanged.

### v0.2.0 (2026-11-20)
- Simplified success output and added initial support for returning to TegraExplorer after script completion.

### v0.1.2 (2026-11-20)
- Fixed Hekate reboot chainloading by pointing `PAYLOAD_BIN` to `sd:/bootloader/update.bin`.

### v0.1.1 (2026-11-20)
- Rewrote compound conditions as nested single `if` statements for reliable TegraScript v3 parsing.

### v0.1.0 (2026-11-20)
- Initial release with `startup.te`, `hekate_ipl_sys.ini`, `hekate_ipl_emu.ini`, and `SaltySD/exceptions.txt`.

---

## License & Credits

Licensed under the [MIT License](LICENSE) — Copyright (c) 2026 **Sven-Dawitz (DaveOwnt)**.

### Credits & Third-Party Assets

- **[Atmosphère](https://github.com/Atmosphere-NX/Atmosphere)** by SciresM
- **[Hekate](https://github.com/CTCaer/hekate)** by CTCaer
- **[TegraExplorer](https://github.com/suchmememanyskill/TegraExplorer)** by suchmememanyskill & **[TegraExplorer-Ext](https://github.com/sthetix/TegraExplorer-Ext)** by sthetix
- **[SaltyNX](https://github.com/masagrator/SaltyNX)** by masagrator
- **Third-Party Boot Icons (`bootloader/res/`):** Bundled for convenience and remain the property of their respective authors:
  - `stock_boot.bmp`, `sys_cfw_boot.bmp`, `emu_boot.bmp` — Switch community Hekate icon packs (widely distributed via HATS / DeepSea).
  - `icon_android_hue.bmp` — [Switchroot](https://wiki.lineageos.org/devices/nx_tab/) (LineageOS for Nintendo Switch).
