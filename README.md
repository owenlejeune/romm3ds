# romm3ds

**romm3ds** is a bidirectional save synchronization client for Nintendo 3DS that connects directly to your self-hosted [RomM](https://github.com/rommapp/romm) (Rom Manager) instance.

It automatically detects installed Nintendo 3DS and CIA games (SD/Cartridge/NAND), along with standalone ROMs from any ROM directories and subdirectories on your SD card, compares save timestamps with your RomM server, and syncs progress seamlessly.

**Important note:** unfortunately my 3DS has broken and I no longer have hardware to test this project, so development will be going on pause

---

## Features

- **Installed Title & ROM Directory Scanning**: Detects all installed 3DS and CIA games (SD, Game Card, and NAND), along with ROMs and saves in any ROM directories and subdirectories on your SD card (such as `/roms`, `/roms/gba`, `/files/roms`, `/mGBA/`, and user-configured paths).
- **Smart Save Priority**: Checks the ROM's immediate folder and local emulator subdirectories first before falling back to global searches.
- **Top Screen Hero Inspector**: Displays detailed game metadata and icons/logos:
  - **3DS**: Embedded SMDH banners and icons.
  - **Nintendo DS**: Embedded 4bpp banner icons extracted directly from `.nds` ROM headers.
  - **Game Boy Advance**: Cover art (`/mGBA/covers/`, `/_nds/TWiLightMenu/boxart/`, adjacent `.png` files), forwarder SMDH icons, or retro cartridge badges.
  - **Metadata & Full Paths**: Displays title, platform badge (`[3DS]`, `[GBA]`, `[DS]`), RomM match badge, Title ID or full SD ROM path, save file path, and timestamps with relative age indicators (`*REMOTE IS NEWER*`, `*LOCAL IS NEWER*`, or `*IN SYNC*`).
- **Tactile Bottom Screen Workspace & Physics**: 5-row card workspace (`32 px` rows) featuring resistive touch-flick scrolling with inertial damping decay (`0.88f`), touch press visual feedback, and D-Pad / Circle Pad hold-to-repeat navigation.
- **Slide-Up Bottom Sheets**: Cleanly manages contextual actions without obscuring the Top Screen Hero Inspector:
  - **Game Actions Sheet** (`SELECT` / `[ Actions (SEL) ]`): Contextual sync, force upload/download, manual match, custom save path, and hide/unhide options.
  - **Library & Settings Sheet** (`X` / `[ Menu (X) ]`): Batch sync all filtered games, library refresh, and server settings.
  - **Sort & Filter Sheets**: Slide-up sheets with active radio dots, status pills, and sliding window scrollbars for console and status filters.
- **Bidirectional Syncing with Safe Guards**: Upload local saves to RomM or download newer remote saves. Sync, force upload, and force download actions are dynamically guarded and disabled when no relevant save files exist.
- **Filtered Batch Sync**: Synchronize all games in your currently active filter/view with a single tap or button press, automatically skipping titles that lack local and remote saves.
- **Destructive Action Guarding (NSA Pattern C)**: Overwrite operations (conflicts, force uploads, force downloads) feature danger highlight indicators (`CLR_DANGER`), human-readable timestamp deltas (e.g. `Local save is 2h 15m newer than Remote`), safe Cancel defaults, and automatic local rollback backups (`sdmc:/3ds/romm3ds/backups/<TitleID>/`).
- **Custom Save Location Overrides**: Set a custom save file path for any title (ideal for custom 3DSX forwarders and multi-path emulators).
- **Manual RomM Matching**: Manually search and link local games to specific RomM library entries if auto-matching needs adjustment.
- **Real-Time Operation Log**: Live onscreen log window displaying sync progress and network requests with soft word-wrapping.

---

## Basic Usage

### 1. Initial Setup & Configuration

1. Launch **romm3ds** on your 3DS (via the Homebrew Launcher or from the installed HOME Menu icon).
2. On first launch, you will be prompted to configure your RomM connection:
   - **RomM Server Endpoint**: Your RomM server address (e.g., `http://192.168.1.100:8080`). If using a reverse proxy with a subpath, include it (e.g., `https://romm.example.com/romm`).
   - **API Key / Credentials**: Your RomM API Key / Personal Access Token (generated in the RomM web dashboard under your user profile / API tokens).
3. Tap **`[ Save Configuration ]`** to test the connection and save your settings to `sdmc:/3ds/romm3ds/config.json`.
4. *(Optional)* To scan additional custom ROM directories on your SD card, add a `"rom_directories"` array in `sdmc:/3ds/romm3ds/config.json` (e.g. `["sdmc:/roms", "sdmc:/custom/roms"]`).

---

### 2. Navigating Your Library

- **Top Screen Hero Inspector**:
  - **Left Column**: High-resolution game logo / boxart banner with a platform pill badge (e.g. `[3DS]`, `[GBA]`, `[DS]`).
  - **Right Column**: Game Title, RomM Match status pill (`[ MATCHED ]` / `[ UNMATCHED ]`), Title ID or full SD card ROM path, and active local save path.
  - **Save Comparison**: Local and remote timestamps with relative age indicators (`*REMOTE IS NEWER*`, `*LOCAL IS NEWER*`, or `*IN SYNC*`).
  - **Footer HUD**: Compact context key guide (`(A) Sync  (SEL) Actions  (X) Menu  (L/R) Up/Down  (Y) Search`).
- **Bottom Screen Workspace**:
  - **Top Navigation Bar**:
    - **Filter Button (`[Filter: ...]`)**: Opens the slide-up Filter Sheet (`All`, `Has Saves`, `Matched`, `Outdated`, `Updated`, console filters, `Hidden / Ignored`) with scrollbar support.
    - **Sort Button (`[Sort: ...]`)**: Opens the slide-up Sort Sheet (`Name`, `Has Save`, `Matched`).
    - **Search Bar & `[ Clr ]`**: Filter visible titles by typing on the 3DS software keyboard.
  - **5-Row Game List Viewport**: Each 32px card row features color-coded status badges, console pill tags, touch-drag/flick scrolling with inertial decay, and hold-to-repeat D-Pad navigation.
  - **Bottom Action Deck**:
    - **`[ Sync (A) ]`**: Syncs the highlighted title. Automatically dimmed and disabled when neither a local nor remote save file exists.
    - **`[ Actions (SEL) ]`**: Slides up the **Game Actions** bottom sheet for title-specific operations.
    - **`[ Menu (X) ]`**: Slides up the **Library & Settings** bottom sheet for global operations.

---

### 3. Context Menus & Bottom Sheets

To maximize screen clarity while keeping the Top Screen Hero Inspector continuously visible, all secondary actions and selection dialogs slide upward from the bottom of the screen:

#### Game Actions Sheet (`SELECT` or `[ Actions (SEL) ]`)
- **`Sync Save Now (A)`**: Bidirectionally syncs the selected game (disabled if no local and remote saves exist).
- **`Force Upload Local Save (L)`**: Forces an upload of the local 3DS save to RomM (disabled if no local save exists).
- **`Force Download Remote Save (R)`**: Downloads and applies the RomM server save (disabled if no local save or no remote save exists).
- **`Manual Match with RomM (SEL)`**: Search and bind the local game to a specific RomM library title.
- **`Set Custom Save Path`**: Browse the SD card to select or override the save file location for the title.
- **`Hide / Unhide Title`**: Toggle whether the game appears in the main library and batch sync.

#### Library & Settings Sheet (`(X)` or `[ Menu (X) ]`)
- **`Batch Sync All Filtered (X)`**: Queues and synchronizes all games in your active filter. Automatically skips any games that have no saves on either side.
- **`Refresh Library & Saves`**: Re-scans SD card ROMs and installed titles and fetches the latest metadata from RomM.
- **`Server Settings (Endpoint & API Key)`**: Re-opens the connection setup screen to modify your server endpoint or token.

---

### 4. Syncing Saves & Destructive Action Guarding

#### Standard Sync
Highlight a game and press **(A)** or tap **`[ Sync (A) ]`**:
- If a save exists only on the server, `romm3ds` downloads and injects it locally.
- If a save exists only locally, `romm3ds` uploads it to your RomM server.
- If no saves exist on either side, the sync button is disabled to prevent unnecessary API overhead.

#### Destructive Action Guarding (NSA Pattern C)
When overwriting an existing save (during a timestamp conflict, manual Force Upload, or manual Force Download):
1. The **Top Screen** displays a side-by-side comparison of local and remote timestamps, along with a human-readable delta badge (e.g. `Remote is 2h 15m newer than Local (3DS)`).
2. An automatic rollback backup of the local save is saved to `sdmc:/3ds/romm3ds/backups/<TitleID>/`.
3. The **Bottom Screen** prompts for confirmation:
   - Destructive options (`Overwrite Local Save` or `Overwrite Remote Save`) are clearly styled with danger red highlights (`CLR_DANGER`).
   - The cursor defaults to safe **`[ Skip This Game (Cancel) ]`**, and pressing **(B)** immediately cancels the operation without modifying any files.

#### Custom Save Path Overrides
For custom CIA forwarders (such as an installed forwarder running a 3DSX in `/3ds/emerald3ds/` alongside its `.sav` file):
1. Select the title in the list and open **Game Actions (`SELECT`) -> `Set Custom Save Path`**.
2. Navigate the SD card browser to locate your save file (`.sav`, `.srm`, `.dsv`, etc.).
3. Confirm the selection to permanently bind that save path to the title in `sdmc:/3ds/romm3ds/config.json`.

---

### 5. Controls Reference

| Button / Action | Function |
|---|---|
| **D-Pad Up / Down** | Navigate game list / menu options (hold to auto-repeat scroll) |
| **D-Pad Left / Right** | Page Up / Page Down through the list |
| **(A)** | Sync highlighted game (if saves exist) / Confirm selection |
| **(B)** | Dismiss active bottom sheet / Cancel dialog / Go back |
| **(X)** | Open Library & Settings bottom sheet |
| **(Y)** | Open software keyboard to search / filter games by title |
| **(L)** | Force upload local save for highlighted game (disabled if no local save) |
| **(R)** | Force download remote save for highlighted game (disabled if no local save) |
| **(SELECT)** | Open Game Actions bottom sheet for highlighted game |
| **Touch Screen** | Tap buttons, rows, and sheets; vertically drag/flick to scroll with inertial decay |
| **(START)** | Exit `romm3ds` to Homebrew Launcher / HOME Menu |

---

## Build & Installation

### Helper Scripts Overview

All common build and deployment workflows are wrapped in helper scripts under [`scripts/`](file:///Users/owen.lejeune/Documents/dev/romm3ds/scripts):

| Script | Purpose |
|---|---|
| [`./scripts/make.sh`](file:///Users/owen.lejeune/Documents/dev/romm3ds/scripts/make.sh) | Compiles `outputs/romm3ds.3dsx` and `outputs/romm3ds.smdh` using Docker |
| [`./scripts/make-clean.sh`](file:///Users/owen.lejeune/Documents/dev/romm3ds/scripts/make-clean.sh) | Cleans build artifacts and object files using Docker |
| [`./scripts/build-cia.sh`](file:///Users/owen.lejeune/Documents/dev/romm3ds/scripts/build-cia.sh) | Compiles the standalone ELF and packages `outputs/romm3ds.cia` |
| [`./scripts/3dslink-install.sh <IP>`](file:///Users/owen.lejeune/Documents/dev/romm3ds/scripts/3dslink-install.sh) | Compiles (if needed) and sends `romm3ds.3dsx` to your 3DS over Wi-Fi |

---

### 1. Prerequisites

You can compile `romm3ds` either using **Docker** (recommended, zero host toolchain required) or via a **native devkitPro** environment.

#### Option A: Docker (Recommended)

Requires [Docker Desktop](https://www.docker.com/) installed and running. No local Nintendo 3DS toolchain or libraries are needed.

To build the standard `.3dsx` homebrew executable:

```bash
./scripts/make.sh
```

#### Option B: Native Compilation via devkitPro

1. Install devkitPro via the [devkitPro Getting Started guide](https://devkitpro.org/wiki/Getting_Started).
2. Install 3DS development packages and portlibs:
   ```bash
   sudo dkp-pacman -S 3ds-dev 3ds-curl 3ds-mbedtls 3ds-zlib 3ds-libpng 3ds-citro2d 3ds-citro3d
   ```
3. Set your environment variables (e.g. in `~/.zshrc` or `~/.bashrc`):
   ```bash
   export DEVKITPRO=/opt/devkitpro
   export DEVKITARM=$DEVKITPRO/devkitARM
   export PATH=$DEVKITPRO/tools/bin:$DEVKITARM/bin:$PATH
   ```
4. Build using `make`:
   ```bash
   make
   ```

---

### 2. Packaging the Standalone HOME Menu App (.cia)

To generate the standalone HOME Menu installable CIA (`outputs/romm3ds.cia`):

1. Ensure `bannertool` and `makerom` are present on your host system (e.g., in `~/.local/bin` or your system `PATH`).
2. Run the CIA build script:
   ```bash
   ./scripts/build-cia.sh
   ```

Outputs are placed in the `outputs/` directory:
- `outputs/romm3ds.3dsx` — Standalone 3DS executable (for Homebrew Launcher)
- `outputs/romm3ds.smdh` — Icon and application metadata
- `outputs/romm3ds.elf` — ELF executable
- `outputs/romm3ds.cia` — Fully bundled, standalone CIA package for the 3DS HOME Menu

---

### 3. Installing on Your 3DS

Ensure your 3DS is running modern custom firmware ([Luma3DS](https://github.com/LumaTeam/Luma3DS)).

You can choose whether to install `romm3ds` as a **standalone HOME Menu title (`.cia`)** or run it via the **Homebrew Launcher (`.3dsx`)**:

#### Option A: Install Standalone .cia to HOME Menu (Recommended)

`romm3ds.cia` is a fully bundled, standalone application that installs directly to your 3DS HOME Menu. It runs independently and does not require `romm3ds.3dsx` to be present on your SD card.

1. Copy `outputs/romm3ds.cia` to your SD card (e.g. `sdmc:/cias/`).
2. Open **FBI** on your 3DS, navigate to `sdmc:/cias/romm3ds.cia`, and choose **Install and delete CIA**.
3. Press **HOME** to return to the HOME Menu, unwrap your new **RomM 3DS** gift, and launch it directly!

#### Option B: Run via Homebrew Launcher (.3dsx)

If you prefer not to install a title to your HOME Menu or want to run `romm3ds` through the Homebrew Launcher:

##### Method 1: SD Card Copy
Copy `outputs/romm3ds.3dsx` to your SD card:
```text
SD Card
└── 3ds/
    └── romm3ds/
        └── romm3ds.3dsx
```
Launch **romm3ds** from the **Homebrew Launcher**.

##### Method 2: Wireless NetLoader (`3dslink`)
1. Connect your 3DS and computer to the same Wi-Fi network.
2. Open the **Homebrew Launcher** on your 3DS and press **(Y)** to activate NetLoader.
3. Deploy the binary using the helper script:
   ```bash
   ./scripts/3dslink-install.sh <3DS_IP_ADDRESS>
   ```

---

## Important Information

### Nintendo DS (NDS) Saves & RomM Setup

When syncing Nintendo DS saves (such as games played on 3DS via TWiLight Menu++ or `nds-bootstrap`), `romm3ds` transfers raw `.sav` files directly to RomM. Keep the following in mind depending on the emulator used:

#### 1. RomM In-Browser Player (EmulatorJS with melonDS)

RomM's in-browser player uses **melonDS** by default for Nintendo DS, which natively reads raw `.sav` files. However, certain titles (such as *Pokémon HeartGold/SoulSilver* and *Diamond/Pearl/Platinum*) perform hardware wireless and firmware checks on save load:

- **Why a BIOS bundle is needed:** RomM passes only a single firmware file to EmulatorJS. If BIOS files are uploaded to RomM individually, melonDS only receives one file and falls back to an internal HLE BIOS for the others. This causes titles like *HeartGold* to crash with *"A communication error has occurred"* right after pressing Start.
- **How to setup RomM:** Bundle all three Nintendo DS system files together into a single `.zip` file at the root:
  ```text
  nds.zip
  ├── bios7.bin
  ├── bios9.bin
  └── firmware.bin
  ```
  Place `nds.zip` in your RomM server's BIOS directory:
  ```text
  /romm/library/bios/nds/nds.zip
  ```
  *(Remove any loose `.bin` files in that folder so RomM only registers the zip).*
  Trigger a **Scan** in RomM to index `nds.zip`, and in the RomM player setup select **`nds.zip`** under **Firmware** with core set to **`melonds`**.

#### 2. Emulators That Do Not Support Raw `.sav` (e.g. DeSmuME)

Some emulators and libretro cores (such as **DeSmuME**) do not recognize raw `.sav` files natively and require their proprietary `.dsv` (DeSmuME Save) format:

- **Symptom:** If you load a raw `.sav` into DeSmuME without conversion, DeSmuME will fail to detect the save structure and start a **"New Game"** instead of showing "Continue".
- **Converting `.sav` to `.dsv`:**
  - **In standalone DeSmuME:** Launch the game, go to **File -> Import Backup Memory...**, select your `.sav` file, and save once in-game to write out a native `.dsv`.
  - **Using PKHeX:** Open your `.sav` file in [PKHeX](https://github.com/kwsch/PKHeX) and export it via **File -> Export SAV... -> Export .dsv**.
  - **Using `dsv2sav` / `dsv-tool`:** Use automated conversion scripts to append the 40-byte DeSmuME footer (`|-DESMUME SAVE-|`) to the 512 KB `.sav` data.

#### 3. Web Player `.srm` Saves & Syncing Back to 3DS

When saving in the RomM in-browser player, EmulatorJS/RetroArch saves to a **`.srm`** (Save RAM) file instead of `.sav`. Both files may appear in RomM:

- **Are `.srm` and `.sav` compatible?** Yes. For Nintendo DS (melonDS/libretro), `.srm` and `.sav` files are **format-identical** raw cartridge EEPROM/Flash memory dumps. Only the file extension differs.
- **How `romm3ds` handles this:**
  - When syncing, `romm3ds` compares timestamps across all remote saves (`.sav`, `.srm`, etc.) and downloads the **most recent** save file.
  - It writes the downloaded save data directly into your 3DS save location as a standard **`.sav`** (e.g. `sdmc:/roms/nds/saves/<game>.sav`).
  - When you launch the game on your 3DS through TWiLight Menu++ or an `nds-bootstrap` forwarder, your progress from the web browser loads seamlessly.

#### 4. TWiLight Menu++ (`nds-bootstrap`) Save Timestamps & Syncing Back to RomM

When you play Nintendo DS games on your 3DS and save in-game, you may notice that the local save does not appear newer or that its timestamp does not reflect your latest save session:

- **Why timestamps do not update in-game:** `nds-bootstrap` uses direct sector I/O to write save data directly to the SD card clusters to prevent lag and audio stuttering during gameplay. Because it bypasses the FAT32 filesystem directory table, **the file's "Date Modified" timestamp is not updated when saving in-game**. The timestamp remains set to when the file was first created or written by an application (e.g. when downloaded by `romm3ds`).
- **UTC vs. Local Timezone:** RomM reports save timestamps in UTC (`Z`), whereas the 3DS system clock and FAT32 SD card filesystem store times in local wall-clock time.
- **How to sync progress back to RomM:** When you have made progress in a DS game on your 3DS and open `romm3ds` to sync:
  1. Trigger the sync as usual.
  2. In the **Save Conflict Resolution** screen, select **`[ Upload Save (Use Local Save) ]`**.
  3. `romm3ds` will read the raw save from your SD card (which contains your newest in-game progress) and upload it to your RomM server.

---

### Security, Storage & Self-Hosting Notes

- **Console-Bound API Key Encryption (`config.json`)**: Your RomM API key is encrypted using **AES-256-GCM** keyed to your 3DS console's unique hardware identifiers (`CFGU_GenHashConsoleUnique` and `AM_GetDeviceId`) and stored as `"api_key_enc"` inside `sdmc:/3ds/romm3ds/config.json`. Even if your SD card is read on another computer or shared, the ciphertext cannot be decrypted outside your physical 3DS.
  - *Tip:* If you prefer to configure your API key by editing `sdmc:/3ds/romm3ds/config.json` on a PC, you can add `"api_key": "your-token-here"`. On the next launch, `romm3ds` will automatically encrypt it into `"api_key_enc"` and remove the plaintext field.
- **Consolidated Storage (`config.json` & `cache.bin`)**:
  - `sdmc:/3ds/romm3ds/config.json` holds your server endpoint, encrypted API key, ignored titles, custom ROM directories, and game/save-path mappings.
  - `sdmc:/3ds/romm3ds/cache.bin` is a compact binary CBOR cache storing remote library metadata, local SMDH title metadata, and save timestamps in a single file.
  - `sdmc:/3ds/romm3ds/backups/<TitleID>/` stores an automatic rollback backup of your previous local save whenever a remote save is downloaded and applied.
- **TLS / HTTPS Certificates**: Because the Nintendo 3DS system firmware does not include an up-to-date CA certificate bundle for modern authorities (such as Let's Encrypt) or self-signed homelab certificates, `romm3ds` disables strict TLS peer verification (`CURLOPT_SSL_VERIFYPEER = 0L`) so HTTPS reverse-proxy endpoints work out of the box.

---

## AI Disclaimer

This project was developed and maintained with the assistance of Generative AI tools (including Google Antigravity and Gemini). While I am a professional software developer and have some familiarity with C++, I am by no means an expert. While all code has been tested, reviewed, and verified on real Nintendo 3DS hardware and clean build environments, community contributions, bug reports, and feedback are always welcome.

---

## License

This project is licensed under the [MIT License](LICENSE).
