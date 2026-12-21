<p align="center">
  <img src="assets/ruvkat_logo.jpg" alt="RUVKAT Logo" width="420">
</p>

<h1 align="center">RUVKAT</h1>
<p align="center"><strong>Modular Distributed Embedded Platform (ESP32-S3)</strong></p>

<p align="center">
  <a href="https://www.youtube.com/channel/UCczbhLW2da7raebt_-2JwBw">
    <img src="https://img.shields.io/badge/YouTube-Demos%20%26%20Devlogs-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube Channel">
  </a>
</p>

---

## Overview

**RUVKAT** is a custom, ground-up embedded operating environment for the ESP32-S3. Unlike monolithic single-purpose firmware, RUVKAT is engineered around strict modularity, true multitasking, and distributed hardware scaling.

The platform runs concurrent subsystems — RF diagnostics, real-time audio DSP, storage I/O, network services, and GUI — without blocking the interface, while scaling beyond single-MCU pin and bus limits via external slave nodes and hot-plug modules.

## System Architecture

```mermaid
flowchart TB
    subgraph MASTER["Master Node (ESP32-S3)"]
        UI["Declarative UI Engine"]
        BUS["Unified Command Bus (CmdMessageBus / CmdRouter)"]
        ARB["Radio & Bus Arbitrators (Wi-Fi / BLE / SD FSM)"]
        MODS["Toggleable Modules (Logic / Expansion / Net Services)"]
        UI <--> BUS
        BUS <--> ARB
        BUS <--> MODS
    end

    subgraph EXP["Distributed Expansion"]
        UART["UART Slave Nodes (ESP32 / ESP32-S3)<br/>Shared Core + Native RemoteUI Mounting"]
        ESPNOW["ESP-NOW Wireless Nodes<br/>Remote Telemetry & GPIO Control"]
        I2C["I2C / Hot-Plug Shields<br/>(Spectrometer, Sensors, Power)"]
    end

    MASTER <-->|"UartBridge / RemoteCanvas"| UART
    MASTER <-->|"EspNowMaster"| ESPNOW
    MASTER <-->|"I2C / ExpansionManager"| I2C
```

### Architectural Pillars

- **Distributed Expansion (Master–Slave):** Master and UART slave nodes share a common RUVKAT core. Connected slave menus transit directly into the master's UI (`RemoteUiBridge` / `RemoteCanvas`). Wireless expansion is handled via `ESP-NOW` cluster nodes.
- **True Concurrency & Arbitration:** Dedicated radio arbitrators (`WiFiArbitrator`, `BleArbitrator`), a fault-tolerant non-blocking SD state machine, and lock-free SPSC ring buffers allow parallel operations without UI freezes.
- **Unified Command Bus:** Decoupled `CmdMessageBus` and `CmdRouter` supporting local UI, serial, TCP, and Telegram bot control through a single protocol.
- **Isolated Radio Stacks:** Wi-Fi and BLE stacks operate as standalone subsystems; network services run cleanly on top of the radio layer.
- **Modular & Toggleable Core:** Hardware drivers, logic modules, and network services are independent and can be enabled or disabled per build. Logic modules run on top of hardware — including the ESP32-S3 itself — and encapsulate arbitrary functionality.
- **Declarative UI Engine:** Hardware-agnostic rendering pipeline with dynamic themes, tabbed views, real-time graphs, and live system telemetry.

## Hardware & UI Gallery

| Prototype Hardware | Audio DSP (FFT / Waterfall) |
| :---: | :---: |
| <img src="assets/proto_hw.jpg" alt="RUVKAT Hardware Prototype" width="380"> | <img src="assets/ui_audio.jpg" alt="Audio Spectrum Analyzer" width="380"> |
| **RF 2.4GHz Channel Diagnostics** | **Slave Node + Concurrency (Wi-Fi STA, BLE Scan, TG, TCP, ESP-NOW)** |
| <img src="assets/ui_rf.jpg" alt="RF Diagnostics" width="380"> | <img src="assets/ui_slave.jpg" alt="Slave Node and Multi-Protocol Concurrency" width="380"> |
| **FreeRTOS Concurrency Monitor** | **SD Health & Storage FSM** |
| <img src="assets/ui_tasks.jpg" alt="Task Manager" width="380"> | <img src="assets/ui_sd.jpg" alt="SD Health Monitor" width="380"> |

*Video demonstrations and hardware devlogs are published on the [RUVKAT YouTube Channel](https://www.youtube.com/channel/UCczbhLW2da7raebt_-2JwBw).*

## Hardware Requirements

| Tier | Components |
| :--- | :--- |
| **Mandatory** | `ESP32-S3` (with PSRAM), SD card storage, rotary encoder |
| **Recommended** | `INA3221` (multi-channel power & battery telemetry) |
| **Optional & Toggleable** | All other hardware modules (sensors, audio, expansion shields, slave MCUs) |

## Current Subsystem Scope

- **RF & Networking:** Wi-Fi modes (STA, AP, Promiscuous, Packet Capture to PCAP), BLE Observer/Peripheral/HID, ESP-NOW slave cluster control, built-in Telegram bot with full internal command access, and a lightweight TCP server (used instead of an HTTP/WebUI server to minimize SRAM overhead) for file transfers and remote commands in both AP and STA modes.
- **Audio DSP:** Native I2S DMA pipeline (`INMP441`), real-time FFT spectrum, waterfall, oscilloscope, SPL/dBA meter, VOX trigger, and WAV recording with AGC.
- **USB Host Input:** USB keyboard and mouse support (currently in PC passthrough mode).
- **Sensors & Expansion:** Climate, power telemetry (`INA3221`), IMU, RTC, I2C scanner, GPIO control, and hot-plug expansion modules (e.g., optical spectrometer).
- **Storage & Diagnostics:** Fault-tolerant SD manager with async recovery, file browser, crash recorder, and live FreeRTOS task/memory monitor.

*(Full module hierarchy is available in [`project_tree.txt`](./project_tree.txt).)*

## Extensibility Model

- **Native Modules:** New capabilities are structured as an expansion/I2C hardware layer + hardware driver + logic module with its command set + optional declarative UI layer.
- **SPI Peripherals via Slave Nodes:** External SPI transceivers are offloaded to a UART slave running the RUVKAT core (`ESP32` / `ESP32-S3`), which acts as an expansion module, mounts its UI into the master, and accepts commands over the central command bus (planned demos: `NRF24`, `CC1101`).

## Project Status

- **Codebase:** Closed-source during core architectural development.
- **Hardware:** Currently running on a multi-tier development prototype. Custom PCB design is planned after core OS stabilization.

## Disclaimer

All wireless, RF, and network capabilities demonstrated in this project are intended strictly for educational purposes, diagnostics, and auditing of privately owned hardware and networks.
