# EasyExtend S3
ESP32-S3-WiFi-Extender-NAT-Router

Firmware for ESP32‑S3 that connects to an existing WiFi network (STA) and creates a new WiFi network (AP) for your devices, routing traffic through the uplink using NAT (NAPT).

Important: this is **router/NAT extender mode (AP + STA)**, not a transparent Layer‑2 repeater/bridge.

## Antenna requirement (important)

For this to work well as an extender, you **MUST** use a high‑gain / external antenna upgrade.
Without it, it may still work at short range, but performance/range will usually be poor.

## What you get

- Default extender AP gateway IP: **192.168.4.1**
- Serial setup wizard (recommended for v1.0)
- Quiet hours (WiFi sleep schedule)
- WS2812 / NeoPixel LED status animations (brightness capped)

## Setup (v1.0 is Serial-only)

In v1.0, configuration is intended to be done via **Serial**.

### Arduino (recommended for v1.0)

1. Open `arduino/wifi_extender_arduino/wifi_extender_arduino.ino` in Arduino IDE.
2. Select board: typically **ESP32S3 Dev Module**.
3. Upload.
4. Open Serial Monitor @ `115200`.
5. Type `setup` and follow the wizard (scan → choose network → enter password → optional rename extender SSID → optional AP password → optional quiet hours → save & reboot).

Arduino docs: see `arduino/README_arduino.md`

### ESP-IDF (optional)

This repo also includes an ESP‑IDF implementation.
If you’re using ESP‑IDF, ensure NAPT is enabled in menuconfig:

- `Component config` → `ESP-NETIF` / `LWIP` → enable **NAPT** (wording varies by IDF version)

## Web interface status

The web interface is **not finished** for v1.0.
Use Serial setup.

## Notes / limitations

- Single‑radio relaying reduces throughput and can increase latency/jitter; placement matters.
- This does not transparently extend your LAN like commercial repeaters; clients behind the extender are usually on a different subnet.

## License

This project is licensed under the **PolyForm Noncommercial License 1.0.0**.

- Noncommercial use only (no selling)
- Attribution required
- Keep `LICENSE` and `NOTICE` when redistributing
