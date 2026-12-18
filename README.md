# Repurposing & Open Control of the Siemens QAC910 (Synco Living) Wireless Sensor

This repository documents how to use and repurpose the **Siemens QAC910** 868.3 MHz KNX-RF wireless outdoor meteo unit **completely outside the Siemens Synco Living ecosystem**—without a Siemens QAX913/QAX910 central controller—using any standard 868.3 MHz FSK/KNX-RF transceiver (`SX1301`/`SX1302`, `CC1101`, `SX1276`/`SX1262`, `RFM69`, `TDA5250`, `NCN5130`, or SDR).

![Siemens QAC910 Exterior Enclosure](qac910_docs_images/qac910_exterior.jpg)
*The Siemens QAC910 wireless outdoor sensor (Synco Living). Inside its weatherproof IP54 housing is an ultra-low-power `MSP430F149` MCU, an `Infineon TDA5250` 868.3 MHz transceiver, an `Intersema MS5534-CP` barometric pressure sensor, and a precision Siemens `NTC 1k` thermistor.*

> [!NOTE]
> **Model Naming Note (`QAC910` vs. `QAC34`):**
> The wireless 868.3 MHz Synco Living unit photographed and documented here is the **Siemens QAC910**. Siemens' **QAC34** is the wired passive outdoor temperature sensor from the same product family—both share the exact same **Siemens `NTC 1k` thermistor curve** (`R25 = 1,000.0 Ω`, `B25/85 = 3419 K`), so the precision thermistor model and lookup table in **Section 7** apply directly to both `QAC910` and `QAC34`.

> [!NOTE]
> **Two Ways to Use This Guide:**
> - **Part I (Sections 1–4)** is a practical human guide: why repurpose the `QAC910`, how to talk to it across different 868.3 MHz RF technologies, a visual walkthrough of the PCB internals, and the one-time bench-flashing workflow that unlocks permanent wireless OTA updates and optional magnetic door/window reed sensing.
> - **Part II (Sections 5–11)** is a **complete, self-contained technical specification** intended for firmware developers, bridge authors, and **AI coding agents** implementing bare-metal `MSP430F149` firmware, `TDA5250` RF drivers, `NTC 1k` / `MS5534-CP` sensor codecs, `QACBL2` OTA tools, or SipHash-2-4 authenticated KNX-RF bridges from scratch.

---

## Part I — Practical Guide

### 1. Why Use or Repurpose the QAC910 Outside Synco Living?

Retired or secondhand **Siemens QAC910** units are remarkably well-engineered, weatherproof (`IP54`), battery-powered (`2 × AA`) sensor platforms:

- **Ultra-Low-Power 16-bit MCU:** Texas Instruments **`MSP430F149`** (`60 KB` Flash, `2 KB` RAM, `32.768 kHz` watch crystal, 12-bit `ADC12`, `~1.8 µA` `LPM3` deep sleep). Supported natively by open-source `msp430-elf-gcc` and `mspdebug`.
- **868.3 MHz Sub-GHz Radio:** **Infineon `TDA5250 D2`** FSK/ASK transceiver with an `18.083 MHz` Siward crystal and a PIN-diode TX/RX antenna switch (`P1.3` active-LOW) delivering strong long-range sub-GHz indoor and outdoor links.
- **Precision Temperature Sensor:** Onboard **Siemens `NTC 1k`** (`R25 = 1,000.0 Ω`, `B25/85 = 3419 K`, same curve as `QAC34`) paired with a `220.0 Ω` (`0.1%` MELF) reference resistor and RC filter network on `P6.3–P6.7` (`±0.10 °C` accuracy and `< 0.09 °C` step noise once read ratiometrically).
- **Barometric Pressure Sensor:** **Intersema (TE Connectivity) `MS5534-CP`** factory-calibrated 16-bit absolute barometric pressure (`300–1100 hPa`) and secondary temperature sensor, power-gated to `0.00 µA` standby via `P4.7`.
- **Spare Interrupt-Capable GPIOs on an Internal `2×8` Header:** Two unused `Port 2` pins (`P2.7` on `I5`, `P2.6` on `I7`) already have onboard `100 kΩ` pull-ups to `3.3 V`—making it trivial to wire **1 or 2 magnetic reed switches** (e.g., `MC-38` door/window contacts) that wake the MCU instantaneously from `1.8 µA` `LPM3` sleep.
- **Two Modes of Operation Outside Synco Living:**
  1. **Stock Firmware (Passive Read-Only):** Leave the original Siemens firmware untouched and passively decode its 868.3 MHz KNX-RF Mode S broadcasts (`Obj 0x03F5:33` outside temperature + `Obj 0x03EA:00FDC4` supervision) with any KNX-RF receiver or SDR.
  2. **Full Bare-Metal Repurposing (Recommended):** Flash a permanent dual-interface bootloader (`QACBL2`) **once** via the `MSP430` ROM BootStrap Loader (BSL). From that point on, the `QAC910` runs your own open firmware—reporting precision temperature, barometric pressure, battery voltage, and instantaneous door/window reed events over SipHash-2-4 authenticated & encrypted KNX-RF—and accepts **wireless 868.3 MHz OTA firmware updates** forever without opening the case or touching jumper wires again.

```mermaid
flowchart LR
    subgraph Bench["One-Time Bench Provisioning (5 min)"]
        PI["Host / Raspberry Pi\n(3.3 V UART + 2 GPIOs)"] -->|"2x8 Header (3.3V, GND, RST, TCK)\n+ 2 Needle Probes (P1.1, P2.2)"| BSL["QAC910 MSP430F149\nROM BSL -> Flash QACBL2"]
    end

    subgraph Runtime["Day-to-Day Operation (2x AA, ~1.8 uA LPM3)"]
        QAC["Repurposed Siemens QAC910\nNTC 1k + MS5534-CP + Reed(s)\nQACBL2 + Custom Firmware"] <-->|"868.3 MHz KNX-RF FSK\n32.768 kchips/s Manchester\n(Telemetry, Events & Wireless OTA)"| RF["Any 868.3 MHz FSK Radio\n(SX1301/02, CC1101, SX127x/6x,\nRFM69, TDA5250, SDR)"]
        RF <-->|"UDP / SPI / UART / USB"| CTRL["Open Bridge / Home Automation\n(MQTT, Home Assistant, InfluxDB,\nPostgreSQL, Custom Controller)"]
    end
```

---

### 2. Communicating With the QAC910 Across Different RF Technologies

At the physical layer, both stock and repurposed `QAC910` units speak standard **KNX-RF (EN 13757 / ISO/IEC 14543-3-105)**: `868.300 MHz`, 2-FSK (`±50 kHz` deviation), `32,768 chips/s` Manchester-coded (`16,384 bits/s` net), sync word `0x7696`, Format A framing with `CRC-16/DNP`.

Unlike Siemens Synco Living TRVs (`SSA955`), which require a strict `±5 ms` TDMA superframe beacon, the **`QAC910` does not require tight TDMA timing** when running custom firmware (and in stock mode it broadcasts asynchronously). That means almost **any** 868.3 MHz FSK-capable radio hardware can receive from and talk to a `QAC910`:

