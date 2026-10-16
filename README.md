# DreamDexed Studio

A Windows desktop application (tkinter) for managing performances and voices for
the **Raspberry Pi** running **Circle** and **miniDexed / DreamDexed**. It connects
via FTP, offers an interactive explorer, imports/exports/converts performance
files, generates DX7 voice sheets, and integrates MIDI control.

DreamDexed Studio is available both as a **standalone, portable Windows executable** (no installation required) and as a **Python project** for developers.

<img width="1221" height="888" alt="DreamDexed Studio" src="https://github.com/user-attachments/assets/7cd18a21-94e3-4ede-ad3a-1c5763cb73a3" />

## Download

*Download latest Portable Windows version – unzip and run `DreamDexed-Studio.exe`*

[![Download EXE](https://img.shields.io/badge/Download-Latest-blue?style=for-the-badge&logo=github)](https://github.com/Banana71/DreamDexed-Studio/releases/latest)

## Features

### Voice & Performance Pipeline (Core)

- **Voice Extraction** – During conversion, every performance is scanned for its
  `VoiceData`. The voice parameters of each tone generator are read out.
- **Voice Deduplication** – Identical voices across all performances are
  recognised and stored **only once**, keeping the resulting sysex banks small
  and consistent.
- **Sysex Bank Generation** – The unique voices are written into standard
  **32‑voice DX7 Sysex banks** under `Export/sysex/voice/`.
- **Performance Pointer Update** – In every `.ini` performance, the
  `BankNumber` and `VoiceNumber` fields of each TG are rewritten so they point
  to the correct slot in the newly generated sysex bank.
  → *No manual re‑indexing needed.*
- **Perfect Symbiosis Export** – Performances and the generated sysex voice
  banks are pushed to the SD card together. Because the performance pointers
  are rewritten during conversion, each TG in the exported performance file
  now explicitly references the matching voice in `sysex/voice/` – keeping
  performance and voice bank consistent on the Pi.

### FTP & Management

- **FTP Explorer** – Browse and manage `/SD` on the Raspberry Pi, copy/move
  performances, create/rename/delete banks.
- **Workflow** – One‑click import from RPi → convert → export (RPi, GitHub, Dexed).
- **Soundplantage Update** – Download the latest official performances from the
  Soundplantage GitHub repo and synchronise selected banks with your RPi.
- **Remote Reboot** – Restart DreamDexed on the Pi directly from the main window.

### Editor & Voice Sheets

- **Performance Editor** – Essential TG editor (channel, volume, pan, FX sends,
  detune, note limits, TG link), mixer overview, and voice sheet export.
  Edits are made **offline** to the locally imported performance file; the
  Raspberry Pi is **not** updated in real time. After saving, the file must
  be re‑uploaded (via *3. Export* or the FTP Explorer) and the performance
  reloaded on the Pi for the changes to become active.
- **DX7 Voice Data Sheet Generator** – Parse any `VoiceData` and produce a
  printable Dexed‑style parameter sheet.

### MIDI & Control

- **MIDI Button Navigation** – Use your PC keyboard to control the miniDexed
  buttons (Prev/Next/Select/Home…) via MIDI notes.
- **Program Change Controller** – Type a 3‑digit number and send bank+program
  changes directly from the keyboard.
- **Master Volume Slider** – Direct SysEx volume control with click‑to‑jump to
  the mouse position.
- **Velocity Histogram** – Live display of incoming MIDI velocities.
- **Chord Scanner** – Real‑time chord detection from an external MIDI keyboard.

### Additional Tools

- **Sysex / Bank Conversion** – Convert INI performances to DX7 SysEx banks,
  including automatic DX7 ROM integration.
- **Dynamic GUI Scaling** – Adapts to screen height, configurable in 75–300 %.

## Requirements & installation

### Option A: Portable Windows Version (Recommended)
- Windows 7 or later.
- **No dependencies required.** – Simply download the latest
  `DreamDexed-Studio.zip` from the Releases page, extract the archive, and run
  `DreamDexed-Studio.exe`.

### Option B: Running from Source (Python)
- Windows 7 or later – uses `tkinter` and the built‑in Windows Multimedia API
  (`winmm`) for MIDI I/O. **No extra MIDI driver or library is needed.**
- Python 3.9+ (tested with 3.11)
- Required Python packages are listed in `requirements.txt`

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Quick Start

> 📖 **Looking for a detailed step-by-step setup guide?**  
> Check out the comprehensive **[User Manual (MANUAL.md)](MANUAL.md)** for
> connection troubleshooting, Windows security notes, and advanced features.

1. **Launch the application**:
   - **Portable:** Double-click `DreamDexed-Studio.exe`.
   - **Source:** Run `Main.py` with Python.
2. In the **Device** dropdown, click **⚙️ Edit Profiles** to create an FTP
   profile for your Raspberry Pi (IP, user, password; defaults: `admin`/`admin`).
3. Select the profile and click **FTP Test / Reconnect** → the Explorer on the
   right will connect and load the Pi's configuration (`minidexed.ini`).
4. **Workflow**:
   - Click **1. Import from RPi** – choose which banks to download.
   - Click **2. Convert** – extracts sysex, creates PDF, optionally adds DX7 ROMs.
   - Click **3. Export** – uploads everything back to the RPi and/or syncs with
     your local Dexed/GitHub folders.
5. **Performance editing**:
   - Select an `.ini` file in the Explorer tree and press **F2** or
     double‑click to open the integrated editor.
   - Double‑right‑click to send a Program Change to the Pi.

## The Conversion Pipeline in Detail

DreamDexed Studio is more than an FTP client: it is a **toolchain** that
reunites performances and voices.

### Step 1 – Import from RPi

Download the desired banks from the Raspberry Pi into the local working folder
(`Import/performance/`). Each `.ini` performance references voice data (tone
generators) but does **not** contain the voices themselves.

### Step 2 – Convert (the heart of the pipeline)

When you click **2. Convert**, the following happens:

1. **Voice extraction** – Every performance is scanned. The voice parameters
   are read from each tone generator.
2. **Deduplication** – Identical voices (same parameters across all
   performances) are detected and stored **only once**. This keeps the sysex
   banks small and consistent.
3. **Sysex bank generation** – The unique voices are written into 32‑voice DX7
   sysex banks and saved under `Export/sysex/voice/`.
4. **Pointer update in the performances** – In every `.ini` performance, the
   `BankNumber` and `VoiceNumber` fields of each TG are rewritten to point to
   the **new slot** in the freshly generated sysex bank.  
   → Result: performance and voice are back in sync.
5. **PDF & optional DX7 ROMs** – A PDF documentation of the performance list is
   generated. Optionally, DX7 ROM banks can be integrated into the export.

### Step 3 – Export to the SD card

When you click **3. Export**, **both** artefacts are transferred together:

- the updated performances to `/SD/performance/`
- the sysex voice banks to `/SD/sysex/voice/`

This gives you a **perfect symbiosis** on the SD card: the performances point
to exactly the voices stored in `sysex/voice/`, with no manual rework required.

## MIDI Button Navigation

If `minidexed.ini` has `MIDIButtonNotes=1`, the navigation is automatically
enabled (if a MIDI output device is selected in the config). Use the
**MIDI Button Config** dialog to assign PC keys to the functions.

To send a Program Change, type a 3‑digit number on your keyboard and press
`Enter`. The active channel is read from `PerformanceSelectChannel`.

## Chord Scanner

Select a MIDI input device from the dropdown. Play chords on an external
keyboard; the recognised chord name appears in the main window.

## Configuration

Most paths and options are saved in `config.ini` and `config.json`.
`midi_button_config.json` stores your personal key mappings.

| Section    | Key                         | Description                                     |
|------------|-----------------------------|-------------------------------------------------|
| `PATHS`    | `base_path`                 | Root folder of the application                  |
| `PATHS`    | `dexed_dir`                 | Target folder for the Dexed voice bank sync     |
| `PATHS`    | `github_dir`                | Local clone of your Soundplantage GitHub repo   |
| `PDF`      | `filename`                  | Name of the generated PDF documentation         |
| `PDF`      | `footer_text`               | Footer text printed on every PDF page           |
| `DEFAULTS` | `watermark1` / `watermark2` | Watermarks on exported voice sheets             |
| `GUI`      | `gui_scale_percent`         | UI scaling (75–300 %, default 100 %)            |
| `MIDI`     | `device_index`              | MIDI **input** device index (-1 = No MIDI)      |
| `MIDI`     | `out_device_index`          | MIDI **output** device index (-1 = No MIDI)     |
| `MIDI`     | `out_channel`               | Default MIDI output channel                     |

## Project Structure

```text
.
├── Main.py                     # Application entry point
├── config.ini                  # Main configuration
├── config.json                 # FTP profiles
├── midi_button_config.json     # PC key → MIDI function mapping
├── Import/                     # Working directory for imported performances
│   └── performance/
├── Export/                     # Output after conversion
│   ├── performance/            # Updated performances (pointers fixed)
│   ├── sysex/voice/            # Generated 32-voice DX7 sysex banks
│   └── Soundplantage/          # Dexed-compatible voice banks
├── VoiceSheets/                # Generated DX7 data sheets
├── Soundplantage/              # Local mirror of Soundplantage repo
│   └── performance/
├── _backups/                   # Timestamped backups
├── DX7 Cartridges/             # Source folder for additional DX7 ROMs
├── harvester/                  # Application modules
│   ├── about_dialog.py
│   ├── chord_scanner.py
│   ├── constants.py
│   ├── dialogs.py
│   ├── DX7_Roms.py
│   ├── ftp_client.py
│   ├── ftp_utils.py
│   ├── ini_utils.py
│   ├── midi_button_config_dialog.py
│   ├── midi_utils.py
│   ├── minidexed_ini.py
│   ├── mixer_dialog.py
│   ├── perf2sheet.py
│   ├── Perf2syx.py
│   ├── PerfList_pdf_exp.py
│   ├── performance_manager.py
│   ├── rename_dialog.py
│   ├── soundplantage_update.py
│   ├── status.py
│   ├── update.py
│   └── widgets.py
└── harvester/logo.png
```

## Licence

This repository contains two different types of works with separate licences:

**Software (source code)**
All Python files, GUI code, and scripts are licensed under the **MIT License**.
See [LICENSE](LICENSE) for the full text.

**Sound content (performances & voice patches)**
The `.ini` performance files and `.syx` voice banks included in the
`Soundplantage/`, `Export/` and `Import/` folders are
provided under the **DreamDexed Performance License (DPL)**.
See [LICENSE-CONTENT.md](LICENSE-CONTENT.md) for details.

In short:
- The **software** may be freely used, modified, and redistributed.
- The **performances** are free for any use, including commercial projects.
- **Extracting and selling the isolated DX7 voice patches** is not permitted.
