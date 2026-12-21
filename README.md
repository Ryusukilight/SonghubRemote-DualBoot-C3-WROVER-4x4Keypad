# 🎤 EBJRemote — SongHub 4x4 Videoke Remote (v7)

Unified **Wi-Fi WebSocket + Bluetooth HID** remote controller for **SongHub**, supporting **ESP32-C3** and **Classic ESP32** modules with a **4×4 Matrix Keypad** and **buzzer feedback**.

## ✨ Modes & Controls
- **Wi-Fi Only (0)**: Sends commands over WebSocket to your SongHub host.
- **Bluetooth Only (1)**: Acts as a BLE HID keyboard/media remote (`Videoke Remote` on C3, `EBJRemote` on Classic ESP32).
- **Dual Mode (2)**: Sends `0–9` digits over BLE HID while routing `A–D`, `X`, `#`, `*`, and web remote commands over Wi-Fi WebSocket; `C` and `X` clear local state, WS, and BLE digits.
- **AP + Web UI Always On**: Keeps the `EBJRemote` AP and web server active even in Bluetooth-only mode.
- **Boot Toggle**: Hold `*` briefly during boot to toggle BLE security mode (`PIN 123456` vs. Just Works).

## ⚡ Flashing (Download BIN + ESP32 Flasher — PC & Android)
1. Download the `.bin` for your board from this repository.
2. Connect your board via USB (on Android, use a data-capable OTG cable/adapter; on PC, install the USB-UART/CDC driver if needed).
3. **PC Flashing:** Open an ESP32 Flasher tool (such as ESP Flash Download Tool or `esptool`), select the downloaded `.bin`, set the offset to **`0x0`** (or **`0x10000`** if flashing app-only over an existing bootloader/partition table), and flash.
4. **Android Flashing:** Open an Android ESP32 Flasher app (supporting USB OTG), load the `.bin`, set the offset to **`0x0`** (or **`0x10000`** for app-only), and flash.

## 🔌 Wiring (4×4 Keypad & Buzzer)

### ESP32-C3 (`CONFIG_IDF_TARGET_ESP32C3`)
| Wire | Pin | Variable | Keys / Notes |
| :--- | :--- | :--- | :--- |
| Row 1 | GPIO 4 | `rowPins[0]` | `1`, `2`, `3`, `A` |
| Row 2 | GPIO 3 | `rowPins[1]` | `4`, `5`, `6`, `B` |
| Row 3 | GPIO 1 | `rowPins[2]` | `7`, `8`, `9`, `C` |
| Row 4 | GPIO 0 | `rowPins[3]` | `*`, `0`, `#`, `D` |
| Col 1 | GPIO 5 | `colPins[0]` | `1`, `4`, `7`, `*` |
| Col 2 | GPIO 6 | `colPins[1]` | `2`, `5`, `8`, `0` |
| Col 3 | GPIO 7 | `colPins[2]` | `3`, `6`, `9`, `#` |
| Col 4 | GPIO 10 | `colPins[3]` | `A`, `B`, `C`, `D` |
| Buzzer | GPIO 2 | `BUZZER_PIN` | Active buzzer feedback |

### Classic ESP32 (Non-C3)
| Wire | Pin | Variable | Keys / Notes |
| :--- | :--- | :--- | :--- |
| Row 1 | GPIO 13 | `rowPins[0]` | `1`, `2`, `3`, `A` |
| Row 2 | GPIO 12 | `rowPins[1]` | `4`, `5`, `6`, `B` |
| Row 3 | GPIO 14 | `rowPins[2]` | `7`, `8`, `9`, `C` |
| Row 4 | GPIO 27 | `rowPins[3]` | `*`, `0`, `#`, `D` |
| Col 1 | GPIO 26 | `colPins[0]` | `1`, `4`, `7`, `*` |
| Col 2 | GPIO 25 | `colPins[1]` | `2`, `5`, `8`, `0` |
| Col 3 | GPIO 33 | `colPins[2]` | `3`, `6`, `9`, `#` |
| Col 4 | GPIO 32 | `colPins[3]` | `A`, `B`, `C`, `D` |
| Buzzer | GPIO 19 | `BUZZER_PIN` | Active buzzer feedback |

## 🔐 Registration & Setup
1. Power on the board and connect to Wi-Fi AP **`EBJRemote`** (Password: **`EBJ12345`**).
2. Open **`http://192.168.4.1`** in your browser.
3. Copy your **HWID** (printed on the registration screen or `115200` Serial), send it to the developer for a v`88` key (`SONGHUB-LIC1|<HWID>|88`), enter **`OK88-...`**, and wait for reboot.
4. Configure your mode, Home Wi-Fi, and SongHub WebSocket host in the Web UI; for BLE, pair with **`Videoke Remote`** (C3) or **`EBJRemote`** (Classic ESP32).

## 👨‍💻 Developer
**Electronicsbuilds by ArnelJr** — [Facebook Page](https://www.facebook.com/Arneljreasybuild) · [Support](https://www.facebook.com/ryusukilight) · [GitHub](https://github.com/Ryusukilight)