| RF Hardware Option | Typical Host / MCU | RX & TX Capability | Complexity | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **LoRa Concentrator in FSK Mode (`SX1301` / `SX1302` / `SX1303`)** | Linux gateway (e.g. Raspberry Pi + concentrator HAT / Semtech UDP packet forwarder) | Full RX + TX (note: `SX1301` caps FSK packet length at `L=35` / `84` Manchester bytes—see **Section 6.4**) | Medium | Ideal if you already run an 868 MHz LoRa gateway for other KNX-RF / Synco Living devices (e.g. `SSA955`, `QAX913`) |
| **Low-Cost Sub-GHz FSK IC (`TI CC1101`, `SX1276`/`RFM95`, `SX1262`, `RFM69`)** | `ESP32`, `RP2040`, `STM32`, or Raspberry Pi over SPI | Full RX + TX (no `84`-byte hardware length cap; supports full-length frames and fast OTA) | Low–Medium | Cheapest (`< $10`) standalone Wi-Fi/MQTT/USB bridge dedicated to `QAC910` and other KNX-RF sensors |
| **Native KNX-RF Transceiver (`TDA5250`, `NCN5130`, or a repurposed `QAX913`)** | Host over USB/UART (FT1.2 cEMI) or custom MCU | Full RX + TX with native KNX-RF framing | Low | Clean hardware match; a repurposed `QAX913` can act as a wall-mounted hub/bridge |
| **Software-Defined Radio (`RTL-SDR`, `HackRF`, `PlutoSDR`, `LimeSDR`)** | Linux PC / Raspberry Pi (`rtl_433`, GNU Radio, Python) | `RTL-SDR`: RX-only; `HackRF`/`PlutoSDR`: RX + TX | Low (RX) / High (TX) | Passive reception of stock or custom `QAC910` broadcasts, RF spectrum tuning (`TDA5250` `Ctune`), and protocol debugging |

#### Radio Configuration Checklist (Applies to Every Transceiver Above)
- **Center Frequency:** `868.300 MHz`
- **Modulation:** 2-FSK, frequency deviation **`±50 kHz`** (`±40` to `±60 kHz` accepted; `TDA5250` `0x01 = 0x0818` centers the `QAC910` within `±3 kHz` of `868.300 MHz`)
- **Chip Rate:** **`32,768 chips/s`** (`32.768 kbps` raw FSK bit rate; Manchester encoded -> `16,384 bits/s` payload rate)
- **RX Bandwidth:** `150–250 kHz` (wide enough to cover crystal tolerances across temperature)
- **Preamble:** `>= 6–8` bytes of `0x55` (`01010101...`)
- **Sync Word:** 16-bit **`0x7696`** (`0111 0110 1001 0110` on the air — Manchester-violating KNX-RF sync pattern)
- **Bit Order & Encoding:** MSB-first; Manchester **`0` -> `01`**, **`1` -> `10`** (IEEE 802.3 / KNX-RF convention)
- **Postamble:** Append **`4 × 0x55`** (or `0xE0` + `0x55` tail) after the final Manchester byte so FSK demodulators cleanly clock out the last CRC bits

---

### 3. Hardware Internals & PCB Walkthrough

Removing the front cover and two screws exposes the single-board `QAC910` electronics. The PCB is cleanly partitioned into four functional zones:

![QAC910 Full PCB Front Overview](qac910_docs_images/qac910_pcb_overview.jpg)
*Full front-side view of the `QAC910` PCB: top-left `2×8` through-hole header, top-center `32.768 kHz` watch crystal + `NTC 1k` reference network (`220 Ω` MELF, `2.20 kΩ`, `10 µF`) + `MSP430F149` MCU, middle-right `MS5534-CP` barometric pressure sensor (black circular port), bottom-right `MAX1675EUA` `3.3 V` boost converter (`220` inductor + two `47 µF` tantalums), and lower-left `TDA5250 D2` RF transceiver with `18.083 MHz` Siward crystal and PCB antenna feed.*

1. **Digital Core (Top Center):**
   - **TI `MSP430F149`** (`REV AA`, 64-pin LQFP) clocked by a `32.768 kHz` cylindrical watch crystal (`LFXT1`) mounted directly above the chip.
   - Immediately to the right of the `32.768 kHz` crystal sits the precision temperature front-end: a **`220.0 Ω` (`0.1%` MELF)** reference resistor (red-red-black-black-brown bands), a **`2.20 kΩ` (`2201`)** RC series resistor, and a **`10 µF` (`1210`)** brown MLCC filter capacitor connected to `P6.3–P6.7`. The `NTC 1k` thermistor itself extends downward into the ventilated sensor pocket at the bottom of the enclosure.
2. **868.3 MHz RF Frontend (Lower Left):**
   - **Infineon `TDA5250 D2`** 28-pin TSSOP transceiver paired with an **`18.083 MHz`** Siward crystal (`18.0AA`).
   - Discrete matching network and PIN-diode TX/RX antenna switch biased by **`MSP430 P1.3` (active-LOW)** feeding the integral PCB loop antenna along the bottom edge.
3. **Barometric Pressure & Power Supply (Middle & Lower Right):**
   - **`Intersema MS5534-CP`** absolute pressure sensor (white ceramic SMD package with black silicone pressure port).
   - **`Maxim MAX1675EUA`** synchronous step-up DC-DC converter (`22 µH` `220` inductor + two `47 µF` `47-10L` tantalum caps) generating a regulated `3.3 V` rail (`DVCC`/`AVCC`) from `2 × AA` alkaline/lithium cells (`VBATT`, `1.8–3.2 V`).
4. **Internal `2×8` Through-Hole Header (Upper Left) & Bottom UI:**
   - The unpopulated `2×8` plated through-hole header breaks out `DVCC (3.3 V)`, `GND`, `VBATT`, JTAG (`RST`, `TCK`, `TMS`, `TDI`, `TDO`), SPI (`P3.1`/`P3.2`), Header UART (`P3.0`/`P3.3`), and two spare pull-up GPIOs (`P2.7` / `P2.6`).
   - The bottom tab of the PCB holds the tactile pushbutton (`P2.2`, active-LOW) and Red/Green status LEDs (`P2.3`, `P2.4`).

---

### 4. One-Time Bench Flashing (`MSP430` BSL) & Optional Reed-Switch Wiring

The stock `MSP430F149` ships with its JTAG security fuse blown (preventing standard 4-wire JTAG readout/programming), **but its factory ROM BootStrap Loader (BSL) remains permanently active**. Triggering a BSL mass-erase clears the flash in ~50 ms and lets you install a permanent bootloader (`QACBL2`) over a standard `3.3 V` USB-UART or Raspberry Pi UART—**only once**.

![Bench Flashing Setup with Raspberry Pi and Breadboard](qac910_docs_images/qac910_bench_flashing_setup.jpg)
*Complete one-time bench-flashing setup: a host (Raspberry Pi) provides `3.3 V`, `GND`, `RST`, `TCK`, and `3.3 V` UART via jumper wires into the `2×8` header, plus two fine sewing-needle probes for the temporary `BSL_TX` (`P1.1`) and `BSL_RX` (`P2.2`) vias.*

