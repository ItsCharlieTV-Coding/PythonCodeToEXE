# PythonCodeToEXE

A cross-platform Tkinter GUI for compiling Python scripts into standalone executables using **Nuitka**.  
Designed to remove the friction of command-line builds while still exposing the most commonly used Nuitka options.

This tool automatically detects available Python launchers, verifies Nuitka installation status, embeds data directories, and provides live build output in a single interface.

---

## Features

- Graphical interface for Nuitka builds (Tkinter)
- Automatic detection of:
  - `py`
  - `python`
  - `python3`
- Automatic Nuitka detection and version reporting
- One-click Nuitka install or upgrade via pip
- Supports multiple build attempts across available Python launchers
- Onefile builds
- Windows GUI mode (hide console)
- Optional Tkinter plugin support
- Optional import following
- Optional LTO (Link Time Optimization)
- Embedded data directory selection with per-folder toggles
- Icon support (`.ico`)
- Live build output streaming
- Persistent settings saved to JSON

---

## Usage

1. Launch the application.
2. Select your entry Python script.
3. Choose an output executable name.
4. Optionally select a `.ico` file (Windows only).
5. Configure build options:
   - **Onefile**: Bundle everything into a single executable
   - **Hide console**: Build as a Windows GUI application
   - **Enable Tkinter plugin**: Required for Tkinter-based apps
   - **Follow imports**: Automatically include imported modules
   - **Enable LTO**: Enable link-time optimization (slower builds)
6. Select data directories to embed into the executable.
7. Click **Build EXE**.
8. Monitor build progress in the output panel.

The tool will automatically try available Python launchers (`py`, `python`, `python3`) until a successful build is produced.


## Requirements

- Python 3.8 or newer
- Tkinter (included with most Python installations)
- Nuitka (can be installed automatically from the GUI)

### Windows
At least one of the following must be available:
- `py`
- `python`
- `python3`

### Linux / macOS
- `python3` recommended

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourname/nuitka-builder-gui.git
cd nuitka-builder-gui
