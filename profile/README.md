<p align="center">
  <img src="https://raw.githubusercontent.com/esp-rollerbaan/.github/main/profile/assets/esp-rollerbaan-logo.png" width="760" alt="ESP-Rollerbaan — ESP-based control for ski roller slopes">
</p>

<p align="center">
  <strong>Modular ESP32 control for ski roller slopes.</strong><br>
  ESP-IDF · FreeRTOS · Modbus RTU · LVGL 9 · ESP-NOW integration
</p>

## The project

ESP-Rollerbaan brings machine control, touchscreen operation and wireless remotes
into a shared firmware architecture. Each installation selects a drive profile
and maps its available devices to functions such as belt speed, water and slope
adjustment.

The same controller logic serves different boards and installation types:

- **Direct Modbus drive control**, including the Lenze SMD implementation.
- **Analog speed control**, using a Modbus-to-0–10 V module with relay control
  and digital feedback, including the TECO CV730 22 kW analog profile.
- **Relay retrofits**, connecting to an existing drive's Start, Stop, Speed Up
  and Speed Down interfaces.

## Hardware projects

| Device | Hardware | Purpose |
| --- | --- | --- |
| [mA](https://github.com/esp-rollerbaan/Master-WaveShare-ESP32-S3-ETH-8DI-8RO) | Waveshare ESP32-S3-ETH-8DI-8RO | Controller with eight onboard relays and eight digital inputs |
| [mB](https://github.com/esp-rollerbaan/Master-WaveShare-ESP32-S3-Relay-6CH) | Waveshare ESP32-S3-Relay-6CH | Alternative controller with six onboard relays |
| [sA](https://github.com/esp-rollerbaan/Screen-CrowPanel-ESP32-P4-HMI-10.1) | CrowPanel Advanced ESP32-P4, 10.1 inch | 1024 × 600 touchscreen; external RS485 interface |
| [sB](https://github.com/esp-rollerbaan/Screen-WaveShare-ESP32-S3-Touch-LCD-7) | Waveshare ESP32-S3-Touch-LCD-7 | 800 × 480 touchscreen with onboard RS485 |
| [rA](https://github.com/esp-rollerbaan/Remote-SeeedStudio-XIAO-ESP32-C3) | Seeed Studio XIAO ESP32-C3 | Four-button wireless remote |

An installation uses **one controller, mA or mB**, with displays and supported
modules on its RS485 network. Both controller projects share the same machine
logic; available onboard I/O differs by board.

## External Modbus devices

Supported module adapters live in [Comp-Modbus / devices](https://github.com/esp-rollerbaan/Comp-Modbus/tree/main/devices).

| Device | Purpose |
| --- | --- |
| [Waveshare Modbus RTU Analog Output 8CH (B)](https://github.com/esp-rollerbaan/Comp-Modbus/tree/main/devices/Waveshare/AnalogOutput8CHB) | Eight 0–10 V output channels for analog drive speed references |
| [Waveshare Modbus RTU Relay (D)](https://github.com/esp-rollerbaan/Comp-Modbus/tree/main/devices/Waveshare/RelayD) | External relay outputs and digital inputs, with configurable channel modes |

Modules are selected for the installation's drive profile. Onboard controller I/O
and external relay channels can also provide water and slope functions.

## Reusable components

| Repository | Responsibility |
| --- | --- |
| [Controller](https://github.com/esp-rollerbaan/Comp-Controller) | Machine state, commands, timed sequences and control policy |
| [MotorDrive](https://github.com/esp-rollerbaan/Comp-MotorDrive) | Common drive interface, manufacturer implementations and profile parameters |
| [Modbus](https://github.com/esp-rollerbaan/Comp-Modbus) | RTU transport, register callbacks, display protocol and external module adapters |
| [HMI](https://github.com/esp-rollerbaan/Comp-HMI) | Shared LVGL 9 screens, reusable controls and separate action handlers |
| [Hardware](https://github.com/esp-rollerbaan/Comp-Hardware) | Board I/O, relay output arbitration and serial adapters |
| [Settings](https://github.com/esp-rollerbaan/Comp-Settings) | Persistent controller configuration |
| [System](https://github.com/esp-rollerbaan/Comp-System) | Shared models, mappings, profiles and control guards |
| [espNow](https://github.com/esp-rollerbaan/Comp-espNow) | Production packet codec, remote mode logic and the receiver integration boundary |

Drive implementations live under manufacturer and model folders within
**MotorDrive**. Display screens, controls and handlers are separated within
**HMI**. Controllers import the components they need; LVGL belongs to the displays.

## Start here

The [ESP-Rollerbaan workspace](https://github.com/esp-rollerbaan/ESP-Rollerbaan)
pins the device and component repositories as Git submodules and contains the
build guides, architecture notes and host tests.

```sh
git clone --recurse-submodules https://github.com/esp-rollerbaan/ESP-Rollerbaan.git
```

Each hardware project versions its tested `sdkconfig`. Installation settings are
owned by the controller and stored persistently; displays send requests and show
controller feedback.

## Development status

The ESP-IDF firmware is under active development. mA, sB and the analog-output
module have been bench-tested using simulated drive feedback. Actual drive and
mechanical brake validation remain installation-specific work.

Live ESP-NOW pairing, peer storage and heartbeat integration are still in
development. The production Arduino remote is the compatibility reference;
the new ESP-IDF remote and CrowPanel board support are not yet complete.

Source repositories may require organization access. This profile is an overview
of the project, rather than a statement that every hardware combination is ready
for deployment.