#### 4.1 One-Time BSL Connection (6 Wires Total)
1. **Remove batteries** before connecting bench power.
2. **Connect 4 wires to the `2×8` header** (outer row `O1..O4`, starting at the corner nearest the `32.768 kHz` crystal):
   - **`O1`** -> `3.3 V` (`DVCC`)
   - **`O2`** -> `GND` *(Warning: do NOT use `I1` as GND — `I1` is the raw `VBATT` battery rail!)*
   - **`O3`** -> Host GPIO for **`RST/NMI`**
   - **`O4`** -> Host GPIO for **`TCK`**
3. **Touch 2 fine needle probes to the `BSL_TX` and `BSL_RX` vias** next to the `MSP430F149` (no soldering required—hold for ~3 seconds during the BSL mass-erase + `QACBL2` flash):
   - **Host RXD** -> **`P1.1` (`BSL_TX`, pin 13)** via
   - **Host TXD** -> **`P2.2` (`BSL_RX`, pin 22)** via

![Macro View of BSL Needle Probing on P1.1 and P2.2 Vias](qac910_docs_images/qac910_bsl_needle_probing.jpg)
*Close-up of the two needle probes contacting the `P1.1` (`BSL_TX`, bottom-left via near the `473` resistors) and `P2.2` (`BSL_RX`, upper via directly above the `MSP430F149` top edge) during the 3-second BSL flash of `QACBL2`. Also clearly visible at top-right: the `220 Ω` MELF reference resistor, `2201` (`2.20 kΩ`) resistor, and `10 µF` MLCC of the `NTC 1k` network.*

4. **Run the BSL entry sequence** (`TCK` high/low pulse sequence while releasing `RST/NMI` high, standard TI SLAU319 `MSP430F149` BSL entry at `9600 8E1`), send a **Mass Erase (`0x18`)**, and flash the `QACBL2` bootloader (`0xF000–0xFFFF`, `~4 KB`).
5. **Disconnect the needle probes forever.** From now on, `QACBL2` is permanently write-protected in upper flash (`0xF000–0xFFFF`) and supports both:
   - **Wired Header-UART recovery (`7800 8N1`)** on through-hole pins **`I4` (`P3.0` RX)** and **`I6` (`P3.3` TX)** — no needle probing ever again.
   - **Wireless 868.3 MHz KNX-RF OTA** — hold the bottom pushbutton while inserting batteries (or press the button in normal run to open an authenticated OTA window) and upload new application firmware over the air in ~15 seconds.

#### 4.2 Optional Magnetic Door / Window Reed-Switch Wiring
To turn the `QAC910` into a dual-channel wireless door/window contact + temperature + barometric pressure node, solder one or two passive magnetic reed switches (e.g. `MC-38` Normally-Open or Normally-Closed) directly to the internal `2×8` header—**zero external resistors needed**, because `I5` (`P2.7`) and `I7` (`P2.6`) already have onboard `100 kΩ` pull-ups to `3.3 V`:

- **Reed Channel 1:** **`I5` (`P2.7`)** ↔ **`O2` (`GND`)**
- **Reed Channel 2 (optional):** **`I7` (`P2.6`)** ↔ **`O2` (`GND`)**

![QAC910 Reed Switch Wiring on the 2x8 Header (Front and Back)](qac910_docs_images/qac910_reed_front_back.png)
*Pinout of the `2×8` through-hole header showing the `I5` (`P2.7`) and `I7` (`P2.6`) reed-switch inputs (with built-in `100 kΩ` pull-ups) and `O2` (`GND`) return.*

---

## Part II — Comprehensive Technical & AI-Agent Reference Specification

> **Audience:** Firmware engineers, bridge implementers, and **AI agents** tasked with writing bare-metal `MSP430F149` firmware, host-side KNX-RF bridges, `QACBL2` OTA uploaders, or sensor decoders for the **Siemens QAC910**. Every pin, register, calibration equation, timing constraint, and byte layout below has been hardware-verified on physical `QAC910` units.

---

### 5. Complete `MSP430F149` Pinout & `2×8` Header Map

#### 5.1 `2×8` Through-Hole Header (`O1..O8` Outer Row, `I1..I8` Inner Row)
Orientation: PCB chip-side up, `2×8` header along the upper-left edge, **`1` = corner nearest the `32.768 kHz` watch crystal**, **`8` = end nearest the `TDA5250`**.

| Outer Pin | Net / MCU Pin | Function | Inner Pin | Net / MCU Pin | Function |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **`O1`** | `DVCC` | Regulated **`3.3 V`** rail (output of `MAX1675EUA`; bench power input) | **`I1`** | **`VBATT`** | **Raw `2×AA` battery rail (`1.8–3.2 V`) — NOT GND!** |
| **`O2`** | **`GND`** | **System Ground (`AVSS`/`DVSS`)** | `I2` | `NC` | Not connected |
| **`O3`** | `RST/NMI` (pin 58) | Active-LOW reset (`100 kΩ` pull-up); BSL/JTAG entry | `I3` | `NC` | Not connected |
| **`O4`** | `TCK` (pin 57) | JTAG clock / BSL entry sequence pin | **`I4`** | `P3.0` (pin 28) | `QACBL2` Header UART **RX** (`7800 8N1`) |
| `O5` | `TMS` (pin 56) | JTAG TMS | **`I5`** | `P2.7` (pin 27) | **Reed #1** (`100 kΩ` pull-up, `Port 2` edge-IRQ) |
| `O6` | `TDI` (pin 55) | JTAG TDI | **`I6`** | `P3.3` (pin 31) | `QACBL2` Header UART **TX** (`7800 8N1`) |
| `O7` | `TDO` (pin 54) | JTAG TDO | **`I7`** | `P2.6` (pin 26) | **Reed #2** (`100 kΩ` pull-up, `Port 2` edge-IRQ) |
| `O8` | `P3.2` (pin 30) | `SOMI0` (spare GPIO / SPI) | `I8` | `P3.1` (pin 29) | `SIMO0` (spare GPIO / SPI) |

#### 5.2 Complete `MSP430F149` Peripheral Assignment

