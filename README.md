# RedMagic RGB Control Center

KernelSU-based RGB control center for RedMagic 11 Pro. Synchronizes logo, trigger and fan LEDs; real-time management with WebUI.

> [!NOTE]
> Reported not working on RedMagic 11S Pro — LED hardware may differ.

## Why This Module?

RedMagic hardware supports RGB effects, but the software is limited. This module takes control of the lighting hardware directly to unlock the full potential of the board.

- 🎨 Synchronize three zones: Logo, trigger and fan LEDs cycle colors simultaneously.
- ⚡ Independent per-zone control: Separate color palette, effect mode and speed for each zone.
- 🎮 Remap the GameSpace key: Configure the hardware switch to launch any app you choose.
- ❄️ Liquid cooling pump synchronization: The pump automatically runs when LEDs are on, and stops when fully off.
- 💾 Persistent settings: All configuration is preserved across reboots.

## Features

### Main Interface (Dark Mode)

The main interface in dark mode showing the synchronized RGB cycle across all three zones.

![Main Dark UI](screenshots/Mainuidark.jpg)

### Main Interface (Light Mode) & Per-Zone Speed Control

The light theme version of the interface with independent speed sliders for each zone.

![Main UI Light](screenshots/Mainuilight.jpg)

### RGB Settings – Logo & Trigger

Color and effect options for the Logo and Trigger zones.

![RGB Settings](screenshots/Rgbsettings.jpg)

### RGB Settings – Fan

Dedicated color palette for the Fan zone, including extended colors.

![RGB Settings Fan](screenshots/Rgbsettingsfan.jpg)

### Lighting Effects Panel

Overview of available lighting effects such as Static, Breathing, Blink, and Rapid Blink.

![Lighting Effects](screenshots/Lightingeffects.jpg)

### Effect Selection Dropdown

Dropdown menu for selecting the active effect mode.

![RGB Effect Selection](screenshots/Rgbeffectselection.jpg)

### GameSpace Key Remapping

Detects the physical GameSpace switch and launches the selected app (full activity names are supported too).

![GameSpace Key Assignment](screenshots/Mainui2.jpg)

### GameSpace App Search & Package Entry

Search installed apps and enter the target package name manually.

![GameSpace App Search](screenshots/Mainui4.jpg)

### Profile Management

Create, save, load and delete profiles for different use cases.

![Profile Management](screenshots/Mainui5.jpg)

### Reset & Factory Defaults

Button to erase all configuration and restore default settings.

![Reset Section](screenshots/Mainui6.jpg)

### Timeout Selection

Battery protection timeout selector with 1, 5, 15 and 30 minute options.

![Timeout Selector](screenshots/Timeoutselector.jpg)

## New in v2.6 – Advanced Zone & Timeout Features

- 🌍 Language selection – English (default) and Turkish; translations managed via external language files
- ⚡ Per-zone speed control – Fully independent of colors and of other zones

![Advanced Speed Control](screenshots/Mainuilight.jpg)

- ⌨️ Decimal precision speed input – Values like `0.10`, `0.15`, `0.12`, `0.25` are supported
- 🖱️ Drag-and-drop color reordering – Only the selected zone's color order changes
- 🎯 Zone-specific effect following – Detects the current system effect and blends it with the user's color sequence
- ⏱️ Effect timings are fixed while effect following is active; static lighting uses your own speed
- 🔋 Battery protection timeout – Stops the cycle after `1 / 5 / 15 / 30` minutes when the screen is off and idle
- 🛡️ Master priority rule – If an active scenario (game, music, charging) requires LEDs on, they always stay on
- 💾 Profile management – Create, save, load and delete profiles for different use cases
- 📤 Export – Backup current settings to internal storage
- 📥 Import – Load configuration from the module's dedicated directory
- 🔒 Config safety & fallback – Invalid or out-of-range values are automatically adapted to the default schema
- 🔄 Instant save mechanism – Every change is written immediately
- 🕒 3-second polling – Background service checks for config changes every 3 seconds and applies them instantly

## WebUI Usage

The WebUI includes:

- Mode selector (Loop / Static)
- Speed slider (0.1 s – 6.0 s) with decimal input
- Live preview circles for each zone
- Zone tabs:
  - Effect mode dropdown
  - Active / disabled color chips
  - Smart shuffle, random shuffle, reset, save buttons
  - Static color selection
- RGB Loop Panel – reorder the cycle colors per zone and pick the fan colors
- GameSpace remapping section:
  - Manual entry of the target app (package or full activity name)
  - Loading and searching the installed apps list

![WebUI Controls](screenshots/Mainui3.jpg)

## Installation

1. Download the ZIP file.
2. Open the KernelSU app.
3. Go to the Modules tab.
4. Tap Install and select the ZIP file.
5. Reboot your device.
6. Open KernelSU → Modules → tap RedMagic RGB Control Center to open the WebUI.

## Compatibility

**IMPORTANT:** This module has only been tested on RedMagic 11 Pro.

- It has not been tested on other RedMagic models or different brands.
- Lighting hardware may differ across generations; compatibility is unknown.

## Warning & Disclaimer

**USE AT YOUR OWN RISK.**

- This module interacts directly with low-level lighting hardware.
- Installation and use may result in hardware damage, software corruption, system instability, or LED failure.
- The developer is not responsible for any damage.
- This project is intended for educational and research purposes only, not for malicious use.

Always take a backup before installing.
