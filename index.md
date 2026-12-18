<meta name="google-site-verification" content="6cTJp2DBYF7RuYWemW2WGZSDvu_SfCjO6vMCOoxKfpY" />
# Awesome ESP32-S3 Firmwares [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of custom firmwares, operating systems, and ready-to-flash projects for popular ESP32-S3 development boards.

[![ESP32](https://img.shields.io/badge/chip-ESP32_S3-red)](https://www.espressif.com/en/products/socs)
[![Framework](https://img.shields.io/badge/framework-ESP--IDF%20%7C%20Arduino-blue)](#firmware--sdks)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)
[![Lint](https://github.com/nouritto/Awesome-ESP32-S3-Firmwares/actions/workflows/main.yml/badge.svg)](https://github.com/nouritto/Awesome-ESP32-S3-Firmwares/actions/workflows/main.yml)

Focuses on board-specific builds and hardware-verified ports for the **Waveshare ESP32-S3-Touch-AMOLED-2.06**, **Waveshare ESP32-S3-GEEK**, **ESP32-S3 MUMA**, and **ESP32-S3-WROOM** modules.

## Contents

- [Waveshare ESP32-S3-Touch-AMOLED-2.06](#waveshare-esp32-s3-touch-amoled-206)
  - [Device Overview](#device-overview)
  - [Projects & Examples](#projects--examples)
- [ESP32-S3 MUMA & AI Boxes](#esp32-s3-muma--ai-boxes)
- [Waveshare ESP32-S3-GEEK](#waveshare-esp32-s3-geek)
- [ESP32-S3-WROOM & General DevKits](#esp32-s3-wroom--general-devkits)
- [Flashing & Development Tools](#flashing--development-tools)

## Waveshare ESP32-S3-Touch-AMOLED-2.06

### Device Overview

The ESP32-S3-Touch-AMOLED-2.06 is a high-performance, wearable watch-style development board designed by Waveshare. Based on the ESP32-S3R8 microcontroller, it integrates a 2.06inch capacitive touch AMOLED display, a 6-axis IMU, an RTC, an audio codec, power management, and a TF card slot. It comes with a custom case and a detachable strap, making it ideal for wearable device prototyping, functional verification, and interactive application development.

Official links: [Website](https://www.waveshare.com/) · [Store](https://www.waveshare.com/esp32-s3-touch-amoled-2.06.htm) · [Docs](https://docs.waveshare.com/ESP32-S3-Touch-AMOLED-2.06)

| Spec | Details |
|------|---------|
| **MCU** | ESP32 S3 |
| **Flash / PSRAM** | 32 MB / 8 MB |
| **Display** | CO5300 2.06" AMOLED 410x502 |
| **Touch** | FT3168 |
| **IMU** | QMI8658C, 6-axis (Accelerometer + Gyroscope) |
| **RTC** | PCF85063ATL |
| **Audio Codec** | ES8311 (speaker with pa) |
| **Microphone** | ES7210 (2 mics) |
| **Memory** | Micro SD slot |
| **Power** | AXP2101 |

## Official Resources

### Official Firmware
- [Firmware](https://docs.waveshare.com/ESP32-S3-Touch-AMOLED-2.06/Instructions-For-Use) - Factory firmware.

### Board Support Packages

- [waveshare/esp32_s3_touch_amoled_2_06](https://components.espressif.com/components/waveshare/esp32_s3_touch_amoled_2_06) - ESP-IDF board support package.

## Projects & Examples

### Official Examples
- [Waveshare Official Examples](https://github.com/waveshareteam/ESP32-S3-Touch-AMOLED-2.06) - Official ESP-IDF and Arduino demos, schematics, and factory firmware images.

### Community Projects

- [S3Watch Custom Firmware](https://github.com/shadowdark242-dev/waveshare-esp32-s3-touch-amoled-2.06-custom-firmware) - Feature-rich smartwatch OS with Wi-Fi SD file transfer, Always-On Display, and custom wallpapers.
- [Waveshare AMOLED Smartwatch](https://github.com/robin3951/waveshare_amoled_smartwatch) - ESP-IDF and LVGL smartwatch firmware supporting notifications and step tracking via the Chronos BLE protocol.
- [Chronos Navio](https://github.com/fbiego/chronos-navio) - Navigation-focused smartwatch UI built with LVGL for ESP32-S3 displays.
- [ESP32Watch MicroPython](https://github.com/turfptax/ESP32Watch) - Pure MicroPython weather watch face with drivers for the CO5300 display, FT3168 touch, and AXP2101 PMIC.
- [Launcher](https://github.com/bmorcelli/Launcher) - Firmware Launcher for ESP32 boards.
- [Picoware](https://github.com/jblanked/Picoware) - Custom firmware for PicoCalc, Cardputer ADV, Flipper Zero, POOM, and other ESP32/Raspberry Pi Pico devices.
- [Tactility](https://github.com/TactilityProject/Tactility) - Modular operating system for ESP32 devices with official support for the Waveshare 2.06 AMOLED.
- [V OS](https://volosprojects.net) - A small retro desktop for ESP32-S3 boards with a screen.
- [Waveshare Watch Rs](https://github.com/infinition/waveshare-watch-rs) - 100% Rust `no_std` smartwatch firmware.
- [Waveshare Watch RS](https://github.com/cspeer1978/waveshare-watch-rs) - 100% Rust `no_std` Rust smartwatch firmware written specifically for the 2.06 AMOLED board.

## ESP32-S3 MUMA & AI Boxes

### Device Overview

The ESP32-S3 MUMA is a compact, pocket-sized AI voice assistant and IoT development board built around the ESP32-S3-WROOM-1-N16R8 module. It comes in a pre-assembled enclosure with a 1.54-inch IPS LCD (available in touch and non-touch variants), onboard microphone, speaker, microSD slot, and battery charging support—making it a popular target for XiaoZhi AI voice chat firmwares.

Reference links: [Spotpear Wiki](https://spotpear.com/wiki/ESP32-S3-AI-1.54-inch-LCD-Display-TouchScreen-N16R8-muma-DeepSeek.html) · [XiaoZhi Technical Specs](https://xiaozhi.dev/en/docs/esp32/technical-specs/)

| Spec | Details |
| :--- | :--- |
| **MCU** | ESP32-S3-WROOM-1-N16R8 (Dual-core Xtensa LX7, up to 240 MHz) |
| **Flash / PSRAM** | 16 MB / 8 MB (Octal SPI) |
| **Display** | ST7789 1.54" IPS LCD, 240×240 (Touch & Non-touch variants) |
| **Audio Input** | Onboard digital MEMS microphone (I2S) |
| **Audio Output** | Onboard speaker + amplifier |
| **Memory** | Micro SD (TF) card slot |
| **Wireless** | 2.4 GHz Wi-Fi (802.11 b/g/n) + Bluetooth 5 (LE) |
| **Power** | USB Type-C + 3.7V Li-Po battery support with charging indicator |
| **Controls** | Power button + Wake/Boot button |

## Projects & Examples

- [Xiaozhi ESP32](https://github.com) - Open-source AI voice chatbot firmware supporting real-time speech interaction and wake-word detection.

## Waveshare ESP32-S3-GEEK

### Device Overview

The ESP32-S3-GEEK is a USB-dongle style development board designed by Waveshare for hardware debugging, protocol exploration, and wireless USB tools. Based on the ESP32-S3RH2 chip, it integrates a male USB-A connector, a 1.14-inch IPS LCD screen, a microSD card slot, and exposed UART, I2C, and GPIO headers inside a white plastic enclosure.

Official links: [Website](https://www.waveshare.com/esp32-s3-geek.htm) · [Docs](https://docs.waveshare.com/ESP32-S3-GEEK) · [Schematic](https://files.waveshare.com/wiki/ESP32-S3-GEEK/ESP32-S3-GEEK-Schematic1.pdf)

| Spec | Details |
| :--- | :--- |
| **MCU** | ESP32-S3RH2 (Dual-core Xtensa LX7, up to 240 MHz) |
| **Flash / PSRAM** | 16 MB / 2 MB |
| **Display** | ST7789 1.14" IPS LCD, 240×135 (65K colors) |
| **USB Interface** | Onboard USB-A male port (Native USB / Serial / JTAG) |
| **Expansion Ports** | 3-pin UART (`RX:44, TX:43`), 4-pin I2C (`SDA:16, SCL:17`), 3-pin GPIO (`13, 14, 6`) |
| **Memory** | Micro SD (TF) card slot |
| **Wireless** | 2.4 GHz Wi-Fi (802.11 b/g/n) + Bluetooth 5 (LE) |
| **Controls** | BOOT button (`GPIO0`) |

## Projects & Examples

- [Waveshare ESP32-S3-GEEK Official Repo](https://github.com/waveshareteam/ESP32-S3-GEEK) - Official Arduino, ESP-IDF, and MicroPython examples including wireless USB flash drive demos.
- [USB Army Knife](https://github.com/i-am-shodan/USBArmyKnife) - Multi-purpose USB security and automation toolkit with prebuilt support for the ESP32-S3-GEEK.
- [Dolos ESP32-S3-GEEK](https://github.com/at0m-b0mb/Dolos-ESP32-S3-GEEK) - Safety-gated USB-HID payload runner with on-screen controls and web-based flashing.
- [ESP32 Bit Pirate](https://github.com/geo-tp/ESP32-Bit-Pirate) - Bus Pirate-inspired hardware debugging and protocol sniffer firmware with a dedicated GEEK build.
- [ESP32 NAT Router](https://github.com/nouritto/esp32-s3-geek-nat-router) - ESP32 NAT Router firmware customized for the Waveshare ESP32-S3-GEEK.

## ESP32-S3-WROOM & General DevKits

*Universal firmwares compatible with standard ESP32-S3-WROOM-1/2 modules.*

- [ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder) - Suite of Wi-Fi and Bluetooth testing tools for ESP32-S3 hardware.
- [ESP32 NAT Router](https://github.com/martin-ger/esp32_nat_router) - An AI-enabled NAT Router/Firewall for the ESP32.
- [MicroPython](https://github.com) - Lean Python 3 implementation for microcontrollers with full Octal-SPI PSRAM support on ESP32-S3.
- [ESPHome](https://github.com) - YAML-configured firmware system for seamless Home Assistant integration.
- [ESPectre](https://github.com/francescopace/espectre) - Wi-Fi motion sensing platform for ESP32.

## Flashing & Development Tools

- [ESPConnect](https://thelastoutpostworkshop.github.io/ESPConnect/) - Browser-based tool to inspect partitions, manage filesystems, and flash `.bin` files via WebSerial.
- [esptool](https://espressif.github.io/esptool-js/) - Official Espressif Python command-line utility for flashing and reading chip metadata.
- [ESP Web Tools](https://esphome.github.io/esp-web-tools/) - Browser-based firmware installer for hosting one-click web flashers on GitHub Pages.

## Contribute

Contributions welcome! Read the [contribution guidelines](contributing.md) first.