| Port / Pin | Direction | Subsystem | Exact Role & Low-Power (`LPM3`) Requirement |
| :--- | :--- | :--- | :--- |
| **`P1.1`** | BSL Only | ROM BSL | `BSL_TX` (pin 13); exposed on PCB via near `473` resistors |
| **`P1.3`** | Output / Hi-Z | **`TDA5250` RF** | **Active-LOW PIN-diode TX antenna switch (`+60.2 dB` TX gain!).** Drive `LOW` (`P1OUT &= ~BIT3; P1DIR |= BIT3`) **only during TX**. **MUST release to `Hi-Z` (`P1DIR &= ~BIT3`) in RX and `LPM3` sleep!** |
| **`P2.2`** | Input / BSL | UI + ROM BSL | Tactile pushbutton (active-LOW, `Port 2` IRQ) + `BSL_RX` (pin 22) via |
| **`P2.3`** | Output | UI | Red LED (active-HIGH; keep OFF during RF RX to avoid `3.3 V` rail noise) |
| **`P2.4`** | Output | UI | Green LED (active-HIGH; keep OFF during RF RX) |
| **`P2.6`** | Input (IRQ) | Reed #2 (`I7`) | Spare `Port 2` edge-interrupt input (`100 kΩ` onboard pull-up to `3.3 V`) |
| **`P2.7`** | Input (IRQ) | Reed #1 (`I5`) | Spare `Port 2` edge-interrupt input (`100 kΩ` onboard pull-up to `3.3 V`) |
| **`P3.0`** | Input | Header UART | `QACBL2` recovery UART RX (`I4`, `7800 8N1`) |
| **`P3.3`** | Output / Hi-Z | Header UART | `QACBL2` recovery UART TX (`I6`, `7800 8N1`; set Hi-Z in app sleep) |
| **`P3.4`** | Output | `TDA5250` RF | `PWD_DD` power-down (`LOW` = active, `HIGH` = `< 1 µA` sleep) |
| **`P3.6`** | **Input (Hi-Z)** | `TDA5250` RF | `TDA5250 CLKOUT` — **ALWAYS keep as input (`P3DIR &= ~BIT6`); never drive LOW!** |
| **`P4.0` / `P4.1`** | In / Out | `TDA5250` RF | Baseband `DATA` (bit-banged Manchester TX / oversampled RX on `P4.0`; keep `P4.1` Hi-Z) |
| **`P4.3`** | Open-Drain | `TDA5250` RF | `BUSDATA` (I2C SDA, 8-bit write address `0xE0`, read address `0xE1`) |
| **`P4.4`** | Open-Drain | `TDA5250` RF | `BUSCLK` (I2C SCL) |
| **`P4.7`** | Output / Hi-Z | `MS5534-CP` | High-side `VDD` power switch (`SP A` transistor): `LOW` = **ON**, **`Hi-Z` (`P4DIR &= ~BIT7`) = `0.00 µA` OFF** |
| **`P5.1`** | Input | `MS5534-CP` | SPI `DOUT` (data from `MS5534-CP`) |
| **`P5.2`** | Output | `MS5534-CP` | SPI `DIN` (commands to `MS5534-CP`) |
| **`P5.3`** | Output | `MS5534-CP` | SPI `SCLK` |
| **`P5.6`** | `ACLK` Out | `MS5534-CP` | Hardware `32.768 kHz` `MCLK` (`P5SEL |= BIT6; P5DIR |= BIT6` during read; clear to `0` in sleep) |
| **`P6.3`** | Out + `INCH_3` | `NTC 1k` | Bridge excitation (`HIGH` during read) + live `ADC12 INCH_3` sense below `~35 Ω` PMOS `R_DS(on)` |
| **`P6.4`** | `INCH_4` / Out | `NTC 1k` | Filtered divider node (`10 µF` MLCC) sampled on `ADC12 INCH_4`; driven `LOW` for `15 ms` pre-discharge |
| **`P6.5–P6.7`** | Out / Hi-Z | `NTC 1k` | Ganged in copper with `P6.4` (`A4`) as a parallel fast-discharge clamp (`LOW` for `15 ms`, then `Hi-Z`) |
| **`INCH_11`** | Internal ADC | Power | `(AVCC - AVSS) / 2` measured against `2.5 V` internal reference (`vbat_mv = raw * 5000 / 4095`) |

#### 5.3 Clocking & Deep-Sleep (`LPM3`) Budget
- **Watch Crystal (`LFXT1`):** `32,768 Hz` (`ACLK`, `XT2OFF = 1`).
- **DCO Software FLL Calibration:** Use `Timer_A` capture (`TACCTL2 = CM_1 | CCIS_1 | CAP`) against `ACLK`:
  - **Normal / UART / Sensor Mode (`~1.50 MHz`):** `DIVA_3` (`4,096 Hz` capture), target `450` ticks/edge (`1,843,200 Hz` or `~1.5 MHz` with `192` ticks per `7800` baud bit).
  - **RF TX/RX Mode (`4.194304 MHz`):** `DIVA_0` (`32,768 Hz` capture), target **`128` SMCLK ticks per `ACLK` edge** (`128 × 32,768 = 4,194,304 Hz`), which yields an **exact integer `128` CPU cycles per `32,768 Hz` KNX-RF Manchester chip!**
- **Verified `LPM3` Sleep Current:** **`~1.8 µA`** total board draw when `TDA5250 PWD_DD = HIGH`, `P1.3 = Hi-Z`, `P4.7 = Hi-Z`, `P5SEL = 0`, `P6DIR = 0`, `ADC12CTL0 = 0`, and `LEDs = OFF`. With a 10-minute telemetry interval on `2 × AA` (`2500 mAh`), projected battery life exceeds **5+ years**.

---

### 6. `Infineon TDA5250 D2` RF Frontend & KNX-RF Physical Layer

#### 6.1 Critical Hardware Discovery: `P1.3` Active-LOW PIN-Diode TX Switch (`+60.2 dB`)
The `QAC910` RF frontend contains a discrete PIN-diode T/R antenna switch controlled by **`MSP430 P1.3`**:
- Leaving `P1.3` floating (`Hi-Z`) during TX leaves the TX path isolated from the PCB antenna (`-60.2 dB` attenuation — e.g. `-75 dBm` at `1 m` and `-107 dBm` indoors).
- Driving **`P1.3 = LOW`** (`P1OUT &= ~BIT3; P1DIR |= BIT3`) immediately before `tda_enter_tx()` biases the PIN diode ON, restoring full radiated power (**`-14.5 dBm` at `1.5 m`, `-59 dBm` indoors across walls — a `+47` to `+60 dB` improvement**).
- **Mandatory RX/Sleep Rule:** Always release **`P1.3` to `Hi-Z`** (`P1DIR &= ~BIT3`) immediately after the TX postamble completes, before entering RX or `LPM3` sleep—otherwise the PIN diode attenuates RX and drains several mA continuously.

#### 6.2 Verified `TDA5250 D2` I2C Register Map (8-bit Write Addr `0xE0`, Read Addr `0xE1`)

All 16-bit registers are sent MSB-first (`0xE0, reg, val_hi, val_lo`); 8-bit registers (`0x03`, `0x0E`) are sent as (`0xE0, reg, val`).

