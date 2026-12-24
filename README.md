# Cyber Fishtank BLE Control

Web Bluetooth control page for the XIAO ESP32-S3 Cyber Fishtank (`CyberFishtank-XIAO`).

## Online Page
- **URL**: https://xmuiewst.github.io/cyber-fishtank-ble/
- **iPhone**: Open in **Bluefy** (free on App Store)
- **Android / Desktop**: Open in **Chrome** or **Edge**

## Features
- Upload custom pet images, animated GIFs, multi-image sequences, or sprite sheets (`CPET` v1 RGB565 + RLE + CRC32) directly over Bluetooth LE
- Configure 2.4 GHz WiFi credentials (stored locally on ESP32-S3 NVS)
- Configure & test AI API credentials (DeepSeek / OpenAI-compatible; key is masked in status replies)
- Remote control: page switch, pet interaction, brightness/sleep, rotation, prism mirror, and auto-carousel

100% client-side static HTML/JS with no external tracking or server-side secrets.
