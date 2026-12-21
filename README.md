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