| Mode / Step | Register | Value | Purpose & Hardware Verification |
| :--- | :---: | :---: | :--- |
| **Wake Radio** | `P3.4` (`PWD_DD`) | `LOW`, wait `3 ms` | Powers up `TDA5250` crystal & bias |
| **TX Setup** | `P1.3` | `LOW` | Enables PIN-diode TX antenna switch (`+60.2 dB`) |
| **TX Setup** | `0x0F` (`CLK_DIV`) | `0xFFFF` | Disables/fixes clock divider |
| **TX Setup** | `0x0E` (`LPF`) | `0x01` | Baseband low-pass filter config |
| **TX Setup** | `0x02` (`FSK_RAMP` / `XTAL`) | `0x000C` | FSK modulation ramp / crystal trim |
| **TX Setup** | **`0x01` (`XTAL_TUNING`)** | **`0x0818`** | **Optimal `868.300 MHz` FSK centering** (`Ctune2 = 2.00 pF`, `Ctune1 = 3.00 pF`, deviation `±50 kHz`, centered within `±3 kHz` of `868.300 MHz` on live spectrum/RSSI sweep) |
| **TX Setup** | `0x00` (`CONFIG`) | `0x10F9` | Enables FSK TX mode, PA ON (`DATA` input on `P4.0`) |
| **TX Settle** | Delay | `2 ms` | PLL lock settle before driving Manchester preamble on `P4.0` |
| **RX Setup** | `P1.3` | **`Hi-Z`** | Releases PIN-diode switch into RX path |
| **RX Setup** | `0x00` (`CONFIG`) | `0x4000`, wait `2 ms` | Reset & auto-calibration strobe |
| **RX Setup** | `0x03` (`DATA_FILTER`) | `0x48` | Data slicer / filter bandwidth for `32.768 kchips/s` |
| **RX Setup** | `0x00` (`CONFIG`) | `0x16F9`, wait `3 ms` | Enables FSK RX mode (`DATA` output on `P4.0`) |
| **PLL Health Check** | Read `0x80` (`STATUS`) | `(st & 0x90) == 0x90` | Confirms I2C communication and PLL lock |
| **Sleep** | `P1.3`, `P3.4` | `P1.3 = Hi-Z`, `P3.4 = HIGH` | `< 1 µA` `TDA5250` power-down |

#### 6.3 KNX-RF Format A Framing, CRC-16/DNP & Manchester Reference Codec
- **Air Frame Layout:**
  1. **Preamble:** `8` bytes of `0x55` (`64` alternating chips)
  2. **Sync Word:** `2` raw bytes **`0x76, 0x96`** (transmitted un-Manchestered)
  3. **Manchester-Encoded Blocks:** Every logical byte `b` expands to `2` air bytes (`0` -> `01`, `1` -> `10`, MSB-first):
     - **Block 1 (12 logical bytes = 10 header bytes + 2B `CRC-16/DNP`):**
       `[L, 0x44, 0xFF, RF_Info, DoA_or_SN (6B), CRC16_hi, CRC16_lo]`
       - `L` = total logical byte count excluding `L` itself and all 2-byte CRCs (`L = 9 + len(block2_plus_tail)`).
       - `RF_Info`: `0x00` (unidirectional) or `0x02` (battery OK flag).
     - **Block 2 (up to 16 logical bytes + 2B `CRC-16/DNP`):**
       `[Ctrl, SA_hi, SA_lo, DA_hi, DA_lo, NPCI, TPCI/APCI, Payload...]` + `CRC16_hi, CRC16_lo`
     - **Block 3+ (if `len(body) > 16`):** Additional chunks of up to 16 logical bytes, each followed by its own 2-byte `CRC-16/DNP`.
  4. **Postamble:** **`4` raw bytes of `0x55`** (or `0xE0` + `3 × 0x55`) immediately after the final Manchester byte so FSK demodulators (`SX1301`, `CC1101`, `TDA5250`) flush the final CRC bits cleanly.

```python
# Reference Python KNX-RF Format A Codec (CRC-16/DNP + IEEE 802.3 Manchester)

def crc16_knxrf(data: bytes) -> int:
    """CRC-16/DNP: poly=0x3D65, init=0x0000, xorout=0xFFFF, MSB-first."""
    crc = 0x0000
    for b in data:
        crc ^= (b << 8)
        for _ in range(8):
            crc = ((crc << 1) ^ 0x3D65) & 0xFFFF if (crc & 0x8000) else (crc << 1) & 0xFFFF
    return crc ^ 0xFFFF

def manchester_encode(raw: bytes) -> bytes:
    """KNX-RF Manchester: bit 0 -> 01, bit 1 -> 10 (MSB-first)."""
    out = bytearray()
    for b in raw:
        w = 0
        for i in range(7, -1, -1):
            w = (w << 2) | (0b10 if ((b >> i) & 1) else 0b01)
        out.append((w >> 8) & 0xFF)
        out.append(w & 0xFF)
    return bytes(out)

def manchester_decode(chips: bytes) -> bytes | None:
    """Decode KNX-RF Manchester bytes; return None on any invalid 00/11 symbol."""
    if len(chips) % 2:
        return None
    out = bytearray()
    for idx in range(0, len(chips), 2):
        w = (chips[idx] << 8) | chips[idx + 1]
        b = 0
        for shift in range(14, -2, -2):
            sym = (w >> shift) & 0b11
            if sym == 0b10:
                b = (b << 1) | 1
            elif sym == 0b01:
                b = (b << 1)
            else:
                return None
        out.append(b)
    return bytes(out)

def build_knxrf_frame(doa_or_sn: bytes, sa: int, da: int, payload: bytes,
                      ctrl: int = 0x00, npci: int = 0xE1, rf_info: int = 0x02) -> bytes:
    """Build complete Manchester-encoded KNX-RF Format A payload (after preamble+0x7696)."""
    body = bytes([ctrl, sa >> 8, sa & 0xFF, da >> 8, da & 0xFF, npci]) + payload
    L = 9 + len(body)
    b1 = bytes([L, 0x44, 0xFF, rf_info]) + doa_or_sn[:6]
    blocks = bytearray(b1)
    c1 = crc16_knxrf(b1)
    blocks += bytes([c1 >> 8, c1 & 0xFF])
    for off in range(0, len(body), 16):
        chunk = body[off:off + 16]
        c = crc16_knxrf(chunk)
        blocks += chunk + bytes([c >> 8, c & 0xFF])
    return manchester_encode(bytes(blocks))
```

#### 6.4 `SX1301` Concentrator `L = 35` (`84`-Byte) FSK Length Limit
If your receiver is a Semtech **`SX1301`** LoRa concentrator in FSK mode (`fsk_datarate = 32768`):
- Its fixed-length FSK demodulator latches RSSI and stops capturing at **`84`–`85` Manchester bytes** after the `0x7696` sync word.
- `Block 1` (`12` logical bytes = `24` air bytes) + `Block 2` (`18` logical bytes = `36` air bytes) + partial `Block 3` (`12` logical bytes = `24` air bytes) = **`84` air bytes** -> **`L <= 35` (`<= 26` body bytes = `<= 18`–`20` application payload bytes)**.
- Keep custom single-frame telemetry and OTA chunk payloads within **`18`–`20` bytes** so every frame passes `SX1301` concentrators cleanly with full CRC verification and accurate RSSI latching. (`CC1101`, `SX1276`, `SX1262`, `RFM69`, and `TDA5250` do not have this 84-byte restriction.)

---

### 7. Precision `NTC 1k` (`QAC34` / `QAC910`) Temperature Measurement Specification

#### 7.1 Verified `P6.3–P6.7` Ratiometric T-Network Circuit
Hardware probing and overnight co-located reference regression (`R_ref = 220.02 Ω`) confirmed the exact onboard `QAC910` temperature divider topology:

