# MyOS — Embedded Operating System for ESP32

**MyOS** is a personal embedded systems project focused on developing a lightweight, menu-driven operating system-like environment for the ESP32-S3 microcontroller.

The project explores how fundamental operating system concepts, user interfaces, hardware interaction and basic system utilities can be implemented on resource-constrained embedded hardware.

Rather than being a traditional desktop operating system, MyOS is an experimental microcontroller-based environment designed to provide an interactive experience through a small OLED display and physical input controls.

## Overview

MyOS runs on an ESP32-S3 development board and provides a graphical menu interface for accessing different applications and system functions.

The project has evolved through multiple iterations, with each version exploring different approaches to interface design, input handling and embedded software development.

## Features

- **Graphical User Interface** — menu-driven interface displayed on a 128×64 OLED screen.
- **Application Menu** — navigation between built-in applications and utilities.
- **Input Handling** — physical controls for menu navigation and interaction.
- **File Management** — experimental file storage and interaction using the onboard flash filesystem.
- **Calculator** — basic mathematical operations.
- **Text Editor** — a simple text editing environment.
- **Games** — lightweight applications designed for the embedded platform.
- **Wi-Fi Connectivity** — basic wireless network functionality.
- **System Settings** — interface for accessing configuration options.
- **Hardware Integration** — direct interaction with peripherals connected to the microcontroller.

## Hardware

The project is designed around the following hardware:

| Component | Description |
|---|---|
| Microcontroller | ESP32-S3 |
| Development Board | Waveshare ESP32-S3R2 |
| Processor | 240 MHz |
| Flash Memory | 16 MB |
| Display | 128×64 OLED |
| Display Interface | I²C |
| Input | Analog joystick / physical controls |
| Audio | Buzzer |

## Technologies

- **C/C++** — embedded application development.
- **Arduino IDE** — development and firmware compilation.
- **ESP32 Arduino Core** — microcontroller programming environment.
- **Adafruit SSD1306** — OLED display control.
- **I²C** — communication with external peripherals.
- **LittleFS** — flash-based file storage.

## Project Structure

The repository contains different development iterations:

```text
MyOS/
├── v1
└── v2
```

Each version represents a separate stage of the project's development.

## Development Goals

MyOS is an ongoing learning project with an emphasis on understanding the relationship between software and hardware.

The main areas explored during development include:

- Embedded C/C++ programming.
- Microcontroller architecture and hardware limitations.
- Communication protocols and peripheral integration.
- Graphical interfaces for resource-constrained devices.
- Input processing and event handling.
- Flash memory and persistent data storage.
- Modular application design.

## Future Improvements

Potential areas for further development include:

- Improving the application architecture.
- Expanding file management capabilities.
- Implementing more system utilities.
- Improving memory management.
- Expanding hardware support.
- Refining the user interface and navigation system.

## Disclaimer

MyOS is an experimental personal project developed for educational purposes. It is not a full-featured operating system and does not aim to replace traditional desktop or embedded operating systems.

The project is primarily an exploration of embedded programming, hardware integration and operating system-inspired functionality on the ESP32-S3 platform.

---

**Author:** [kurunukoleh](https://github.com/kurunukoleh)

**Repository:** [github.com/kurunukoleh/MyOs](https://github.com/kurunukoleh/MyOs)
