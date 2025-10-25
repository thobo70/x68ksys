# SCC68070 Microprocessor - Technical Documentation

**Philips/NXP Semiconductors**  
**Product Specification: November 1990**

---

## Table of Contents

1. [Overview](#overview)
2. [Key Features](#key-features)
3. [General Description](#general-description)
4. [Package Options](#package-options)
5. [Pin Descriptions](#pin-descriptions)
   - [PLCC-84 Pinout](#plcc-84-pinout)
   - [QFP-120 Pinout](#qfp-120-pinout)
6. [Functional Block Diagram](#functional-block-diagram)
7. [Architecture](#architecture)
8. [CPU Core](#cpu-core)
9. [On-Chip Peripherals](#on-chip-peripherals)
10. [Memory Management](#memory-management)
11. [Bus Interface](#bus-interface)
12. [Interrupt System](#interrupt-system)
13. [DMA Controller](#dma-controller)
14. [Timers](#timers)
15. [UART](#uart)
16. [I²C Interface](#i2c-interface)
17. [Electrical Characteristics](#electrical-characteristics)
18. [Design Considerations](#design-considerations)

---

## Overview

The **SCC68070** is a highly integrated 16/32-bit microprocessor designed by Philips Semiconductors for the CD-i (Compact Disc Interactive) system and other embedded applications. It combines a 68000-compatible CPU core with numerous on-chip peripherals to reduce system cost and complexity.

### Document Date
- Product Specification: November 26, 1990

### Technology
- CMOS process technology
- Maximum crystal frequency: 35 MHz
- Maximum internal clock frequency: 17.5 MHz (derived from crystal/2)

---

## Key Features

### CPU Core
- **32-bit internal architecture**
- **16-bit external data bus** (D0-D15)
- **24-bit address bus** (A1-A23) providing 16 MB addressing range
- **Fully 68000 object code compatible**
- 56 powerful instruction types
- 14 addressing modes
- 5 basic data types (bit, byte, word, long-word, BCD)

### Integrated Peripherals
- **2-channel DMA controller**
- **On-chip Memory Management Unit (MMU)** with virtual memory support
- **UART** serial interface with programmable baud rate
- **I²C-bus** interface for peripheral expansion
- **16-bit timer/counter** with two 16-bit match/count/capture registers
- **Enhanced interrupt controller** with 7 priority levels

### Interrupt System
- 4 decoded interrupt inputs (IN2, IN4, IN5, NMI)
- 2 programmable latched interrupt inputs (INT1, INT2)
- Decoded interrupt acknowledge outputs
- Vectored and auto-vectored interrupt support
- Non-maskable interrupt (NMI) support

### Bus Features
- Bus interface similar to 68000
- Enhanced bus error handling with full recovery capability
- Memory-mapped I/O
- Built-in clock generator
- Bus arbitration for external DMA devices

---

## General Description

The SCC68070 is a 16/32-bit central processing unit suitable for use in a large variety of applications. It is fully object code compatible with the Motorola 68000, meaning software developed for the 68000 will run unmodified on the SCC68070.

By integrating standard and advanced peripheral functions on-chip, the SCC68070 drastically reduces system costs by:
- Eliminating the need for external peripheral chips
- Reducing PCB complexity
- Lowering power consumption
- Improving system reliability

The internal architecture is built around an internal bus interconnecting the CPU and the various on-chip peripheral functions. Each function has several dedicated connections to external circuitry.

### Key Capabilities

The SCC68070 can be programmed with two of the following timer options simultaneously:
- **Pulse generator**
- **External event counter**
- **Reference timer**

The on-chip clock generator provides a half crystal frequency clock signal (CKOUT) for CPU and peripheral interfaces.

---

## Package Options

The SCC68070 is available in two package types:

### PLCC-84 (Plastic Leaded Chip Carrier)
- **84 pins**
- **Package Code:** SOT189CG, AGA
- Suitable for surface-mount applications

### QFP-120 (Quad Flat Pack)
- **120 pins**
- **Package Code:** SOT220
- Additional pins for better power distribution and signal integrity
- Many pins are NC (No Connect) or Reserved

### Available Speed Grades

| Part Number Suffix | Crystal Frequency | Internal Clock | Temperature Range |
|-------------------|-------------------|----------------|-------------------|
| CBA84 / CBB       | 25 MHz (12.5 MHz) | 12.5 MHz      | 0°C to 70°C      |
| CCA84 / CCB       | 30 MHz (15.0 MHz) | 15.0 MHz      | 0°C to 70°C      |
| CDA84 / CDB       | 35 MHz (17.5 MHz) | 17.5 MHz      | 0°C to 70°C      |
| ABA84 / ABB       | 25 MHz (12.5 MHz) | 12.5 MHz      | -40°C to 85°C    |
| ACA84 / ACB       | 30 MHz (15.0 MHz) | 15.0 MHz      | -40°C to 85°C    |
| ADA84 / ADB       | 35 MHz (17.5 MHz) | 17.5 MHz      | -40°C to 85°C    |

**Note:** The internal clock frequency is derived by dividing the crystal frequency by 2.

---

## Pin Descriptions

The SCC68070 signals are organized into functional groups:
- **Power and Ground**
- **Address Bus**
- **Data Bus**
- **Bus Control**
- **Bus Arbitration (DMA)**
- **Interrupt System**
- **Clock**
- **System Control**
- **DMA Handshake**
- **Timers**
- **UART**
- **I²C Bus**

### Signal Types and Drive Characteristics

| Type | Description |
|------|-------------|
| **I** | Input |
| **O** | Output |
| **I/O** | Bidirectional |
| **PWR** | Power/Ground |

| Drive Type | Description |
|------------|-------------|
| **PP** | Push-Pull output (standard output driver) |
| **3S** | 3-State output (tri-state, can be high-impedance) |
| **OD** | Open-Drain output (requires external pull-up resistor) |

| Polarity | Description |
|----------|-------------|
| **H** | Active HIGH |
| **L** | Active LOW |

---

## PLCC-84 Pinout

### Complete Pin Table

| Pin | Signal | Type | Polarity | Drive | Group | Function |
|-----|--------|------|----------|-------|-------|----------|
| 1 | VDD | PWR | - | - | POWER | Power supply (+5V nominal) |
| 2 | D6 | I/O | H | 3S | DATA | Data bus bit 6 |
| 3 | D5 | I/O | H | 3S | DATA | Data bus bit 5 |
| 4 | D4 | I/O | H | 3S | DATA | Data bus bit 4 |
| 5 | D3 | I/O | H | 3S | DATA | Data bus bit 3 |
| 6 | D2 | I/O | H | 3S | DATA | Data bus bit 2 |
| 7 | D1 | I/O | H | 3S | DATA | Data bus bit 1 |
| 8 | D0 | I/O | H | 3S | DATA | Data bus bit 0 (LSB) |
| 9 | BG | O | L | PP | DMA | Bus Grant (active LOW) |
| 10 | BGACK | I/O | L | OD | DMA | Bus Grant Acknowledge (open drain) |
| 11 | BR | I | L | - | DMA | Bus Request (active LOW) |
| 12 | REQ1 | I | L | - | DMA | DMA Request 1 (active LOW) |
| 13 | ACK1 | O | L | PP | DMA | DMA Acknowledge 1 (active LOW) |
| 14 | REQ2 | I | L | - | DMA | DMA Request 2 (active LOW) |
| 15 | ACK2 | O | L | PP | DMA | DMA Acknowledge 2 (active LOW) |
| 16 | DONE | I/O | L | OD | DMA | DMA Done (open drain) |
| 17 | DTC | O | L | OD | DMA | Device Transfer Complete (open drain) |
| 18 | RDY | I | L | - | BUS_CTRL | Device Ready (active LOW) |
| 19 | AS | O | L | 3S | BUS_CTRL | Address Strobe (active LOW) |
| 20 | UDS | O | L | 3S | BUS_CTRL | Upper Data Strobe (active LOW) |
| 21 | LDS | O | L | 3S | BUS_CTRL | Lower Data Strobe (active LOW) |
| 22 | VSS | PWR | - | - | GROUND | Ground |
| 23 | R/W | O | L | 3S | BUS_CTRL | Read/Write (H=Read, L=Write) |
| 24 | DTACK | I | L | - | BUS_CTRL | Data Transfer Acknowledge |
| 25 | AV | I | L | - | SYSTEM | Autovector (active LOW) |
| 26 | BERR | I/O | L | OD | SYSTEM | Bus Error (open drain) |
| 27 | HALT | I/O | L | OD | SYSTEM | Halt (open drain, bidirectional) |
| 28 | RESET | I/O | L | OD | SYSTEM | Reset (open drain, bidirectional) |
| 29 | CKOUT | O | H | PP | CLOCK | Clock Output (system reference) |
| 30 | XTAL1 | I | H | - | CLOCK | Crystal Input 1 (or ext. clock) |
| 31 | XTAL2 | I | H | - | CLOCK | Crystal Input 2 |
| 32 | A1 | O | H | 3S | ADDRESS | Address bit 1 |
| 33 | A2 | O | H | 3S | ADDRESS | Address bit 2 |
| 34 | A3 | O | H | 3S | ADDRESS | Address bit 3 |
| 35 | A4 | O | H | 3S | ADDRESS | Address bit 4 |
| 36 | A5 | O | H | 3S | ADDRESS | Address bit 5 |
| 37 | A6 | O | H | 3S | ADDRESS | Address bit 6 |
| 38 | A7 | O | H | 3S | ADDRESS | Address bit 7 |
| 39 | A8 | O | H | 3S | ADDRESS | Address bit 8 |
| 40 | A9 | O | H | 3S | ADDRESS | Address bit 9 |
| 41 | A10 | O | H | 3S | ADDRESS | Address bit 10 |
| 42 | A11 | O | H | 3S | ADDRESS | Address bit 11 |
| 43 | VDD | PWR | - | - | POWER | Power supply (+5V nominal) |
| 44 | A12 | O | H | 3S | ADDRESS | Address bit 12 |
| 45 | A13 | O | H | 3S | ADDRESS | Address bit 13 |
| 46 | A14 | O | H | 3S | ADDRESS | Address bit 14 |
| 47 | A15 | O | H | 3S | ADDRESS | Address bit 15 |
| 48 | A16 | O | H | 3S | ADDRESS | Address bit 16 |
| 49 | A17 | O | H | 3S | ADDRESS | Address bit 17 |
| 50 | A18 | O | H | 3S | ADDRESS | Address bit 18 |
| 51 | A19 | O | H | 3S | ADDRESS | Address bit 19 |
| 52 | A20 | O | H | 3S | ADDRESS | Address bit 20 |
| 53 | A21 | O | H | 3S | ADDRESS | Address bit 21 |
| 54 | A22 | O | H | 3S | ADDRESS | Address bit 22 |
| 55 | A23 | O | H | 3S | ADDRESS | Address bit 23 (MSB) |
| 56 | IACK7 | O | L | PP | INTERRUPT | Interrupt Acknowledge 7 (NMI) |
| 57 | NMI | I | L | - | INTERRUPT | Non-Maskable Interrupt (level 7) |
| 58 | IACK5 | O | L | PP | INTERRUPT | Interrupt Acknowledge 5 |
| 59 | IN5 | I | L | - | INTERRUPT | Interrupt Priority Input 5 |
| 60 | INT2 | I | L | - | INTERRUPT | Latched Interrupt Input 2 |
| 61 | INT1 | I | L | - | INTERRUPT | Latched Interrupt Input 1 |
| 62 | IACK4 | O | L | PP | INTERRUPT | Interrupt Acknowledge 4 |
| 63 | IN4 | I | L | - | INTERRUPT | Interrupt Priority Input 4 |
| 64 | VSS | PWR | - | - | GROUND | Ground |
| 65 | IACK2 | O | L | PP | INTERRUPT | Interrupt Acknowledge 2 |
| 66 | IN2 | I | L | - | INTERRUPT | Interrupt Priority Input 2 |
| 67 | T2 | I/O | H | 3S | TIMER | Timer 2 I/O (capture/output) |
| 68 | T1 | I/O | H | 3S | TIMER | Timer 1 I/O (capture/output) |
| 69 | XCKI | I | H | - | UART | External Clock Input (baud rate) |
| 70 | CTS | I | L | - | UART | Clear To Send (active LOW) |
| 71 | RTS | O | L | PP | UART | Request To Send (active LOW) |
| 72 | RXD | I | H | - | UART | Receive Data (serial input) |
| 73 | TXD | O | H | PP | UART | Transmit Data (serial output) |
| 74 | SDA | I/O | H | OD | I2C | I²C Serial Data (open drain) |
| 75 | SCL | I/O | H | OD | I2C | I²C Serial Clock (open drain) |
| 76 | D15 | I/O | H | 3S | DATA | Data bus bit 15 (MSB) |
| 77 | D14 | I/O | H | 3S | DATA | Data bus bit 14 |
| 78 | D13 | I/O | H | 3S | DATA | Data bus bit 13 |
| 79 | D12 | I/O | H | 3S | DATA | Data bus bit 12 |
| 80 | D11 | I/O | H | 3S | DATA | Data bus bit 11 |
| 81 | D10 | I/O | H | 3S | DATA | Data bus bit 10 |
| 82 | D9 | I/O | H | 3S | DATA | Data bus bit 9 |
| 83 | D8 | I/O | H | 3S | DATA | Data bus bit 8 |
| 84 | D7 | I/O | H | 3S | DATA | Data bus bit 7 |

### PLCC-84 Pin Summary

- **Total Pins:** 84
- **Signal Pins:** 80
- **Power (VDD):** 2 pins (1, 43)
- **Ground (VSS):** 2 pins (22, 64)

### Open-Drain Pins (Require External Pull-up Resistors)

The following pins have open-drain outputs and require external 4.7kΩ pull-up resistors to VDD:

- **Pin 10:** BGACK (Bus Grant Acknowledge)
- **Pin 16:** DONE (DMA Done)
- **Pin 17:** DTC (Device Transfer Complete)
- **Pin 26:** BERR (Bus Error)
- **Pin 27:** HALT (Halt)
- **Pin 28:** RESET (Reset)
- **Pin 74:** SDA (I²C Serial Data)
- **Pin 75:** SCL (I²C Serial Clock)

---

## QFP-120 Pinout

### Complete Pin Table

| Pin | Signal | Type | Polarity | Drive | Group | Function |
|-----|--------|------|----------|-------|-------|----------|
| 1-5 | NC | NC | - | - | - | No Connect - do not use |
| 6 | ACK1 | O | L | PP | DMA | DMA Acknowledge 1 |
| 7 | REQ2 | I | L | - | DMA | DMA Request 2 |
| 8 | ACK2 | O | L | PP | DMA | DMA Acknowledge 2 |
| 9 | DONE | I/O | L | OD | DMA | DMA Done (open drain) |
| 10 | DTC | O | L | OD | DMA | Device Transfer Complete (open drain) |
| 11 | RDY | I | L | - | BUS_CTRL | Device Ready |
| 12 | RESERVED | NC | - | - | - | Reserved - do not connect |
| 13 | AS | O | L | 3S | BUS_CTRL | Address Strobe |
| 14 | UDS | O | L | 3S | BUS_CTRL | Upper Data Strobe |
| 15 | LDS | O | L | 3S | BUS_CTRL | Lower Data Strobe |
| 16-17 | VSS | PWR | - | - | GROUND | Ground |
| 18 | R/W | O | L | 3S | BUS_CTRL | Read/Write |
| 19 | DTACK | I | L | - | BUS_CTRL | Data Transfer Acknowledge |
| 20 | AV | I | L | - | SYSTEM | Autovector |
| 21 | BERR | I/O | L | OD | SYSTEM | Bus Error (open drain) |
| 22 | HALT | I/O | L | OD | SYSTEM | Halt (open drain) |
| 23 | RESET | I/O | L | OD | SYSTEM | Reset (open drain) |
| 24 | CKOUT | O | H | PP | CLOCK | Clock Output |
| 25 | XTAL1 | I | H | - | CLOCK | Crystal Input 1 |
| 26 | XTAL2 | I | H | - | CLOCK | Crystal Input 2 |
| 27-31 | NC | NC | - | - | - | No Connect |
| 32 | A1 | O | H | 3S | ADDRESS | Address bit 1 |
| 33 | A2 | O | H | 3S | ADDRESS | Address bit 2 |
| 34 | A3 | O | H | 3S | ADDRESS | Address bit 3 |
| 35 | A4 | O | H | 3S | ADDRESS | Address bit 4 |
| 36 | A5 | O | H | 3S | ADDRESS | Address bit 5 |
| 37 | A6 | O | H | 3S | ADDRESS | Address bit 6 |
| 38 | A7 | O | H | 3S | ADDRESS | Address bit 7 |
| 39 | A8 | O | H | 3S | ADDRESS | Address bit 8 |
| 40 | A9 | O | H | 3S | ADDRESS | Address bit 9 |
| 41 | A10 | O | H | 3S | ADDRESS | Address bit 10 |
| 42 | A11 | O | H | 3S | ADDRESS | Address bit 11 |
| 43-44 | NC | NC | - | - | - | No Connect |
| 45-46 | VDD | PWR | - | - | POWER | Power supply (+5V) |
| 47 | A12 | O | H | 3S | ADDRESS | Address bit 12 |
| 48 | A13 | O | H | 3S | ADDRESS | Address bit 13 |
| 49 | A14 | O | H | 3S | ADDRESS | Address bit 14 |
| 50 | A15 | O | H | 3S | ADDRESS | Address bit 15 |
| 51 | A16 | O | H | 3S | ADDRESS | Address bit 16 |
| 52 | RESERVED | NC | - | - | - | Reserved |
| 53 | A17 | O | H | 3S | ADDRESS | Address bit 17 |
| 54 | A18 | O | H | 3S | ADDRESS | Address bit 18 |
| 55 | A19 | O | H | 3S | ADDRESS | Address bit 19 |
| 56 | A20 | O | H | 3S | ADDRESS | Address bit 20 |
| 57 | A21 | O | H | 3S | ADDRESS | Address bit 21 |
| 58 | RESERVED | NC | - | - | - | Reserved |
| 59 | A22 | O | H | 3S | ADDRESS | Address bit 22 |
| 60-64 | NC | NC | - | - | - | No Connect |
| 65 | A23 | O | H | 3S | ADDRESS | Address bit 23 (MSB) |
| 66 | IACK7 | O | L | PP | INTERRUPT | Interrupt Acknowledge 7 (NMI) |
| 67 | NMI | I | L | - | INTERRUPT | Non-Maskable Interrupt |
| 68 | IACK5 | O | L | PP | INTERRUPT | Interrupt Acknowledge 5 |
| 69 | IN5 | I | L | - | INTERRUPT | Interrupt Priority Input 5 |
| 70 | RESERVED | NC | - | - | - | Reserved |
| 71 | INT2 | I | L | - | INTERRUPT | Latched Interrupt Input 2 |
| 72 | INT1 | I | L | - | INTERRUPT | Latched Interrupt Input 1 |
| 73 | IACK4 | O | L | PP | INTERRUPT | Interrupt Acknowledge 4 |
| 74 | IN4 | I | L | - | INTERRUPT | Interrupt Priority Input 4 |
| 75-76 | VSS | PWR | - | - | GROUND | Ground |
| 77 | IACK2 | O | L | PP | INTERRUPT | Interrupt Acknowledge 2 |
| 78 | IN2 | I | L | - | INTERRUPT | Interrupt Priority Input 2 |
| 79 | T2 | I/O | H | 3S | TIMER | Timer 2 I/O |
| 80 | T1 | I/O | H | 3S | TIMER | Timer 1 I/O |
| 81 | XCKI | I | H | - | UART | External Clock Input |
| 82 | CTS | I | L | - | UART | Clear To Send |
| 83 | RTS | O | L | PP | UART | Request To Send |
| 84 | RXD | I | H | - | UART | Receive Data |
| 85 | TXD | O | H | PP | UART | Transmit Data |
| 86-91 | NC | NC | - | - | - | No Connect |
| 92 | SDA | I/O | H | OD | I2C | I²C Serial Data (open drain) |
| 93 | RESERVED | NC | - | - | - | Reserved |
| 94 | SCL | I/O | H | OD | I2C | I²C Serial Clock (open drain) |
| 95 | D15 | I/O | H | 3S | DATA | Data bit 15 (MSB) |
| 96 | D14 | I/O | H | 3S | DATA | Data bit 14 |
| 97 | D13 | I/O | H | 3S | DATA | Data bit 13 |
| 98 | D12 | I/O | H | 3S | DATA | Data bit 12 |
| 99 | RESERVED | NC | - | - | - | Reserved |
| 100 | D11 | I/O | H | 3S | DATA | Data bit 11 |
| 101 | D10 | I/O | H | 3S | DATA | Data bit 10 |
| 102 | D9 | I/O | H | 3S | DATA | Data bit 9 |
| 103 | D8 | I/O | H | 3S | DATA | Data bit 8 |
| 104 | D7 | I/O | H | 3S | DATA | Data bit 7 |
| 105-106 | VDD | PWR | - | - | POWER | Power supply (+5V) |
| 107-108 | RESERVED | NC | - | - | - | Reserved |
| 109 | D6 | I/O | H | 3S | DATA | Data bit 6 |
| 110 | D5 | I/O | H | 3S | DATA | Data bit 5 |
| 111 | D4 | I/O | H | 3S | DATA | Data bit 4 |
| 112 | D3 | I/O | H | 3S | DATA | Data bit 3 |
| 113 | D2 | I/O | H | 3S | DATA | Data bit 2 |
| 114 | D1 | I/O | H | 3S | DATA | Data bit 1 |
| 115 | D0 | I/O | H | 3S | DATA | Data bit 0 (LSB) |
| 116 | BG | O | L | PP | DMA | Bus Grant |
| 117 | BGACK | I/O | L | OD | DMA | Bus Grant Acknowledge (open drain) |
| 118 | BR | I | L | - | DMA | Bus Request |
| 119 | REQ1 | I | L | - | DMA | DMA Request 1 |
| 120 | NC | NC | - | - | - | No Connect |

### QFP-120 Pin Summary

- **Total Pins:** 120
- **Signal Pins:** 80
- **Power (VDD):** 4 pins (45, 46, 105, 106)
- **Ground (VSS):** 4 pins (16, 17, 75, 76)
- **Reserved:** 8 pins (12, 52, 58, 70, 93, 99, 107, 108)
- **No Connect:** 24 pins

### QFP-120 Open-Drain Pins

The following pins require external 4.7kΩ pull-up resistors to VDD:

- **Pin 9:** DONE
- **Pin 10:** DTC
- **Pin 21:** BERR
- **Pin 22:** HALT
- **Pin 23:** RESET
- **Pin 92:** SDA
- **Pin 94:** SCL
- **Pin 117:** BGACK

---

## Functional Block Diagram

The SCC68070 internal architecture consists of:

```
┌─────────────────────────────────────────────────────────────┐
│                        SCC68070                              │
│                                                              │
│  ┌──────────┐      ┌────────────────┐                      │
│  │          │      │                │                       │
│  │   CPU    │◄────►│  INTERNAL BUS  │                      │
│  │  68000   │      │                │                       │
│  │   Core   │      └────────────────┘                      │
│  │          │             │                                 │
│  └──────────┘             │                                 │
│       │                   │                                 │
│       │            ┌──────┴──────┐                         │
│       │            │             │                          │
│  ┌────▼────┐  ┌───▼───┐    ┌───▼───┐                     │
│  │   MMU   │  │ DMA 1 │    │ DMA 2 │                      │
│  │  Unit   │  │Channel│    │Channel│                       │
│  └─────────┘  └───────┘    └───────┘                      │
│                   │             │                           │
│  ┌──────────┐ ┌──▼─────┐  ┌───▼────┐                     │
│  │Interrupt │ │ Timer  │  │  UART  │                      │
│  │ Handler  │ │Counter │  │Interface│                     │
│  └──────────┘ └────────┘  └────────┘                      │
│                                │                            │
│  ┌──────────┐           ┌─────▼──────┐                    │
│  │   I²C    │           │   Clock    │                     │
│  │Interface │           │ Generator  │                     │
│  └──────────┘           └────────────┘                     │
│                                                              │
│  External Pins: A1-A23, D0-D15, Control Signals            │
└─────────────────────────────────────────────────────────────┘
```

### Major Functional Units

1. **CPU Core** - 68000-compatible processor with 32-bit internal architecture
2. **MMU** - Memory Management Unit for address translation and protection
3. **DMA Controllers** - Two independent DMA channels
4. **Interrupt Handler** - Programmable interrupt controller
5. **Timer/Counter** - 16-bit timer with two match/capture registers
6. **UART** - Serial communication interface
7. **I²C Interface** - Two-wire serial bus interface
8. **Clock Generator** - On-chip oscillator and clock distribution

---

## Architecture

### Internal Structure

The SCC68070 features a **32-bit internal architecture** while maintaining a **16-bit external data bus** for compatibility and cost reduction. This hybrid approach provides:

- High internal processing throughput
- Efficient external bus utilization
- Reduced pin count and system cost

### Programming Model

The SCC68070 programming model is identical to the Motorola 68000 and contains:

#### Data Registers (32-bit)
- **D0 to D7** - Eight general-purpose data registers
- Support byte (8-bit), word (16-bit), and long-word (32-bit) operations

#### Address Registers (32-bit)
- **A0 to A6** - Seven general-purpose address registers
- **A7 (SP)** - System/User Stack Pointer
- Can be used as software stack pointers and base address registers
- Support word and long-word address operations

#### Program Counter
- **PC** - 32-bit Program Counter

#### Status Register
- **SR** - 16-bit Status Register containing:
  - System/User mode bit
  - Interrupt mask level (3 bits)
  - Condition code flags (Carry, Overflow, Zero, Negative, Extend)

All seventeen registers can be used as index registers.

### Data Types

The SCC68070 supports five basic data types:

1. **Bit Data** - Individual bit manipulation
2. **Integer Data (8-bit)** - Byte operations
3. **Integer Data (16-bit)** - Word operations
4. **Integer Data (32-bit)** - Long-word operations
5. **BCD Data** - Binary Coded Decimal

### Addressing Modes

The SCC68070 supports **14 addressing modes**:

1. Register Direct (Data/Address)
2. Register Indirect
3. Register Indirect with Postincrement
4. Register Indirect with Predecrement
5. Register Indirect with Displacement
6. Register Indirect with Index
7. Absolute Short
8. Absolute Long
9. Program Counter with Displacement
10. Program Counter with Index
11. Immediate
12. Status Register
13. Condition Code Register
14. Implied

### Instruction Set

The SCC68070 implements **56 powerful instruction types** organized into groups:

- **Data Movement** - MOVE, MOVEA, MOVEM, MOVEQ, EXG, SWAP, LEA, PEA
- **Integer Arithmetic** - ADD, SUB, MULS, MULU, DIVS, DIVU, NEG, CLR, EXT
- **Logical Operations** - AND, OR, EOR, NOT
- **Shift and Rotate** - ASL, ASR, LSL, LSR, ROL, ROR, ROXL, ROXR
- **Bit Manipulation** - BSET, BCLR, BCHG, BTST
- **BCD Operations** - ABCD, SBCD, NBCD
- **Program Control** - Bcc, DBcc, Scc, JMP, JSR, BSR, RTS, RTR, RTE
- **System Control** - TRAP, TRAPV, CHK, ILLEGAL, RESET, NOP, STOP
- **Multiprocessor** - TAS, LINK, UNLK

---

## CPU Core

### 68000 Compatibility

The SCC68070 is **fully object code compatible** with the Motorola 68000, meaning:
- All 68000 programs run without modification
- Both source and object code are compatible
- Programmer's model is identical
- Instruction set is the same

### Differences from 68000

While maintaining software compatibility, the SCC68070 differs from the 68000 in several key areas:

#### Enhanced Bus Error Handling
- The SCC68070 enables **full recovery from bus errors**
- Unlike the 68000, the SCC68070 saves additional state information
- Instruction registers and temporary registers are saved during bus errors
- A RERUN bit in the special status word controls retry behavior

#### Different Internal Timing
- The internal architecture uses CMOS technology
- Instruction execution timing is completely different from the 68000
- Bus timing is similar but optimized for the integrated peripherals
- Maximum internal clock frequency: 17.5 MHz

#### Enhanced Features
- Integrated MMU (not present in 68000)
- On-chip DMA controllers
- Integrated peripherals (UART, I²C, Timers)
- Enhanced interrupt handling

---

## On-Chip Peripherals

### Overview

The SCC68070 integrates several peripheral functions to reduce external component count:

1. **Memory Management Unit (MMU)**
2. **2-Channel DMA Controller**
3. **Interrupt Controller**
4. **Timer/Counter with Capture/Compare**
5. **UART (Universal Asynchronous Receiver/Transmitter)**
6. **I²C Bus Interface**

All peripheral registers are **memory-mapped** and can only be accessed in **SUPERVISOR mode** (S-bit set in the Processor Status Word).

---

## Memory Management

### On-Chip MMU

The SCC68070 includes an integrated Memory Management Unit that provides:

- **Virtual memory support**
- **Address translation**
- **Memory protection**
- **Bus error generation** for protection violations

### Address Space

- **24-bit address bus** (A1-A23)
- **16 MB direct addressing range** (2²⁴ = 16,777,216 bytes)
- **Memory-mapped I/O**

### Memory Organization

All peripheral registers are mapped into a separate memory space accessible only in supervisor mode. The CPU uses memory-mapped addressing for all I/O operations.

---

## Bus Interface

### Bus Signals

#### Address Bus
- **A1-A23** - 23-bit address bus (byte addressing, LSB implicit)
- 16 MB addressing capability
- 3-state outputs

#### Data Bus
- **D0-D15** - 16-bit bidirectional data bus
- 3-state, supports byte and word transfers
- Upper byte: D8-D15
- Lower byte: D0-D7

#### Bus Control
- **AS** - Address Strobe (active LOW)
- **UDS** - Upper Data Strobe (active LOW) - controls D8-D15
- **LDS** - Lower Data Strobe (active LOW) - controls D0-D7
- **R/W** - Read/Write (HIGH=Read, LOW=Write)
- **DTACK** - Data Transfer Acknowledge (active LOW)
- **RDY** - Device Ready (active LOW) - can insert wait states

### Bus Cycle Types

The SCC68070 supports:
- **Read cycles** - R/W HIGH
- **Write cycles** - R/W LOW
- **Byte transfers** - UDS or LDS asserted
- **Word transfers** - Both UDS and LDS asserted
- **Wait states** - Inserted by DTACK delay or RDY LOW

### Bus Arbitration

#### DMA Bus Control
- **BR** - Bus Request input (wired-OR, active LOW)
- **BG** - Bus Grant output (daisy chain, active LOW)
- **BGACK** - Bus Grant Acknowledge (open drain, active LOW)

The SCC68070 implements a three-wire bus arbitration scheme compatible with 68000 systems. External DMA devices can request bus control through BR, receive grant via BG, and acknowledge with BGACK.

**Important:** As long as BGACK is held LOW externally, the SCC68070 holds all bus signals in high-impedance state. Interrupts cannot be serviced while BGACK is asserted.

---

## Interrupt System

### Interrupt Architecture

The SCC68070 implements a sophisticated **7-level interrupt system** with:

- **7 interrupt priority levels** (0-7, where 7 is highest/NMI)
- **4 decoded interrupt inputs** (IN2, IN4, IN5, NMI)
- **2 programmable latched interrupt inputs** (INT1, INT2)
- **Decoded interrupt acknowledge outputs** (IACK2, IACK4, IACK5, IACK7)
- **Vectored and auto-vectored interrupt support**

### Interrupt Inputs

| Pin | Signal | Type | Description |
|-----|--------|------|-------------|
| 57 (PLCC) / 67 (QFP) | NMI | Input | Non-Maskable Interrupt (Level 7, highest priority) |
| 59 (PLCC) / 69 (QFP) | IN5 | Input | Decoded Interrupt Priority Input 5 |
| 63 (PLCC) / 74 (QFP) | IN4 | Input | Decoded Interrupt Priority Input 4 |
| 66 (PLCC) / 78 (QFP) | IN2 | Input | Decoded Interrupt Priority Input 2 |
| 60 (PLCC) / 71 (QFP) | INT2 | Input | Latched Interrupt Input 2 (programmable priority) |
| 61 (PLCC) / 72 (QFP) | INT1 | Input | Latched Interrupt Input 1 (programmable priority) |

### Interrupt Acknowledge Outputs

| Pin | Signal | Description |
|-----|--------|-------------|
| 56 (PLCC) / 66 (QFP) | IACK7 | Interrupt Acknowledge 7 (NMI) |
| 58 (PLCC) / 68 (QFP) | IACK5 | Interrupt Acknowledge 5 |
| 62 (PLCC) / 73 (QFP) | IACK4 | Interrupt Acknowledge 4 |
| 65 (PLCC) / 77 (QFP) | IACK2 | Interrupt Acknowledge 2 |

### Interrupt Types

#### Decoded Interrupts (IN2, IN4, IN5)
- Fixed priority levels
- Level-sensitive inputs (active LOW)

#### Latched Interrupts (INT1, INT2)
- Programmable priority levels
- Edge-sensitive (latched on falling edge)
- Minimum LOW pulse: 2 clock cycles

#### Non-Maskable Interrupt (NMI)
- Highest priority (Level 7)
- Cannot be masked
- Always enabled

### Autovector Support

The **AV** (Autovector) pin controls interrupt vector source:
- **AV LOW during IACK** - Processor calculates vector from fixed table
- **AV HIGH during IACK** - Peripheral must provide 8-bit vector on data bus

---

## DMA Controller

### Two-Channel DMA

The SCC68070 includes a sophisticated **2-channel DMA controller** for high-speed data transfers without CPU intervention.

### DMA Signals

| Signal | Pin (PLCC) | Pin (QFP) | Function |
|--------|------------|-----------|----------|
| REQ1 | 12 | 119 | DMA Request Channel 1 (active LOW) |
| ACK1 | 13 | 6 | DMA Acknowledge Channel 1 (active LOW) |
| REQ2 | 14 | 7 | DMA Request Channel 2 (active LOW) |
| ACK2 | 15 | 8 | DMA Acknowledge Channel 2 (active LOW) |
| RDY | 18 | 11 | Device Ready (active LOW) |
| DONE | 16 | 9 | DMA Done (active LOW, open drain) |
| DTC | 17 | 10 | Device Transfer Complete (active LOW, open drain) |

### DMA Operating Modes

#### Cycle-Stealing Mode
- REQ1/REQ2 inputs are **triggered by negative pulse**
- Pulse must occur at least one clock cycle before DTC
- DMA controller "steals" cycles from CPU
- CPU and DMA can coexist with minimal impact

#### Burst Mode
- REQ1/REQ2 inputs are **level-sensitive**
- DMA controller holds bus until REQ becomes inactive
- Maximum throughput for block transfers

### DMA Channel Features

- **Independent operation** - Both channels can be programmed separately
- **Memory-to-memory** transfers
- **Memory-to-peripheral** transfers
- **Peripheral-to-memory** transfers
- **Programmable transfer count**
- **Auto-increment addressing**

### DMA Handshake Protocol

1. Peripheral asserts **REQ1** or **REQ2**
2. DMA controller arbitrates for bus
3. DMA controller asserts **ACK1** or **ACK2** at start of cycle
4. Peripheral asserts **RDY** when data is ready
5. If RDY not asserted, DMA inserts wait states
6. Peripheral asserts **DTC** when transfer complete
7. DMA controller asserts **DONE** when all transfers finished

**Note:** RDY is not monitored by Channel 2 in dual address mode.

---

## Timers

### 16-bit Timer/Counter

The SCC68070 includes a **16-bit timer/counter** with two independently programmable **match/count/capture registers**.

### Timer Signals

| Signal | Pin (PLCC) | Pin (QFP) | Function |
|--------|------------|-----------|----------|
| T1 | 68 | 80 | Timer 1 I/O (3-state, bidirectional) |
| T2 | 67 | 79 | Timer 2 I/O (3-state, bidirectional) |

### Timer Modes

The SCC68070 timer can be programmed with **two of the following options simultaneously**:

#### 1. Pulse Generator
- Generates programmable-width output pulses on T1 or T2
- Useful for PWM applications
- Programmable period and duty cycle

#### 2. External Event Counter
- Counts external events on T1 or T2 inputs
- Useful for frequency measurement
- Event capture on rising or falling edges

#### 3. Reference Timer
- Free-running counter for time measurement
- Generates periodic interrupts
- Real-time clock applications

### Timer Features

- **16-bit resolution**
- **Two independent match/capture registers**
- **Programmable prescaler**
- **Interrupt generation** on match or capture events
- **Input capture** mode for precise timing measurement
- **Output compare** mode for waveform generation

---

## UART

### Universal Asynchronous Receiver/Transmitter

The SCC68070 includes a built-in UART for serial communication.

### UART Signals

| Signal | Pin (PLCC) | Pin (QFP) | Function |
|--------|------------|-----------|----------|
| TXD | 73 | 85 | Transmit Data (serial output, active HIGH) |
| RXD | 72 | 84 | Receive Data (serial input, active HIGH) |
| RTS | 71 | 83 | Request To Send (active LOW) |
| CTS | 70 | 82 | Clear To Send (active LOW) |
| XCKI | 69 | 81 | External Clock Input (baud rate reference) |

### UART Features

- **Programmable baud rate generator**
- **5, 6, 7, or 8 data bits**
- **1 or 2 stop bits**
- **Parity** - odd, even, or none
- **Full-duplex operation**
- **Hardware handshaking** (RTS/CTS)
- **External clock input** for precise baud rate control
- **Interrupt generation** on receive/transmit events
- **Error detection** - framing, parity, overrun

### Baud Rate Generation

The UART can generate baud rates using:
- **Internal clock** derived from system clock
- **External clock** via XCKI pin
- **Programmable divisor** for common baud rates

### UART Register Access

All UART registers are memory-mapped and accessible only in supervisor mode. The UART includes separate registers for:
- Transmit data
- Receive data
- Status/control
- Baud rate divisor

---

## I²C Interface

### Two-Wire Serial Bus

The SCC68070 includes an **I²C-bus interface** for easy and low-cost addition of peripherals.

### I²C Signals

| Signal | Pin (PLCC) | Pin (QFP) | Function |
|--------|------------|-----------|----------|
| SDA | 74 | 92 | Serial Data (bidirectional, open drain) |
| SCL | 75 | 94 | Serial Clock (bidirectional, open drain) |

### I²C Features

- **Multi-master capable**
- **Standard I²C protocol**
- **7-bit and 10-bit addressing**
- **Programmable clock speed**
- **Interrupt generation**
- **Arbitration** for multi-master systems
- **Clock stretching** support

### External Requirements

Both SDA and SCL pins have **open-drain outputs** and require:
- **External pull-up resistors** (typically 4.7kΩ to VDD)
- Pull-up value depends on bus capacitance and speed

### I²C Applications

The I²C interface allows connection to:
- **External memory** (EEPROM, Flash)
- **Real-time clocks**
- **Temperature sensors**
- **A/D and D/A converters**
- **Display drivers**
- **Other microcontrollers**

---

## Electrical Characteristics

### Power Supply

- **VDD:** +5.0V ± 10% (4.5V to 5.5V)
- **VSS:** 0V (Ground)
- **Technology:** CMOS

### Power Pins

#### PLCC-84 Package
- **VDD pins:** 1, 43
- **VSS pins:** 22, 64

#### QFP-120 Package
- **VDD pins:** 45, 46, 105, 106
- **VSS pins:** 16, 17, 75, 76

### Clock Specifications

| Parameter | Symbol | Min | Typ | Max | Unit |
|-----------|--------|-----|-----|-----|------|
| Crystal Frequency | f_XTAL | - | - | 35 | MHz |
| Internal Clock Frequency | f_CLK | - | - | 17.5 | MHz |
| Clock Period | t_CLK | 57 | - | - | ns |

**Note:** Internal clock = Crystal frequency ÷ 2

### DC Characteristics

**Conditions:** VDD = 5.0V ± 10%, VSS = 0V, Temperature per type

| Parameter | Symbol | Min | Typ | Max | Unit |
|-----------|--------|-----|-----|-----|------|
| Input HIGH Voltage | VIH | 2.0 | - | VDD | V |
| Input LOW Voltage | VIL | VSS | - | 0.8 | V |
| Output HIGH Voltage | VOH | 2.4 | - | - | V |
| Output LOW Voltage | VOL | - | - | 0.5 | V |
| Input Leakage Current | IIL | - | - | ±10 | μA |

### AC Characteristics

Timing specifications vary by speed grade:

| Speed Grade | Crystal Freq | Internal Clock | Temperature Range |
|-------------|--------------|----------------|-------------------|
| 12.5 MHz | 25 MHz | 12.5 MHz | 0°C to 70°C or -40°C to 85°C |
| 15.0 MHz | 30 MHz | 15.0 MHz | 0°C to 70°C or -40°C to 85°C |
| 17.5 MHz | 35 MHz | 17.5 MHz | 0°C to 70°C or -40°C to 85°C |

---

## Design Considerations

### Critical Design Requirements

#### 1. Open-Drain Pins - Pull-up Resistors Required

The following pins **MUST** have external pull-up resistors (4.7kΩ recommended to VDD):

| Pin | Signal | Function |
|-----|--------|----------|
| 10/117 | BGACK | Bus Grant Acknowledge |
| 16/9 | DONE | DMA Done |
| 17/10 | DTC | Device Transfer Complete |
| 26/21 | BERR | Bus Error |
| 27/22 | HALT | Halt |
| 28/23 | RESET | Reset |
| 74/92 | SDA | I²C Serial Data |
| 75/94 | SCL | I²C Serial Clock |

**Without pull-ups, these signals will not function correctly!**

#### 2. BGACK Pin Behavior

- **BGACK must remain HIGH** to allow SCC68070 bus access
- While BGACK is LOW (held by external device), SCC68070:
  - Holds all bus signals in high-impedance state
  - Cannot service interrupts
  - Is effectively "locked out" from the bus

#### 3. Reset and Halt

- **RESET + HALT together** → Enter Reset state
- **HALT alone** → CPU/DMA stops after current bus cycle
- **BERR + HALT together** → Bus cycle retry
- Both are open-drain bidirectional signals

#### 4. Crystal/Clock

- **XTAL1** can accept external clock if no crystal is used
- Crystal frequency is **divided by 2** for internal clock and CKOUT
- For 15 MHz internal operation, use 30 MHz crystal

#### 5. Device Ready (RDY)

- **RDY can be tied LOW permanently** for fast devices (no wait states)
- If device needs wait states, deassert RDY until data is ready
- Not monitored by DMA Channel 2 in dual address mode

#### 6. Supervisor Mode Access

- **All peripheral registers** can only be accessed in SUPERVISOR mode
- S-bit in Processor Status Word (PSW) must be set
- Memory-mapped separate from main memory

#### 7. 3-State Outputs

- All 3-state outputs enter high-impedance when:
  - Bus is released to external master
  - BGACK is asserted by external device
  - HALT is asserted

#### 8. Package Selection

**PLCC-84:**
- More compact
- 2 VDD, 2 VSS pins
- All 80 signal pins utilized

**QFP-120:**
- Better power distribution (4 VDD, 4 VSS)
- Improved signal integrity
- Many NC and Reserved pins (do not connect!)

#### 9. Reserved and NC Pins (QFP-120 only)

- **RESERVED pins:** Must not be connected (per datasheet)
- **NC (No Connect) pins:** Do not use, leave floating

### Typical Application Circuit Considerations

1. **Decoupling Capacitors**
   - 100nF ceramic capacitor at each VDD pin, close to IC
   - 10μF tantalum on VDD near IC

2. **Crystal Circuit**
   - Load capacitors typically 15-33pF each
   - Parallel with crystal based on crystal specification

3. **I²C Bus**
   - 4.7kΩ pull-ups on SDA and SCL
   - Lower resistance for higher speed or higher capacitance

4. **Reset Circuit**
   - External reset supervisor IC recommended
   - Pull-up resistor on RESET pin (4.7kΩ)
   - Reset button with debouncing

5. **Bus Termination**
   - Consider series termination resistors on address/data lines for EMI
   - Typically 22-33Ω near the SCC68070

---

## Programming Notes

### 68000 Compatibility

The SCC68070 is **fully object code compatible** with the 68000. Programs can be developed using:
- Standard 68000 assemblers
- 68000 C compilers
- 68000 development tools

### Key Differences to Consider

1. **Bus Error Recovery** - The SCC68070 provides enhanced bus error handling
2. **Instruction Timing** - Different from 68000 due to CMOS architecture
3. **Integrated Peripherals** - Additional memory-mapped registers for on-chip peripherals
4. **MMU Operation** - Optional virtual memory support

### Peripheral Programming

All peripheral functions are controlled through memory-mapped registers accessible only in supervisor mode. Typical programming sequence:

1. Enter supervisor mode
2. Configure peripheral registers
3. Enable interrupts if needed
4. Start peripheral operation
5. Handle interrupts or poll status

---

## Applications

The SCC68070 was specifically designed for:

- **CD-i (Compact Disc Interactive) systems** - Primary application
- **Multimedia applications**
- **Embedded control systems**
- **Industrial automation**
- **Telecommunications equipment**
- **Consumer electronics**

Its high level of integration makes it ideal for cost-sensitive applications requiring:
- 68000 compatibility
- Integrated peripherals
- DMA capability
- Serial communication (UART, I²C)

---

## References

### Primary Documentation

1. **SCC68070 Product Specification** - Philips Semiconductors, November 1990 (74 pages)
2. **SCC68070 User Manual, Part 1 - Hardware** - Detailed peripheral and programming information

### Related Documents

- Motorola 68000 User's Manual - For instruction set reference
- I²C-Bus Specification - Philips, for I²C interface details
- CD-i Full Functional Specification - Philips, for CD-i system integration

---

## Revision History

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | 2025-10-19 | Technical Documentation | Initial comprehensive documentation based on datasheet and pinout files |

---

## Notes

This document was compiled from:
- Official Philips SCC68070 Product Specification (November 1990) via OCR extraction
- PLCC-84 complete pinout specification
- QFP-120 complete pinout specification

The SCC68070 is a legacy component no longer in production but remains important for:
- CD-i system maintenance and preservation
- Retro computing projects
- Educational purposes

---

**Document prepared:** October 19, 2025  
**Based on:** Philips SCC68070 official documentation, November 26, 1990

---

*End of Document*