```text
  MSP430 P6.3 (AVCC via ~35 Ω PMOS R_DS(on), also sampled as ADC12 INCH_3)
       │
       ▼
  [ R_ref = 220.0 Ω (0.1% precision MELF) ]
       │
       ├──────────────► [ R_filt = 2.20 kΩ (2201) ] ───► Node A4 (P6.4 / INCH_4)
       │                                                    │
       ▼                                                    ├─── [ C_filt = 10 µF MLCC (1210) ] ─── GND
  [ Siemens NTC 1k ]                                        └─── P6.5 + P6.6 + P6.7 (ganged discharge clamp)
  (R25 = 1,000.0 Ω, B25/85 = 3419 K)
       │
      GND
```

**Why naive single-ended ADC reads fail by `2–4 °C`:**
1. **`P6.3` PMOS Output Impedance (`~35 Ω`):** Driving `P6.3` `HIGH` into a `220 Ω + 1000 Ω` load drops `~2.5–3%` of `AVCC` across the `MSP430` pin driver itself. Assuming `V_top = 4095` introduces a `-1.5` to `-3 °C` systematic error! Sampling **`INCH_3` live under load** measures `V(P6.3)` *below* the PMOS `R_DS(on)`, cancelling both pin resistance and `MAX1675` boost-converter voltage ripple completely.
2. **RC Filter Time Constant (`τ ≈ 24 ms`):** `R_filt = 2.20 kΩ` feeding `C_filt = 10 µF` has `τ ≈ (2.20 kΩ + 180 Ω) × 10 µF ≈ 24 ms`. Waiting **`280 ms` (`> 11 τ`)** guarantees `< 0.002%` settling error (`< 0.001 °C`) with zero sensitivity to DCO tolerance.

#### 7.2 Precision Measurement Algorithm (`0.00 µA` Standby)
1. **Pre-Discharge (`15 ms`):** Set `P6SEL = 0; P6OUT = 0; P6DIR = BIT4 | BIT5 | BIT6 | BIT7;` and wait `15 ms` to drain residual charge from the `10 µF` capacitor through all four ganged pins.
2. **Steady-State Excitation (`280 ms`):** Set `P6DIR = BIT3; P6OUT = BIT3; P6SEL = BIT4;` and wait `280 ms`.
3. **Interleaved Ratiometric Sampling (`64` pairs):** Configure `ADC12CTL0 = ADC12ON | SHT0_6; ADC12CTL1 = SHP;` (`SREF_0` = `AVCC`/`AVSS`). Repeat `64` times with `~100 µs` spacing (averaging across `MAX1675` switching cycles):
   - Sample `INCH_3` -> accumulate into `sum_top` (guard fallback `3992` if `< 3700`).
   - Sample `INCH_4` -> accumulate into `sum_ntc`.
4. **Power Down (`0.00 µA`):** `ADC12CTL0 = 0; P6DIR = 0; P6OUT = 0; P6SEL = 0;`.
5. **Compute Resistance in `0.25 Ω` Units (`Q2` fixed-point):**
   $$R_{\text{NTC,q4}} = \left\lfloor \frac{4 \cdot R_{\text{ref}} \cdot \text{sum\_ntc} + (\text{diff} / 2)}{\text{diff}} \right\rfloor, \quad \text{diff} = \text{sum\_top} - \text{sum\_ntc}, \quad 4 \cdot R_{\text{ref}} = 880$$
6. **Interpolate Temperature (`0.1 °C` resolution, `< 0.005 °C` chord error):** Linearly interpolate `R_NTC,q4` against the 91-point `1 °C`-step Siemens `NTC 1k` (`R25 = 1,000.0 Ω`, `B25/85 = 3419 K`) lookup table below (`-30 °C` to `+60 °C`):

```c
/* 4 * R_NTC(T) for T = -30 C .. +60 C in 1 C steps (Siemens NTC 1k / QAC34: R25=1000.0 ohm, B25/85=3419 K) */
static const uint16_t ntc_r_q4[91] = {
    53527u, 50532u, 47726u, 45097u, 42632u, 40321u, 38152u, 36115u, 34202u, 32405u, /* -30..-21 C */
    30715u, 29125u, 27629u, 26221u, 24895u, 23645u, 22467u, 21356u, 20308u, 19319u, /* -20..-11 C */
    18384u, 17502u, 16668u, 15880u, 15134u, 14429u, 13761u, 13129u, 12531u, 11963u, /* -10.. -1 C */
    11425u, 10916u, 10432u,  9973u,  9537u,  9123u,  8730u,  8357u,  8002u,  7664u, /*   0.. +9 C */
     7343u,  7038u,  6747u,  6470u,  6206u,  5955u,  5716u,  5487u,  5270u,  5062u, /* +10..+19 C */
     4864u,  4675u,  4494u,  4322u,  4157u,  4000u,  3850u,  3706u,  3568u,  3437u, /* +20..+29 C */
     3311u,  3190u,  3075u,  2964u,  2858u,  2757u,  2660u,  2567u,  2477u,  2392u, /* +30..+39 C */
     2309u,  2231u,  2155u,  2082u,  2012u,  1945u,  1881u,  1819u,  1759u,  1702u, /* +40..+49 C */
     1647u,  1594u,  1544u,  1495u,  1447u,  1402u,  1358u,  1316u,  1276u,  1237u, /* +50..+59 C */
     1199u                                                                          /* +60 C      */
};
```

---

### 8. `Intersema MS5534-CP` Barometric Pressure Sensor Specification

The `MS5534-CP` provides factory-calibrated `0.1 hPa` absolute pressure and a secondary die temperature (`0.1 °C`):

1. **Power-On & Clock:**
   - Enable `VDD`: `P4OUT &= ~BIT7; P4DIR |= BIT7;` (active-LOW high-side transistor `SP A`).
   - Route `32,768 Hz` `ACLK` to `MCLK`: `P5SEL |= BIT6; P5DIR |= BIT6;`.
   - Wait `15 ms` for sensor power-up, then send the 21-bit reset sequence **`0x155540`** (`101010101010101000000`) on `DIN` (`P5.2`) / `SCLK` (`P5.3`).
2. **Read 4 Factory Calibration Words (`W1..W4`):**
   - Send 16-bit commands `0x1D50` (`W1`), `0x1D60` (`W2`), `0x1D90` (`W3`), `0x1DA0` (`W4`); read 16 bits from `DOUT` (`P5.1`) on each falling edge + 1 trailing clock pulse.
   - Extract the 6 factory coefficients:
     - `C1 = (W1 >> 1) & 0x7FFF`
     - `C2 = ((W3 & 0x3F) << 6) | (W4 & 0x3F)`
     - `C3 = (W4 >> 6) & 0x03FF` *(or `W4 & 0x03FF` depending on MS5534 revision; verify `W1..W4` against datasheet bitfields: standard MS5534C has `C1 = W1>>1`, `C2 = ((W3 & 0x3F)<<6) | (W4 & 0x3F)`, `C3 = W4>>6`, `C4 = W3>>6`, `C5 = ((W1 & 1)<<10) | (W2>>6)`, `C6 = W2 & 0x3F`)*
3. **Convert Pressure (`D1`) & Temperature (`D2`):**
   - Send `0x0F40` (`D1`, pressure) -> wait `>= 35 ms` (or until `DOUT` goes `LOW`) -> read 16-bit `D1`.
   - Send `0x0F20` (`D2`, temperature) -> wait `>= 35 ms` (or until `DOUT` goes `LOW`) -> read 16-bit `D2`.
