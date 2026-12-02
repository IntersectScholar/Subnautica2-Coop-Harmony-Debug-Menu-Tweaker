# Subnautica2‑Coop‑Harmony‑Debug‑Menu‑Tweaker

**Author:** IntersectScholar

A customizable debug menu for Subnautica 2 multiplayer, built with Harmony. It lets you safely adjust in‑game parameters while playing cooperatively.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

The mod injects a Harmony‑based patch into Subnautica 2, exposing a debug menu that can be toggled in‑game. All changes are applied at runtime and do not modify the original game files, keeping the experience stable for multiplayer sessions.

---

## Features

- **In‑game debug menu** – Accessible via a hotkey, displayed as an overlay.
- **Live parameter tweaking** – Adjust player speed, oxygen consumption, creature spawn rates, and more while the game is running.
- **Multiplayer‑friendly** – Changes are local to each client; they do not affect other players unless explicitly shared.
- **Configurable hotkeys** – Choose your preferred keys for opening the menu and confirming selections.
- **Persisted settings** – Options are saved to a simple JSON file and re‑loaded on next launch.
- **Open‑source** – Full source code available for review and extension.

---

## Installation

1. Download the latest release from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive into your Subnautica 2 `BepInEx/plugins` folder.
3. Launch the game. The debug menu will be available after the first level loads.

---

## Usage

- Press the **Open Menu** hotkey (default **F10**) to display the debug overlay.
- Navigate with the arrow keys or mouse cursor.
- Adjust a value using the **Increase** / **Decrease** keys (default **Up/Down Arrow**).
- Press **Enter** to confirm a change, or **Esc** to close the menu without saving.

All adjustments take effect immediately, allowing you to see the impact in real time.

---

## Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your‑feature`).
3. Implement your changes, adhering to the existing code style.
4. Submit a pull request describing the modification.

Please ensure any new code also uses Harmony patches responsibly and does not introduce game‑breaking behavior.

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for full details.

---

Enjoy fine‑tuning your Subnautica 2 multiplayer adventures!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```