<div align="center">

# 🎮 RedMagic RGB Control Center

**Full RGB control for RedMagic 11 Pro — all nine LEDs, per-LED colours, a looping cycle and a WebUI**

[![Android](https://img.shields.io/badge/Android-16-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)
[![Device](https://img.shields.io/badge/Device-RedMagic%2011%20Pro%20(NX809J)-FF6C37?style=for-the-badge&logo=qualcomm&logoColor=white)](#)
[![Module](https://img.shields.io/badge/Module-KernelSU%20%2F%20Magisk-8b5cf6?style=for-the-badge)](#)
[![Status](https://img.shields.io/badge/Status-Active%20%2F%20Working-brightgreen?style=for-the-badge)](#)
[![Version](https://img.shields.io/badge/Version-3.36-8A2BE2?style=for-the-badge)](#)
[![Author](https://img.shields.io/badge/Author-Clenix%20%2F%20Kahraman-111827?style=for-the-badge)](https://github.com/KahramanEdit)

</div>

---

## 📌 Overview

**RedMagic RGB Control Center** is a KernelSU / Magisk module for the **RedMagic 11 Pro (NX809J, Android 16)**.
It takes the LEDs away from the stock lighting app and gives you full control: every LED gets its own
colour, a smooth looping cycle runs on the chip itself, and everything is managed from a WebUI inside
the KernelSU manager.

> [!NOTE]
> Reported not working on RedMagic 11S Pro — the lighting hardware may differ.

---

## 🎯 Why I Built This

The stock app gives you a handful of scenes and one colour at a time. The hardware can do a lot more:

- The **9 LEDs** across the logo, the game text, both triggers and the four fan LEDs can be addressed
  **individually**.
- A **looping multi-colour cycle** is possible on the chip itself — so it doesn't blink, doesn't
  flicker and doesn't need the CPU to keep rewriting anything.
- Every LED can run **its own colour order**, so opposite LEDs never show the same colour at once.

This module exposes all of that in a simple panel.

---

## ✨ Features

| Feature | Description |
|---|---|
| **9 LEDs · 8 channels** | Logo, game text, left trigger, right trigger, fan top / right / bottom / left — tap one on the phone diagram and pick its colour |
| **Per-LED colours** | Each LED keeps its own colour; a shared palette of eight colours is one tap away |
| **Brightness** | 0 – 12 brightness slider |
| **Loop mode** | Start / stop the cycle, switch between fast and slow, and check the current status |
| **RGB Loop Panel** | A dedicated panel to set the colour **order** of every LED and pick the fan colours |
| **Flicker-free cycle** | The colour loop runs inside the LED chip — it is not rewritten by software, so there is no blinking and no flicker |
| **Fan rotation** | The four fan LEDs are offset so they show different colours on every step (a rotating look) |
| **Colour picker** | Preset swatches or a custom colour (hue / saturation / value) for the fan slots |
| **Screen-off & AOD** | Follows the screen state: lights stay off with the screen off (and don't get stuck dimmed under AOD) |
| **System scene priority** | Charging, music, calls and lighting scenes always win over notifications; notifications are the lowest priority |
| **Charging / music with screen off** | The whole cycle stays on for all LEDs when charging or playing music |
| **Persistent settings** | Colours, brightness, order and speed are restored after every reboot |
| **Liquid cooling pump** | The pump follows the lighting state — on while the LEDs are on, off when they are off |

---

## 🖼️ Screenshots

**Main panel — 9 LEDs, 8 channels: tap an LED and pick a colour**

![Main panel](screenshots/main_panel.jpg)

**Colour settings — per-LED colours, brightness and mode**

![Colour settings](screenshots/colour_settings.jpg)

**RGB Loop Panel — Body (logo, game text): colour order**

![Loop panel body](screenshots/loop_body.jpg)

**RGB Loop Panel — Triggers: colour order**

![Loop panel triggers](screenshots/loop_triggers.jpg)

**RGB Loop Panel — Fan: four LEDs × four colour slots**

![Loop panel fan](screenshots/loop_fan.jpg)

**Fan colour picker — custom colour (hue / saturation / value)**

![Colour picker](screenshots/colour_picker.jpg)

**Fan colour picker — preset swatches**

![Colour picker presets](screenshots/colour_picker_presets.jpg)

🎥 Demo video: [screenshots/demo.mp4](screenshots/demo.mp4)

---

## ⚙️ How It Works

- A small service and a guard run at boot. The guard watches the screen state and the system's
  lighting scenes (charging, music, calls, notifications) and decides when the module owns the LEDs
  and when it steps back.
- The colour cycle itself is a **preset animation on the LED chip**: one setup at boot and the chip
  rotates the colours by itself. No repeated writing, no flicker.
- The **RGB Loop Panel** lets you change the colour order per LED; the panel builds your custom set
  and keeps it across reboots, with a single press returning to the default layout.
- Colours, brightness, mode and speed are stored in the module's own config and survive reboots.

No system files are permanently modified. Disabling the module and rebooting returns the stock
behaviour.

---

## 🚀 Installation

1. Download the latest ZIP.
2. Open **KernelSU** (or Magisk / APatch) → **Modules**.
3. Tap **Install**, select the ZIP.
4. Reboot.
5. KernelSU → **Modules** → tap **RedMagic RGB Control Center** to open the WebUI.

### Using the panel

1. Tap an LED on the phone picture → pick a colour.
2. Set the **brightness** (0–12).
3. Start the **loop** and choose **fast** or **slow**.
4. Want your own order? Open **RGB Döngü Paneli** → **Gövde / Tetikler / Fan** → tap two boxes to
   swap, or use ◀ ▶ to shift → **Uygula**.
5. **Sıfırla** returns everything to the defaults.

---

## 🧪 Tested On

- RedMagic 11 Pro (NX809J) — REDMAGICOS 11, Android 16

---

## 📂 Repository Structure

```text
redmagic-rgb-cycle/
├── README.md
├── LICENSE
└── screenshots/
```

The module ZIP is attached to the Releases page.

---

## 🛠️ Context

```text
Device:    RedMagic 11 Pro (NX809J) · Android 16
Root:      KernelSU / Magisk / APatch
Interface: WebUI inside the module manager
Author:    Clenix / Kahraman
```

---

## ⚠️ Disclaimer & No Liability

**Use at your own risk.**

- This module interacts directly with low-level lighting hardware.
- Installation and use may result in hardware damage, software corruption, system instability, or LED failure.
- The developer is not responsible for any damage.
- This project is intended for educational and research purposes only, not for malicious use.

Always take a backup before installing.

> [!WARNING]
> Running the liquid cooling pump or the LEDs at maximum for long periods shortens their lifespan.
> Keep an eye on it if you use extreme settings all the time.

---

**Author:** Clenix / Kahraman ([KahramanEdit](https://github.com/KahramanEdit))
*Built on-device in Termux ARM64*

**Repository:** https://github.com/KahramanEdit/redmagic-rgb-cycle