4. **2nd-Order Integer Compensation (`0.1 hPa` & `0.1 °C`):**
   ```c
   int32_t ut1  = 8L * (int32_t)c5 + 20224L;
   int32_t dt   = (int32_t)d2 - ut1;
   int32_t temp = 200L + ((dt * ((int32_t)c6 + 50L)) >> 10);
   if (dt < 0) {
       int32_t dt_s = dt >> 7;
       temp -= (11L * dt_s * dt_s) >> 3;
   }
   int32_t off  = (int32_t)c2 * 4L + ((((int32_t)c4 - 512L) * dt) >> 12);
   int32_t sens = (int32_t)c1 + (((int32_t)c3 * dt) >> 10) + 24576L;
   int32_t x    = ((sens * ((int32_t)d1 - 7168L)) >> 14) - off;
   int32_t p01  = ((x * 10L) >> 5) + 2500L; /* 0.1 hPa units (e.g. 10132 = 1013.2 hPa) */
   ```
5. **Power-Off (`0.00 µA`):** Clear `P5SEL &= ~BIT6; P5DIR &= ~(BIT2 | BIT3 | BIT6); P4DIR &= ~BIT7;`.

---

### 9. Stock KNX-RF Mode vs. Permanent `QACBL2` Bootloader & OTA Specification

#### 9.1 Passive Reception of an Unmodified (Stock) `QAC910`
If you choose **not** to reflash the `QAC910`, stock firmware periodically transmits standard KNX-RF Mode S LTE-HEE telegrams on `868.300 MHz` (`Ctrl = 0x44` / `0x00`, `APCI = 0x07EB`, `NPCI = 0xE0 | ((lfn & 7) << 1) | 1`):
- **Outdoor Temperature (`Obj 0x03F5`, `Prop 0x33`):** `int16_be / 50.0 °C` (`0.02 °C` LSB; e.g. `0x0258` = `+12.00 °C`, `0xFF38` = `-4.00 °C`) + `u8 status` (`0x00` = OK).
- **Supervision & Battery Health (`Obj 0x03EA`, `Prop 0xFF / 00FDC4`):** `6B factory_sn` + `uint16_be fault_code` (`0x0000` OK) + `u8 subcode` + `u8 prio` + `u8 flags`; Block-1 `RF_Info` bit 1 (`0x02`) reflects the battery-OK comparator.

#### 9.2 Permanent `QACBL2` Bootloader Flash Map (`MSP430F149` 60 KB Flash)
`QACBL2` resides in upper flash and **refuses all erase/write requests at or above `0xF000`**, making bricking via wireless or UART OTA impossible:

| Address Range | Size | Owner | Role |
| :--- | :---: | :--- | :--- |
| `0x1200–0x121F` | `32 B` | App Header | `magic = "QAC9"` (`0x51414339`), `u32 len`, `u32 crc32_ieee`, `u16 entry`, `0x5A, 0xA5` |
| `0x1220–0xD7FF` | `49.5 KB` | App Slot | Application binary; first 32 bytes (`0x1220–0x123F`) hold the App's 16-entry Virtual Vector Table |
| `0xEE00–0xEFFF` | `512 B` | Vector Segment | Active Virtual Vector Table mirrored at **`0xEFE0–0xEFFF`** on `COMMIT` (`0xEFFE` = app reset vector) |
| `0xF000–0xFDFF` | `3.5 KB` | **`QACBL2` (Locked)** | Permanent dual Header-UART + 868.3 MHz KNX-RF OTA bootloader |
| `0xFE00–0xFFFF` | `512 B` | **`QACBL2` (Locked)** | Fixed interrupt trampolines (`br &0xEFE0` .. `br &0xEFFC`) + Hardware Reset Vector (`0xFFFE -> boot_main`) |
| `0x09F0–0x09F3` | `4 B` RAM | Soft-OTA Flag | Writing `0xB007CAFE` and jumping to `0xF000` enters wireless OTA immediately |

#### 9.3 Dual Recovery & Wireless OTA Protocols
1. **Wired Header-UART Loader (`I4 = P3.0` RX, `I6 = P3.3` TX, `7800 8N1`):**
   - On reset, `QACBL2` transmits `"QACBL2\r\n"` and listens `250 ms` for `'!'` (replies `'K'`).
   - Commands: `'I'` -> `"QAC910_BL2\n"`, `'E' <addr_lo> <addr_hi>` -> erase 512B segment (`< 0xF000`), `'W' <addr_lo> <addr_hi> <len<=64> <data...> <xor>` -> write block, `'R' <addr_lo> <addr_hi> <len<=64>` -> readback, `'G'` -> boot valid app.
2. **Wireless 868.3 MHz KNX-RF OTA (`0xED` Command Prefix):**
   - Entered by: (a) holding the button (`P2.2`) at power-on, (b) `0x09F0 == 0xB007CAFE` authenticated soft-OTA trigger from app, (c) `1.8 s` cold-boot unlock window, or (d) permanently when no valid `QAC9` app header exists.
   - **Important RF Hygiene:** Keep both LEDs OFF during RX slices to keep the `3.3 V` boost rail quiet at `-111 dBm` sensitivity.

| Direction | `cmd` | Payload Format (`0xED <cmd> ...`) | Description |
| :--- | :---: | :--- | :--- |
| Host -> `QAC910` | `0x01` | `0xED 0x01 <7B_unlock_token>` | Ping / unlock OTA session (`QAC910` replies `0xED 0x81 <version:4B>`) |
| Host -> `QAC910` | `0x02` | `0xED 0x02 0xA5 <len:u32le> <crc32:u32le>` | Erase app slot + vector segment (`-> 0x82 <len>` or `0xE2`) |
| Host -> `QAC910` | `0x03` | `0xED 0x03 0xA5 <off:u32le> <clen:u8<=20> <data...>` | Program up to `20 B` at `0x1220 + off` (`-> 0x83 <off>` or `0xE3`) |
| Host -> `QAC910` | `0x04` | `0xED 0x04 0xA5` | Verify `CRC-32/IEEE`, mirror vectors `0x1220->0xEFE0`, write `QAC9` header, reply `0x84 <crc32>`, and jump to app! |

---

### 10. Authenticated & Stream-Encrypted Telemetry Protocol (`SipHash-2-4`)

