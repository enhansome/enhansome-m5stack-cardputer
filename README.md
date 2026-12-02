# Awesome M5Stack Cardputer with stars

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<img src="m5stack cardputer.jpg" alt="m5stack cardputer" width="400">

M5Stack Cardputer is a S3 Stamp cheap ($30) and complete mini computer in a credit-card size, weighing 92.8g.\
[Official website](https://shop.m5stack.com/products/m5stack-cardputer-with-m5stamps3-v1-1) | [Docs](https://docs.m5stack.com/en/core/Cardputer)

Cardputer Reddit Community: <https://www.reddit.com/r/CardPuter>\
An Unofficial Cardputer Discord Server: <https://discord.gg/zuzSVDgxvx>\
Unofficial Cardputer Development Reference Manual: <https://cardputer.free.nf/>

## Specs

### Processor

From ESP32-S3Fn8 ([Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf)):

* Dual 32bit Xtensa LX7 cores running up to **240Mhz**
* RISC-V Ultra Low Power Co-processor
* ULTRA LOW Deep Sleep Current

### Memory

* 128-bit data bus and SIMD commands
* 384 KB ROM - for booting and core functions
* 512 KB SRAM - for data and instructions, running at a configurable frequency of up to 240 MHz
* 16 KB SRAM in RTC - can retain data in Deep-sleep mode
* 4 Kbit eFuse - reserved for user data, such as encryption key and device ID
* 8 MB Flash
* SPI, Dual SPI, Quad SPI, Octal SPI, QPI and OPI interfaces that allow connection to multiple flash and external RAM

### Devices/Resources

* Bluetooth: 5.0, BLE + Bluetooth Mesh
* Wi-Fi: 802.11b/g/n 2.4Ghz
* Display: ST7789V2 - IPS LCD, 1,14", 240px x 135px
* Battery: internal 120mAh + 1400mAh (in the base) lithium battery
* 1 TF-Card (MicroSD) slot
* 1 USB-C OTG in/out
* 1 Grove 1 x HY2.0-4P input/output
* 4x14 Keyboard: 56 keys, QWERTY type, ortholinear with tactile click switches
* Infrared G44 ∠0° : 410cm, < 90° : 66cm, < 45° : 170cm
* Digital MEMS Microphone PDM-MIC SPM1423
* Sound: I2S-Speaker NS4168 - 8Ω@1W
* 2 magnets on the back to stick it somewhere metallic
* It comes with a little hexagonal screwdriver to open it
* Dimensions: 85mm x 54mm x 19.7mm
* Operating Current: IR transmission mode: DC-4.2V/148.07mA | Key mode: DC-4.2V/138.93mA
* Sleep Current: DC-4.2V @ 0.15uA
* Product Weight: 90g

**Note: no builtin NFC, RFID, Vibration, IMU, GNS, SubGhz or LoRa modules**

***

## Pre-installed apps

* Wi-Fi Scanner
* Audio recorder
* ESP Chat - to communicate with other cardputers or similars
* IR remote data send manually
* Pika Python REPL
* Set WiFi
* Timer
* Keyboard (USB or Bluetooth) connector

These builtin apps can be found at: <https://github.com/m5stack/M5Cardputer-UserDemo> ⭐ 368 | 🐛 1 | 🌐 C | 📅 2026-11-05

## Community Apps

### Launchers

* [M5 Launcher](https://github.com/bmorcelli/Launcher) ⭐ 2,452 | 🐛 22 | 🌐 C++ | 📅 2026-12-01 - App launcher for M5StickC, M5StickC Plus, M5StickC Plus 2 and M5Cardputer
  * [250+ prebuilt binaries](https://bmorcelli.github.io/Launcher/catalog.html)
  * [Laucher website](https://bmorcelli.github.io/Launcher/)
* [MicroHydra Launcher](https://github.com/echo-lalia/MicroHydra) ⭐ 331 | 🐛 20 | 🌐 Python | 📅 2026-10-31
  * [MicroHydra Apps](https://github.com/echo-lalia/MicroHydra-Apps) ⭐ 86 | 🐛 3 | 🌐 Python | 📅 2026-09-09
  * [HydraMenu app](https://github.com/Gabriel-F-Sousa/HydraMenu) ⭐ 4 | 🐛 0 | 🌐 Python | 📅 2024-04-01
  * [PicoChat Client](https://github.com/PixelDud/CardPuter-PicoChat) To use with MicroHydra
* [BerylliumOS](https://github.com/beryllium-org/OS) ⭐ 331 | 🐛 3 | 🌐 Python | 📅 2026-12-02 - Another Micro OS for Cardputer
* [PyDOS + PyBASIC](https://github.com/RetiredWizard/PyDOS) ⭐ 186 | 🐛 0 | 🌐 Python | 📅 2026-02-05
* [NucleoOS](https://github.com/indecenti/NucleoOs) ⭐ 131 | 🐛 1 | 🌐 C | 📅 2026-11-23 - Full OS for Cardputer and Cardputer ADV (one image): native launcher with 50+ apps and games, a web desktop served to your browser, an offline AI assistant and Game Boy / Game Gear emulators. Installs from the browser or M5Launcher
* [Simple App Launcher for Cardputer](https://github.com/shikarunochi/CardputerSimpleLaucher) ⭐ 62 | 🐛 0 | 🌐 C++ | 📅 2023-11-06
* [HydraOS](https://github.com/WauHundeland/HydraOS) ⭐ 27 | 🐛 0 | 🌐 C | 📅 2024-07-22 - Micro OS for Cardputer
* [Saitama](https://github.com/868meshbot/Saitama/) ⭐ 19 | 🐛 0 | 🌐 C++ | 📅 2026-11-17 - Fully offgrid meshcore messenger t-deck for Cardputer ADV

### Cybersecurity Related

* [Cardputer Marauder ESP32](https://github.com/justcallmekoko/ESP32Marauder) ⭐ 13,308 | 🐛 203 | 🌐 C++ | 📅 2026-12-02
* [Bruce](https://github.com/pr3y/Bruce) ⭐ 7,502 | 🐛 287 | 🌐 C++ | 📅 2026-11-27
* [ESP32 Bus Pirate](https://github.com/geo-tp/ESP32-Bus-Pirate) ⭐ 6,467 | 🐛 32 | 🌐 C++ | 📅 2026-12-01
* [Evil-M5Project](https://github.com/7h30th3r0n3/Evil-M5Project) ⭐ 2,979 | 🐛 19 | 🌐 C++ | 📅 2026-12-02
* [M5 Stick NEMO](https://github.com/n0xa/m5stick-nemo) ⭐ 1,340 | 🐛 9 | 🌐 C | 📅 2026-07-15 - Hacking tools for cardputer
* [M5PORKCHOP](https://github.com/0ct0sec/M5PORKCHOP) ⭐ 989 | 🐛 39 | 🌐 C++ | 📅 2026-10-06
* [BadCard](https://github.com/VoidNoi/BadCard) ⭐ 159 | 🐛 3 | 🌐 C++ | 📅 2025-03-30 - BadUSB for Cardputer with DuckyScript support and customizable payloads
* [Palnagotchi](https://github.com/viniciusbo/m5-palnagotchi) ⭐ 82 | 🐛 3 | 🌐 C++ | 📅 2026-01-28
* [433Mhz sniffer](https://github.com/bmorcelli/io433) ⭐ 51 | 🐛 0 | 🌐 C++ | 📅 2024-11-07

### Game Related

* [Cardputer Game Station Emulators](https://github.com/geo-tp/Cardputer-Game-Station-Emulators) ⭐ 270 | 🐛 16 | 🌐 C | 📅 2026-06-01 - Emulator for cardputer that supports ten different consoles
* [Gameboy emulator](https://github.com/Mr-PauI/Gameboy-Enhanced-Firmware-m5stack-cardputer-) ⭐ 94 | 🐛 2 | 🌐 C | 📅 2026-11-26
* [Gameboy Emulator Port of Peanut-GB by matthew-5pl](https://github.com/matthew-5pl/gb_cardputer) ⚠️ Archived | [By yonxji](https://github.com/yongxji/cardputer-gameboy-emu) | [By Mr-Paul](https://github.com/Mr-PauI/Gameboy-Enhanced-Firmware-m5stack-cardputer-) ⭐ 94 | 🐛 2 | 🌐 C | 📅 2026-11-26 | By geo-tp (see next on the list)
* [Math Game](https://github.com/seanbutler/M5CardputerMathGame) ⭐ 36 | 🐛 0 | 🌐 C++ | 📅 2024-03-24
* [Tamaputer Tamagotchi P1 Emulator](https://github.com/mindovermiles262/tamaputer) ⭐ 30 | 🐛 1 | 🌐 C++ | 📅 2026-08-29
* [Cave-Mine](https://github.com/question-and-answer/cave-mine-cardputer-alpha1) ⭐ 26 | 🐛 0 | 🌐 C++ | 📅 2026-03-18
* [Hotspot Arcade](https://github.com/genkigenki/hotspot-arcade-cardputer) ⭐ 18 | 🐛 0 | 🌐 C | 📅 2026-09-04 - Several offline party games your guests play from their phones
* [Anarch Game port from ESPBoy](https://github.com/TheBricktop/Anarch-Cardputer) ⭐ 15 | 🐛 0 | 🌐 C | 📅 2026-11-18
* [Sun Rider Game](https://github.com/Treblewolf/M5Cardputer-Sun-Rider) ⭐ 13 | 🐛 0 | 🌐 C++ | 📅 2025-04-17
* [Some games experiments](https://github.com/polyphasicdevs/Cardputer-experiments) ⭐ 13 | 🐛 0 | 🌐 C++ | 📅 2024-02-14
* [Classic Snake Game](https://github.com/ostaquet/M5Snake/tree/master/src/M5Snake) ⭐ 12 | 🐛 0 | 🌐 C++ | 📅 2021-05-01
* [DOOM port](https://github.com/Logimancer/Cardputer-doom) ⭐ 11 | 🐛 0 | 📅 2023-07-11 - Yes, of course we have Doom
* [TinyKnight Game](https://github.com/foopod/tinyKnight) ⭐ 10 | 🐛 1 | 🌐 Python | 📅 2024-02-15
* [Conway's Game of Life](https://github.com/Mystereon/CardLife) ⭐ 7 | 🐛 0 | 🌐 C | 📅 2025-05-15

### Misc.

* [Universal remote control](https://github.com/geo-tp/Ultimate-Remote) ⭐ 247 | 🐛 2 | 🌐 C++ | 📅 2026-10-30
* [Cardputer WebRadio](https://github.com/cyberwisk/M5Cardputer_WebRadio) ⭐ 137 | 🐛 1 | 🌐 C++ | 📅 2026-08-15
* [Lora Chat App](https://github.com/nonik0/CardputerLoRaChat) ⭐ 127 | 🐛 2 | 🌐 C++ | 📅 2024-12-03
* [MiniAcid](https://github.com/urtubia/miniacid) ⭐ 120 | 🐛 13 | 🌐 C++ | 📅 2026-02-10
  * [Demo site](https://miniacid.mrbook.org)
* [Audio Stream Server](https://github.com/geo-tp/M5Cardputer-Audio-Stream-Server) ⭐ 115 | 🐛 4 | 🌐 C | 📅 2025-08-12
* [Rust firmware hal and examples](https://github.com/Kezii/Rust-M5Stack-Cardputer) ⭐ 73 | 🐛 0 | 🌐 Rust | 📅 2024-03-27
* [PDAputer](https://github.com/nishad2m8/PDAputer) ⭐ 67 | 🐛 3 | 🌐 C | 📅 2026-03-25
* [SSH Client By aat440z](https://github.com/aat440hz/SSHClient-M5Cardputer) ⭐ 64 | 🐛 3 | 🌐 C++ | 📅 2023-12-30 | [By fernandofatech](https://github.com/fernandofatech/M5Cardputer-SSHClient) ⭐ 70 | 🐛 1 | 🌐 C++ | 📅 2026-09-29 | [By SUB0PT1MAL](https://github.com/aat440hz/SSHClient-M5Cardputer) ⭐ 64 | 🐛 3 | 🌐 C++ | 📅 2023-12-30
* [Volos Cardputer TV Remote](https://github.com/VolosR/M5CardRemote/) ⭐ 58 | 🐛 0 | 🌐 C | 📅 2023-12-15
* [ESP Console Emulator Server](https://github.com/IncursioHack/ESP-Game-Server) ⭐ 51 | 🐛 3 | 🌐 JavaScript | 📅 2024-04-29
* [M5CardForth - Forth Programming Language for Cardputer](https://github.com/ryu10/M5CardForth) ⭐ 48 | 🐛 5 | 🌐 C++ | 📅 2026-04-07
* [HID Bluetooth Keyboard](https://github.com/Gitshaoxiang/M5Cardputer-BLE-HID-Keyboard) ⭐ 30 | 🐛 1 | 🌐 C | 📅 2023-10-12
* [M5Cardputer C64 Emulator](https://github.com/iele/M5Cardputer-C64-Emulator) ⭐ 25 | 🐛 0 | 🌐 C++ | 📅 2024-08-22
* [Weather App](https://github.com/qubiX00/weather-cardputer) ⭐ 24 | 🐛 0 | 🌐 C++ | 📅 2024-02-17
* [Telnet Client](https://github.com/aat440hz/TelnetClient-M5Cardputer) ⭐ 23 | 🐛 0 | 🌐 C++ | 📅 2023-12-30
* [AI Gadget assistant for Cardputer](https://github.com/jeftheone/M5CardputerAIWiFiConnection) ⭐ 21 | 🐛 0 | 🌐 C++ | 📅 2024-04-14
* [User Demo extended with some more apps](https://github.com/JohnZ03/M5Cardputer-UserDemo) ⭐ 19 | 🐛 0 | 🌐 C | 📅 2024-01-30
* [Catputer](https://github.com/m0rg0t/catputer) ⭐ 14 | 🐛 2 | 🌐 C++ | 📅 2026-11-29 - Offline lofi radio for Cardputer ADV: composes music on the device while a pixel-art cat reads in its room
  * [Demo site](https://m0rg0t.github.io/catputer/)
* [Simple StopWatch](https://github.com/qubiX00/stopwatch-cardputer) ⭐ 11 | 🐛 0 | 🌐 C++ | 📅 2024-02-16
* [Eliza Chatbot](https://github.com/Layer812/cardputer_eliza) ⭐ 9 | 🐛 0 | 🌐 Python | 📅 2024-07-21
* [M5Cardputer WebRadio Dutch version](https://github.com/rolandbreedveld/M5Cardputer_WebRadio_Dutch/) ⭐ 7 | 🐛 1 | 🌐 C++ | 📅 2024-07-26
* [Fake Windows XP UI](https://github.com/prashantkamdar/M5StickCPLUS.fakeWinXP) ⭐ 6 | 🐛 0 | 🌐 C | 📅 2022-01-01
* [MDX (mxdrv) file Player for Cardputer](https://github.com/Layer812/mdxPC) ⭐ 4 | 🐛 0 | 🌐 C | 📅 2025-10-26
* [VGM Player for Cardputer](https://github.com/Layer812/vgmPC) ⚠️ Archived
* [Cardputer Code Space OS](https://github.com/XxYouDeaDPunKxX/Cardputer-CodeSpace-Os) ⭐ 2 | 🐛 0 | 🌐 C++ | 📅 2026-11-13 - Cardputer ADV remote desktop client for a real desktop Linux environment hosted on GitHub Codespaces. Uses an external 2.8" touch TFT for the desktop and the built-in screen for controls. Work in progress.
* [Cardputer ADV + WeAct USB Display](https://github.com/XxYouDeaDPunKxX/cardputer-adv-weact-usb-display) ⭐ 1 | 🐛 0 | 🌐 C++ | 📅 2026-11-13 - Arduino library, demo and ready-to-flash firmware for controlling a WeAct FS V1 USB-C 0.96" display, including rotation, brightness control and motion-reactive RGB565 animations.
* [PocketPedia](https://github.com/Reytian/pocketpedia) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-28 - Offline English Wikipedia for Cardputer ADV: all 7.25 million articles on a microSD card, with title search, short AI-written summaries, Today in history and Surprise me
  * [Prebuilt database (10.8 GB)](https://huggingface.co/datasets/Reytian/pocketpedia-enwiki-20261101)

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-02._
