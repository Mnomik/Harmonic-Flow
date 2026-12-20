# Harmonic Flow

**Interactive Camelot wheel for harmonic mixing, DJ set preparation and live performance on Windows.**

**v1.2.0-beta · Windows · GPL-3.0-or-later**

[Download Windows installer](https://github.com/Mnomik/Harmonic-Flow/releases/download/v1.2.0-beta/HarmonicFlow_1.2_Beta_Setup.exe) · [Release notes](https://github.com/Mnomik/Harmonic-Flow/releases/tag/v1.2.0-beta) · [Release history](RELEASES.md)

![Harmonic Flow 1.2 Beta screenshot](CapturaHarmonic.PNG)

## Overview

Harmonic Flow is an interactive Camelot wheel for preparing DJ sets and exploring key compatibility during a live set.

## Features

- Interactive Camelot wheel covering all 24 major and minor keys.
- Highlighted harmonic transition options for the selected key.
- Musical key names, Camelot and Open Key notation.
- Mood descriptions and compatibility information at a glance.

## Installation

Download `HarmonicFlow_1.2_Beta_Setup.exe` (approximately 23 MB) and run the Windows installer. This is a beta release.

The installer SHA-256 digest published by GitHub is:

```text
60293b9249087b1a425d5965d9c45ffc4d8d658f6913bafcccead0b816698d66
```

To compare the installer with the published digest, run `Get-FileHash -Algorithm SHA256` followed by the path to the downloaded file in PowerShell.

## System requirements

- Windows for the downloadable installer.
- Python 3 and CustomTkinter when running from source (see below).

Exact minimum Windows version and hardware requirements have not been established here.

## Usage

**Before the set:** Use the Camelot codes in your DJ library to explore compatible tracks, plan transitions and test possible sequences.

**During the set:** Select the key of the track you are playing to quickly explore potential keys for the next mix.

Listen to transitions before committing to them. Compatibility and mood labels are creative guidance, not guarantees of a successful mix.

The current source interface is in Spanish. Additional interface languages are in development.

## Run from source

With Python 3 (including Tkinter) and Git installed, open PowerShell:

```powershell
git clone https://github.com/Mnomik/Harmonic-Flow.git
cd Harmonic-Flow
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe Harmonic_Flow_v1_2_FinalCandidate.py
```

The dependency list is based on the imports in the published source; a pinned, tested environment is not yet documented.

## Build and reproducibility

See [BUILD.md](BUILD.md) for the verified source/dependency inventory, checks performed and outstanding Windows packaging requirements.

## Feedback and support

- [Report an issue or suggest an improvement](https://github.com/Mnomik/Harmonic-Flow/issues).
- Include your application version, Windows version, steps to reproduce the issue and any relevant error message. Avoid including private files or personal information.
- For vulnerabilities, follow the private reporting instructions in [SECURITY.md](SECURITY.md).
- Explore the other tools in the [ON AIR software collection](https://github.com/Mnomik/On-AIR).

## License

Harmonic Flow is licensed under the GNU General Public License, version 3 or any later version (`GPL-3.0-or-later`). See [LICENSE](LICENSE).

---

Part of [ON AIR](https://github.com/Mnomik/On-AIR) · Developed by [Mnomik](https://github.com/Mnomik).