To prevent spoofing, replay attacks, or eavesdropping on door/window reed state and OTA triggers, the custom sensor application uses a **128-bit Pre-Shared Key (PSK)** with **SipHash-2-4** (`MAC` + keystream XOR) inside compact `<= 18 B` KNX-RF payloads (fitting `SX1301`'s `84`-byte cap):

- **Addressing:** Example custom 6-byte Domain/Serial `00FD00123456`, Node `SA = 0x0910`, Host `DA = 0x0501`, `Ctrl = 0x00`, `NPCI = 0xE1`.
- **Session Establishment:** On boot (or after battery swap), `QAC910` sends `ALIVE (0xED 0x21)` and opens an RX window for the host's signed **`SESSION_SEED (0xED 0x13)`**, establishing a fresh random 32-bit `session_id` (`sid`) and strictly monotonic `host_ctr` / `evt_ctr` replay counters.

| Frame | Dir | Wire Payload (`<= 18 B`) | Cryptographic Construction (`SipHash-2-4(PSK, ...)`) |
| :--- | :---: | :--- | :--- |
| **`ALIVE`** | Node -> Host | `ED 21 <fw_ver:u8> <fw_ed:u8>` (`4 B`) | Unencrypted boot/seed request |
| **`SESSION_SEED`** | Host -> Node | `ED 13 <sid:u32le> <hctr:u32le> <mac:8B>` (`18 B`) | `mac = SipHash("SEED" \|\| sid \|\| hctr)` (constant-time verify; rejects `sid==0` or `hctr <= sec_host_ctr`) |
| **`ENC-EVT`** | Node -> Host | `ED 23 <ctr:u32le> <ct:2B> <mac:8B>` (`16 B`) | `ks = SipHash("EKS" \|\| sid \|\| ctr)`; `ct = [evt_type, state] ^ ks[0..1]`; `mac = SipHash("EMAC" \|\| sid \|\| ctr \|\| ct)` (`evt_type`: `0x01`=reed change, `0x02`=button) |
| **`ENC-TELEM`** | Node -> Host | `ED 25 <ctr:u24le> <ct:7B> <mac:6B>` (`18 B`) | `ks = SipHash("TKS" \|\| sid \|\| ctr32)`; `pt = <p_01hpa:u16le><t_01c:i16le><vbat_mv:u16le><reed:u8>`; `ct = pt ^ ks[0..6]`; `mac = SipHash("TMAC" \|\| sid \|\| ctr32 \|\| ct)[0..5]` |
| **`OTA_TRIGGER`** | Host -> Node | `ED 09 <hctr:u32le> <mac:8B>` (`14 B`) | `mac = SipHash("OTA" \|\| sid \|\| hctr)`; honored **only** when `ota_window_open == 1` (e.g. button press); writes `0xB007CAFE` to `0x09F0` and jumps to `QACBL2` |
| **`POLL_TELEM`** | Host -> Node | `ED 10` (`2 B`) | Requests an immediate `ENC-TELEM` packet while RX window is open |

#### Reference Python Decoder for `ENC-TELEM` (`0xED 0x25`)
```python
import struct

def decode_enc_telem(payload: bytes, psk: bytes, session_id: int, last_ctr: int, siphash24_fn):
    """Verify MAC and decrypt 18-byte QAC910 ENC-TELEM (0xED 0x25). Returns dict or None."""
    if len(payload) < 18 or payload[0] != 0xED or payload[1] != 0x25:
        return None
    ctr = payload[2] | (payload[3] << 8) | (payload[4] << 16)
    if ctr <= last_ctr:
        return None  # Replay rejected
    ct, rx_mac = payload[5:12], payload[12:18]
    exp_mac = siphash24_fn(psk, b"TMAC" + struct.pack("<II", session_id, ctr) + ct)[:6]
    if rx_mac != exp_mac:
        return None  # Forged / corrupted
    ks = siphash24_fn(psk, b"TKS" + struct.pack("<II", session_id, ctr))
    pt = bytes(c ^ k for c, k in zip(ct, ks[:7]))
    p_01hpa, t_01c, vbat_mv, reed = struct.unpack("<HhHB", pt)
    return {
        "ctr": ctr,
        "pressure_hpa": p_01hpa / 10.0,
        "temp_c": t_01c / 10.0,
        "vbat_mv": vbat_mv,
        "reed1_open": bool(reed & 0x01),
        "reed2_open": bool(reed & 0x02),
    }
```

#### Verified Hardware Performance Benchmarks (24.6-Hour Continuous Soak Test)
Measured on a repurposed `QAC910` running bare-metal firmware (`P1.3` TX switch active, `0x01 = 0x0818` centered FSK, `R_ref = 220.0 Ω` ratiometric `NTC 1k`):
- **RF Link Reliability:** `1,489 / 1,494` frames delivered (**`99.67%`**), **`0`** unexpected reboots.
- **Signal Strength (RSSI):** **`-14.5 dBm`** at `1.5 m` line-of-sight; **`-59.3 dBm`** indoors through walls (`+47.5 dB` gain vs. unswitched `P1.3`).
- **Temperature Accuracy (co-located against calibrated Siemens `QAW910` reference):** mean offset **`+0.10 °C`**, `RMSE = 0.16 °C`, step-to-step noise **`0.083 °C`**.
- **Reed-Switch Responsiveness:** `100%` instantaneous interrupt wakeup (`< 150 ms` to host) from `~1.8 µA` `LPM3` sleep.

---

### 11. Quick Troubleshooting Checklist & Critical Pitfalls

- **Very weak TX RSSI (`-105 dBm` indoors or `-75 dBm` at 1 m):**
  - You forgot to drive **`P1.3` LOW** during `tda_enter_tx()`! Always drive `P1.3 = LOW` for TX and release `P1.3` to `Hi-Z` immediately after TX ends.
- **High sleep current (`> 100 µA` instead of `~1.8 µA`):**
  - Check all five sleep-leakage paths: (1) `P1.3` left LOW instead of `Hi-Z`, (2) `P4.7` (`MS5534` `VDD`) left LOW instead of `Hi-Z`, (3) `P5SEL |= BIT6` (`32.768 kHz` `ACLK`) left enabled, (4) `P6DIR != 0` (`NTC` bridge left energized), or (5) `P3.4` (`TDA5250 PWD_DD`) left LOW.
- **Board fails to power up or shorts during bench flashing:**
  - Verify GND is connected to **`O2`**, **not `I1`** (`I1` is the raw `VBATT` rail).
- **`NTC 1k` reads `2–4 °C` too cold:**
  - Sample `INCH_3` (`V(P6.3)`) live under load instead of assuming `4095`, wait `280 ms` (`> 11 τ`) for the `2.20 kΩ × 10 µF` filter to settle, and use `R_ref = 220.0 Ω` with the `B25/85 = 3419 K` curve.
- **`SX1301` LoRa gateway drops telemetry or OTA packets with bad CRC / wrong RSSI:**
  - Ensure the total Manchester-encoded frame after `0x7696` is **`<= 84` bytes (`L <= 35`)** and always append **`4 × 0x55`** postamble bytes after the final Manchester byte.
- **Wireless OTA RX misses packets despite good TX RSSI:**
  - Turn **both LEDs (`P2.3`, `P2.4`) completely OFF** during RF RX windows (switching current on the `MAX1675` boost rail degrades `TDA5250` `-111 dBm` RX sensitivity), and verify `P1.3` is `Hi-Z` and `P3.6` (`CLKOUT`) is `Hi-Z`.

---

## License & Disclaimer

- **License:** This documentation and its original photos are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
- **Trademark & Non-Affiliation Disclaimer:** *Siemens* and *Synco Living* are trademarks of Siemens AG. This is an independent community hardware and protocol documentation project and is not affiliated with, endorsed by, or supported by Siemens AG.
