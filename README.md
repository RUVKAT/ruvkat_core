<p align="center">
  <img src="assets/ruvkat_logo.jpg" alt="RUVKAT Logo" width="420">
</p>

<h1 align="center">RUVKAT</h1>
<p align="center"><strong>Modular Distributed Embedded Platform (ESP32-S3)</strong></p>

---

## Overview

**RUVKAT** is a custom, ground-up embedded operating environment for the ESP32-S3. Unlike monolithic single-purpose firmware, RUVKAT is engineered around strict modularity, true multitasking, and distributed hardware scaling.

The platform is designed to run concurrent subsystems (RF diagnostics, real-time audio DSP, storage I/O, network services, and GUI) without blocking the interface, while allowing virtually unlimited expansion through external slave microcontrollers and hot-plug hardware modules.

## Architectural Pillars

* **Distributed Expansion (Master–Slave):** Connect additional MCUs over UART (`UartBridge`) or wirelessly via `ESP-NOW`. Connected nodes can dynamically mount their own interfaces directly into the master's UI (`RemoteUiBridge` / `RemoteCanvas`).
* **True Concurrency & Arbitration:** Dedicated radio arbitrators (`WiFiArbitrator`, `BleArbitrator`), non-blocking SD state machine, and lock-free SPSC ring buffers allow parallel operations without UI freezes.
* **Unified Command Bus:** Decoupled `CmdMessageBus` and `CmdRouter` supporting local UI, serial, TCP, and remote bot control through a single protocol.
* **Modular & Extensible Core:** Clean separation between hardware drivers, logic modules, hot-plug expansion modules, and network services. New capabilities are added as isolated modules without modifying the core.
* **Declarative UI Engine:** Hardware-agnostic rendering pipeline with dynamic themes, tabbed pages, graphs, and live system telemetry.

## Current Subsystem Scope (Expanding)

The platform is under active development. Current working domains include:
* **RF & Networking:** Wi-Fi modes (STA, AP, Promiscuous, Packet Capture to PCAP), BLE Observer/Peripheral/HID, ESP-NOW cluster control, TCP Client/Server, Telegram bot integration.
* **Audio DSP:** Native I2S DMA pipeline (INMP441), real-time FFT spectrum, waterfall, oscilloscope, SPL/dBA meter, VOX trigger, and WAV recording with AGC.
* **Sensors & Expansion:** Climate, power telemetry (INA3221), IMU, RTC, I2C scanner, GPIO control, and hot-plug expansion modules (e.g., optical spectrometer).
* **Storage & Diagnostics:** Fault-tolerant SD manager with async recovery, file browser, crash recorder, and live FreeRTOS task/memory monitor.

*(Full module hierarchy is available in [`project_tree.txt`](./project_tree.txt).)*

## Project Status

* **Codebase:** Closed-source during core architectural development.
* **Hardware:** Currently running on a multi-tier development prototype. Custom PCB design is planned after core OS stabilization.

## Disclaimer

All wireless, RF, and network capabilities demonstrated in this project are intended strictly for educational purposes, diagnostics, and auditing of privately owned hardware and networks.
