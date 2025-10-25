# SCC66470 Video and System Controller - Technical Documentation

**Philips/NXP Semiconductors**  
**Product Specification: October 29, 1991**

---

## Table of Contents

1. [Overview](#overview)
2. [Key Features](#key-features)
3. [General Description](#general-description)
4. [Package Information](#package-information)
5. [Pin Descriptions](#pin-descriptions)
6. [Functional Block Diagram](#functional-block-diagram)
7. [Architecture](#architecture)
8. [System Interface](#system-interface)
9. [Memory Controller](#memory-controller)
10. [Video Display System](#video-display-system)
11. [Pixel Accelerator (PIXAC)](#pixel-accelerator-pixac)
12. [Coprocessor Interface](#coprocessor-interface)
13. [Interrupt System](#interrupt-system)
14. [Register Map](#register-map)
15. [Timing Specifications](#timing-specifications)
16. [Design Considerations](#design-considerations)
17. [Applications](#applications)

---

## Overview

The **SCC66470** is a highly integrated CMOS **Video and System Controller (VSC)** designed by Philips Semiconductors for the CD-i (Compact Disc Interactive) system and advanced multimedia applications. It combines a high-resolution bit-mapped color display controller with a sophisticated 680XX-compatible system controller, drastically reducing system costs by eliminating multiple discrete components.

### Document Information
- **Product Code:** SCC66470/03
- **Specification Date:** October 29, 1991
- **Package:** 120-pin QFP (SOT220B)
- **Technology:** CMOS

---

## Key Features

### Video Display
- **High resolution:** Up to **768 × 560 pixels**
- **Color depth:** 4 or 8 bits per pixel (8 or 256 colors)
- **Full bit-map organization**
- **Pixel clock:** Up to 15 MHz
- **Scan rates:** 50 Hz and 60 Hz (European, Japanese, USA TV standards)
- **Double frequency scan** support
- **External video synchronization** capability
- **Run-length code file display** capability
- **Mosaic effect** support

### Memory Management
- **1.5 MB DRAM direct drive** capability
- **Integrated DRAM controller** for system/video shared memory
- **1 Mbit DRAM device support**
- **Multiple DRAM types:** Normal, nibble mode, page mode, dual-port video DRAM
- **CPU access during active display** - no wait states during video refresh

### System Controller
- **Direct interface for 680XX bus compatible devices**
- **0.5 MB ROM control** with chip select
- **1 KB I/O control** with chip select
- **Reset sequencer** including ROM shadowing
- **Watch-dog timer**
- **Bus error generation**

### Advanced Graphics Features
- **Fast 16-bit PIXEL test-and-modify logic (PIXBLT)**
- **Hardware pixel accelerator (PIXAC)** for image manipulation
- **Full pixel blitter** implementation
- **Coprocessor interface** for high-speed memory access
- **Implicit pixel accelerator addressing** for faster CPU access

### Package and Technology
- **CMOS technology** for low power consumption
- **120-pin quad flat-pack (QFP)** plastic package (SOT220B)
- **On-chip oscillator circuitry** (30.3 MHz crystal)
- **Clock outputs:** XTAL/2 and XTAL/4 for system use

---

## General Description

The SCC66470 integrates a high-resolution bit-mapped color display controller and a 680XX family system controller into a single chip. This high level of integration dramatically reduces system complexity and cost.

### Primary Functions

1. **Video Controller**
   - Generates display timing compatible with European, Japanese, and USA TV/VIDEOTEX standards
   - Resolution programmable up to 768 × 560 pixels
   - 4 or 8 bits per pixel (8 or 256 color display)
   - Multiple SCC66470s can be cascaded for studio-quality pictures

2. **System Controller**
   - Provides chip-select signals for system ROM and peripherals
   - Integrated DRAM controller for up to 1.5 MB
   - Controls access to combined system/video DRAM
   - CPU can access any memory location even during active video display

3. **Graphics Accelerator**
   - Real-time file decoder for run-length and mosaic compressed files
   - High-speed pixel manipulation logic (PIXAC)
   - Memory organization optimized for full pixel blitter operation

4. **Coprocessor Interface**
   - Allows very high-speed memory access and manipulation
   - Provides mailbox for host computer
   - Supports specialized graphics processors
   - PIXAC accessible from coprocessor interface

### Key Advantages

- **Reduced Component Count:** Eliminates need for separate video controller, memory controller, and system logic
- **Improved Performance:** CPU can access memory during active video display
- **Flexible Display:** Supports multiple video standards and resolutions
- **Hardware Acceleration:** Built-in pixel accelerator for fast graphics operations
- **Scalability:** Multiple devices can work together for enhanced capabilities

---

## Package Information

### QFP-120 Package

- **Package Type:** 120-pin Quad Flat Pack (QFP)
- **Package Code:** SOT220B
- **Material:** Plastic
- **Pin Pitch:** Standard QFP spacing
- **Dimensions:** Standard 120-pin QFP footprint

### Ordering Information

| Part Number | Temperature Range | Clock Frequency | Package Code |
|-------------|-------------------|-----------------|--------------|
| SCC66470 CAB/03 | 0°C to 70°C | 30.3 MHz | SOT220B |
| SCC66470 AAB/03 | -40°C to +85°C | 30.3 MHz | SOT220B |

### Pin Count Summary

- **Total Pins:** 120
- **Signal Pins:** 105
- **Power Pins (VDD):** 8 pins (15, 47, 76, 90, 95, 104, 120)
- **Ground Pins (VSS):** 7 pins (1, 17, 31, 45, 74, 96, 106)

---

## Pin Descriptions

### Complete QFP-120 Pinout Table

| Pin | Signal | Type | Polarity | Drive | Group | Function |
|-----|--------|------|----------|-------|-------|----------|
| 1 | VSS | PWR | - | - | GROUND | Ground |
| 2 | XTAL2 | O | H | PP | CLOCK | Crystal Oscillator Output |
| 3 | MA7 | I/O | H | 3S | MEM_ADDR | Memory Address line 7 |
| 4 | MA6 | I/O | H | 3S | MEM_ADDR | Memory Address line 6 |
| 5 | MA5 | I/O | H | 3S | MEM_ADDR | Memory Address line 5 |
| 6 | MA4 | I/O | H | 3S | MEM_ADDR | Memory Address line 4 |
| 7 | MA3 | I/O | H | 3S | MEM_ADDR | Memory Address line 3 |
| 8 | MA2 | I/O | H | 3S | MEM_ADDR | Memory Address line 2 |
| 9 | MA1 | I/O | H | 3S | MEM_ADDR | Memory Address line 1 |
| 10 | MA0 | I/O | H | 3S | MEM_ADDR | Memory Address line 0 (LSB) |
| 11 | A20 | I | H | - | ADDRESS | System address bus bit 20 |
| 12 | A19 | I | H | - | ADDRESS | System address bus bit 19 |
| 13 | A18 | I | H | - | ADDRESS | System address bus bit 18 |
| 14 | A17 | I | H | - | ADDRESS | System address bus bit 17 |
| 15 | VDD | PWR | - | - | POWER | Power supply (+5V) |
| 16 | A16 | I | H | - | ADDRESS | System address bus bit 16 |
| 17 | VSS | PWR | - | - | GROUND | Ground |
| 18 | A15 | I | H | - | ADDRESS | System address bus bit 15 |
| 19 | A14 | I | H | - | ADDRESS | System address bus bit 14 |
| 20 | A13 | I | H | - | ADDRESS | System address bus bit 13 |
| 21 | A12 | I | H | - | ADDRESS | System address bus bit 12 |
| 22 | A11 | I | H | - | ADDRESS | System address bus bit 11 |
| 23 | A10 | I | H | - | ADDRESS | System address bus bit 10 |
| 24 | A9 | I | H | - | ADDRESS | System address bus bit 9 |
| 25 | A8 | I | H | - | ADDRESS | System address bus bit 8 |
| 26 | A7 | I | H | - | ADDRESS | System address bus bit 7 |
| 27 | A6 | I | H | - | ADDRESS | System address bus bit 6 |
| 28 | A5 | I | H | - | ADDRESS | System address bus bit 5 |
| 29 | A4 | I | H | - | ADDRESS | System address bus bit 4 |
| 30 | A3 | I | H | - | ADDRESS | System address bus bit 3 |
| 31 | VSS | PWR | - | - | GROUND | Ground |
| 32 | A2 | I | H | - | ADDRESS | System address bus bit 2 |
| 33 | A1 | I | H | - | ADDRESS | System address bus bit 1 (LSB) |
| 34 | RSTOUT | O | L | 3S | SYSTEM | Reset Output (active LOW) |
| 35 | HALT | O | L | 3S | SYSTEM | Halt (active LOW) |
| 36 | BERR | O | L | 3S | SYSTEM | Bus Error (active LOW) |
| 37 | DTACK | O | L | OD | BUS_CTRL | Data Transfer Acknowledge (open drain) |
| 38 | R/W | I | L | - | BUS_CTRL | Read/Write (LOW=Write) |
| 39 | LDS | I | L | - | BUS_CTRL | Lower Data Strobe (active LOW) |
| 40 | UDS | I | L | - | BUS_CTRL | Upper Data Strobe (active LOW) |
| 41 | D0 | I/O | H | 3S | DATA | System data bus bit 0 (LSB) |
| 42 | D1 | I/O | H | 3S | DATA | System data bus bit 1 |
| 43 | D2 | I/O | H | 3S | DATA | System data bus bit 2 |
| 44 | D3 | I/O | H | 3S | DATA | System data bus bit 3 |
| 45 | VSS | PWR | - | - | GROUND | Ground |
| 46 | D4 | I/O | H | 3S | DATA | System data bus bit 4 |
| 47 | VDD | PWR | - | - | POWER | Power supply (+5V) |
| 48 | D5 | I/O | H | 3S | DATA | System data bus bit 5 |
| 49 | D6 | I/O | H | 3S | DATA | System data bus bit 6 |
| 50 | D7 | I/O | H | 3S | DATA | System data bus bit 7 |
| 51 | CS | I | L | - | CHIP_SEL | Chip Select (active LOW) |
| 52 | CSIO | O | L | PP | CHIP_SEL | Chip Select I/O (active LOW) |
| 53 | CSROM | O | L | PP | CHIP_SEL | Chip Select ROM (active LOW) |
| 54 | INT | O | L | OD | INTERRUPT | Interrupt request (open drain) |
| 55 | IPA | I | H | - | VIDEO | Implicit Pixel Accelerator addressing |
| 56 | CSYNC | O | L | 3S | VIDEO_SYNC | Composite Sync (active LOW) |
| 57 | DA | O | H | 3S | VIDEO_SYNC | Display Active (active HIGH) |
| 58 | RSTIN | I | L | - | CONTROL | Reset Input (active LOW, Schmitt) |
| 59 | M/S | I | L | - | SYSTEM | Master/Slave (LOW=Slave) |
| 60 | TST | I | H | - | SYSTEM | Test (tie to VSS for normal use) |
| 61 | D8 | I/O | H | 3S | DATA | System data bus bit 8 |
| 62 | D9 | I/O | H | 3S | DATA | System data bus bit 9 |
| 63 | D10 | I/O | H | 3S | DATA | System data bus bit 10 |
| 64 | D11 | I/O | H | 3S | DATA | System data bus bit 11 |
| 65 | D12 | I/O | H | 3S | DATA | System data bus bit 12 |
| 66 | D13 | I/O | H | 3S | DATA | System data bus bit 13 |
| 67 | D14 | I/O | H | 3S | DATA | System data bus bit 14 |
| 68 | D15 | I/O | H | 3S | DATA | System data bus bit 15 (MSB) |
| 69 | WRP | O | L | 3S | CHIP_SEL | Write Palette (active LOW) |
| 70 | V7 | O | H | 3S | VIDEO | Video output bit 7 (MSB) |
| 71 | V6 | O | H | 3S | VIDEO | Video output bit 6 |
| 72 | V5 | O | H | 3S | VIDEO | Video output bit 5 |
| 73 | V4 | O | H | 3S | VIDEO | Video output bit 4 |
| 74 | VSS | PWR | - | - | GROUND | Ground |
| 75 | PCLK | O | H | 3S | CLOCK | Pixel Clock output |
| 76 | VDD | PWR | - | - | POWER | Power supply (+5V) |
| 77 | V3 | O | H | 3S | VIDEO | Video output bit 3 |
| 78 | V2 | O | H | 3S | VIDEO | Video output bit 2 |
| 79 | V1 | O | H | 3S | VIDEO | Video output bit 1 |
| 80 | V0 | O | H | 3S | VIDEO | Video output bit 0 (LSB) |
| 81 | BLANK | O | L | 3S | VIDEO_SYNC | Blanking output (active LOW) |
| 82 | VSYNC | I/O | L | 3S | VIDEO_SYNC | Vertical Sync (active LOW) |
| 83 | HSYNC | I/O | L | 3S | VIDEO_SYNC | Horizontal Sync (active LOW) |
| 84 | MD0 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 0 (LSB) |
| 85 | MD1 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 1 |
| 86 | MD2 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 2 |
| 87 | MD3 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 3 |
| 88 | MD4 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 4 |
| 89 | MD5 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 5 |
| 90 | VDD | PWR | - | - | POWER | Power supply (+5V) |
| 91 | MD6 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 6 |
| 92 | MD7 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 7 |
| 93 | MD8 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 8 |
| 94 | MD9 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 9 |
| 95 | VDD | PWR | - | - | POWER | Power supply (+5V) |
| 96 | VSS | PWR | - | - | GROUND | Ground |
| 97 | MD10 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 10 |
| 98 | MD11 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 11 |
| 99 | MD12 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 12 |
| 100 | MD13 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 13 |
| 101 | MD14 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 14 |
| 102 | MD15 | I/O | H | 3S | MEM_DATA | Memory Data bus bit 15 (MSB) |
| 103 | CYREQ | I | L | - | DMA | Cycle Request (active LOW) |
| 104 | VDD | PWR | - | - | POWER | Power supply (+5V) |
| 105 | CSCG | O | L | PP | CHIP_SEL | Chip Select Character ROM |
| 106 | VSS | PWR | - | - | GROUND | Ground |
| 107 | CYACK | O | L | PP | CONTROL | Cycle Acknowledge (active LOW) |
| 108 | DT | O | L | PP | CONTROL | Data Transfer (active LOW) |
| 109 | CAS4 | I/O | L | 3S | MEM_CTRL | Column Address Strobe 4 |
| 110 | CAS3 | I/O | L | 3S | MEM_CTRL | Column Address Strobe 3 |
| 111 | CAS2 | I/O | L | 3S | MEM_CTRL | Column Address Strobe 2 |
| 112 | CAS1 | I/O | L | 3S | MEM_CTRL | Column Address Strobe 1 |
| 113 | RAS | I/O | L | 3S | MEM_CTRL | Row Address Strobe |
| 114 | LWR | O | L | PP | CONTROL | Lower Write (active LOW) |
| 115 | UWR | O | L | PP | CONTROL | Upper Write (active LOW) |
| 116 | MA8 | I/O | H | 3S | MEM_ADDR | Memory Address line 8 (MSB) |
| 117 | XT/4 | O | H | PP | CLOCK | Crystal/4 clock output |
| 118 | XT/2 | O | H | PP | CLOCK | Crystal/2 clock output |
| 119 | XTAL1 | I | H | - | CLOCK | Crystal Oscillator Input |
| 120 | VDD | PWR | - | - | POWER | Power supply (+5V) |

---

## Functional Block Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                          SCC66470                                 │
│                  Video and System Controller                      │
│                                                                    │
│  ┌──────────┐        ┌────────────────┐      ┌──────────────┐   │
│  │ Crystal  │        │                │      │              │   │
│  │  Osc.    ├───────►│  Clock Divider │─────►│  Timing      │   │
│  │ 30.3 MHz │        │   XT/2, XT/4   │      │  Generator   │   │
│  └──────────┘        └────────────────┘      └──────────────┘   │
│   XTAL1/2                                            │            │
│                                                      │            │
│  ┌───────────────────┐         ┌───────────────────▼────────┐   │
│  │                   │         │                             │   │
│  │  System Bus       │◄───────►│    DRAM Controller          │   │
│  │  Interface        │         │   (Up to 1.5 MB)            │   │
│  │  (680XX)          │         │   - RAS/CAS Generator       │   │
│  │                   │         │   - Refresh Logic           │   │
│  └─────────┬─────────┘         │   - Arbitration             │   │
│            │                   └────────────┬────────────────┘   │
│    A1-A20  │  D0-D15                       │                    │
│    CS, UDS, LDS                            │ MA0-MA8            │
│    R/W, DTACK                              │ MD0-MD15           │
│            │                               │ RAS, CAS1-4        │
│            │                               │                    │
│  ┌─────────▼───────────────────────────────▼────────────────┐   │
│  │                                                           │   │
│  │           Internal Data/Address Bus                      │   │
│  │                                                           │   │
│  └─────┬──────────┬──────────┬──────────┬──────────────────┘   │
│        │          │          │          │                       │
│  ┌─────▼─────┐ ┌──▼──────┐ ┌▼─────────┐ ┌▼──────────────┐     │
│  │ Display   │ │ Pixel   │ │ Video    │ │  Coprocessor  │     │
│  │ Timing &  │ │ Accel.  │ │ Shift    │ │  Interface    │     │
│  │ Address   │ │(PIXAC)  │ │ Register │ │  (CYREQ/ACK)  │     │
│  │ Generator │ │         │ │          │ │               │     │
│  └─────┬─────┘ └──┬──────┘ └┬─────────┘ └───────────────┘     │
│        │          │         │                                   │
│        │  ┌───────▼─────────▼────────┐                         │
│        │  │                           │                         │
│        └─►│  Video Output Controller  │                         │
│           │  - 8-bit DAC Interface    │                         │
│           │  - Palette Control        │                         │
│           │  - Sync Generation        │                         │
│           └───────────┬───────────────┘                         │
│                       │                                          │
│            V0-V7, PCLK, WRP                                     │
│            HSYNC, VSYNC, BLANK, CSYNC, DA                       │
│                                                                  │
│  Chip Selects: CSROM, CSIO, CSCG                               │
│  System Ctrl:  HALT, BERR, RSTOUT, INT, RSTIN                 │
└──────────────────────────────────────────────────────────────────┘
```

### Major Functional Blocks

1. **Clock Generator** - On-chip oscillator with XT/2 and XT/4 outputs
2. **System Bus Interface** - 680XX-compatible CPU interface
3. **DRAM Controller** - Manages up to 1.5 MB DRAM with refresh
4. **Display Timing Generator** - Generates video timing signals
5. **Pixel Accelerator (PIXAC)** - Hardware graphics acceleration
6. **Video Shift Register** - Converts memory data to pixel stream
7. **Coprocessor Interface** - High-speed external processor access
8. **Chip Select Logic** - ROM, I/O, and Character Generator selects

---

## Architecture

### Memory Address Space

The SCC66470 provides access to 2 MB of address space via 21 address lines (A1-A20, plus internal addressing). The memory mapping depends on:

- **DRAM type** (64K or 256K devices)
- **Synchronization mode** (Master/Slave)
- **Operating mode configuration**

#### Table 1: SCC66470 Address Map

The following table shows the complete address map as defined in the SCC66470 datasheet. Memory mapping depends on DRAM type (256K or 64K devices) and synchronization mode (Master/Slave TV or Slave Dual).

| Address Range     | 256K DRAM<br/>Master or Slave TV | 256K DRAM<br/>Slave Dual | 64K DRAM<br/>Master or Slave TV | 64K DRAM<br/>Slave Dual |
|-------------------|----------------------------------|--------------------------|---------------------------------|-------------------------|
| 0x000000-0x01FFFF | BANK 1                           | BANK 1                   | BANK 1                          | unaccessible            |
| 0x020000-0x03FFFF | BANK 1                           | BANK 1                   | BANK 2                          | unaccessible            |
| 0x040000-0x05FFFF | BANK 1                           | BANK 1                   | BANK 3                          | unaccessible            |
| 0x060000-0x07FFFF | BANK 1                           | BANK 1                   | BANK 4                          | unaccessible            |
| 0x080000-0x09FFFF | BANK 2                           | BANK 2                   | unaccessible                    | BANK 1                  |
| 0x0A0000-0x0BFFFF | BANK 2                           | BANK 2                   | unaccessible                    | BANK 2                  |
| 0x0C0000-0x0DFFFF | BANK 2                           | BANK 2                   | unaccessible                    | BANK 3                  |
| 0x0E0000-0x0FFFFF | BANK 2                           | BANK 2                   | unaccessible                    | BANK 4                  |
| 0x100000-0x17FFFF | BANK 3                           | BANK 3                   | unaccessible                    | unaccessible            |
| 0x180000-0x1FFBFF | **SYSTEM ROM**                   | **SYSTEM ROM**           | **SYSTEM ROM**                  | **SYSTEM ROM**          |
| 0x1FFC00-0x1FFF7F | **SYSTEM I/O**                   | **SYSTEM I/O**           | **SYSTEM I/O**                  | **SYSTEM I/O**          |
| 0x1FFF80-0x1FFFBF | DRAM I/O                         | DRAM I/O                 | DRAM I/O                        | DRAM I/O                |
| 0x1FFFC0-0x1FFFDF | unaccessible                     | **INT REGISTERS**        | unaccessible                    | **INT REGISTERS**       |
| 0x1FFFE0-0x1FFFFF | **INT REGISTERS**                | unaccessible             | **INT REGISTERS**               | unaccessible            |

**Address Space Summary:**
- **Total addressable space**: 2 MB (21 address lines: A1-A20 plus internal)
- **System ROM space**: 0x180000-0x1FFBFF = 523,264 bytes (≈511 KB)
- **System I/O space**: 0x1FFC00-0x1FFF7F = 896 bytes
- **Internal Registers**: 0x1FFF80-0x1FFFDF (location varies by Master/Slave mode)

**Notes:**
1. Each bank corresponds to a DRAM area and is associated with a CAS pin (CAS1N to CAS4N)
2. The System ROM decoding asserts the **CSROMN** pin (not sensitive to R/W signal)
3. The System I/O or DRAM I/O decoding asserts the **CSION** pin
4. Internal registers have different mapping in SLAVE and MASTER modes, allowing independent access when SLAVE and MASTER SCC66470 chips share the same chip select
5. In 256K DRAM configurations, total DRAM capacity is 1.5 MB ( banks × 256KB)
6. In 64K DRAM configurations, total DRAM capacity is 256 KB (4 banks × 64KB)

### System Bus Interface

The SCC66470 provides a **680XX-compatible system bus interface**:

- **16-bit data bus** (D0-D15)
- **21-bit address bus** (A1-A20)
- **Standard 680XX control signals** (CS, UDS, LDS, R/W, DTACK)
- **Bus error support** (BERR, HALT)
- **Interrupt generation** (INT output)

### Bus Arbitration

The device supports **three types of memory access**:

1. **CPU Access** - Normal system processor access
2. **Display Access** - Video controller fetching display data
3. **Coprocessor Access** - External processor via CYREQ/CYACK
4. **Refresh Cycles** - Automatic DRAM refresh

Access arbitration ensures:
- CPU can access memory during active display (no wait states)
- Coprocessor gets high-priority access when requested
- DRAM refresh occurs transparently

---

## System Interface

### 680XX Bus Compatibility

The SCC66470 directly interfaces with 680XX family processors including:
- Motorola 68000, 68008, 68010
- Philips SCC68070 (CD-i processor)
- Other 680XX-compatible CPUs

### Address Decoding

The SCC66470 responds to:
- **CS input** (pin 51) - Chip select from external decode logic
- Generates **CSROM** (pin 53) - ROM chip select (0.5 MB)
- Generates **CSIO** (pin 52) - I/O chip select (1 KB)
- Generates **CSCG** (pin 105) - Character Generator ROM select

### Data Transfer Acknowledge

**DTACK (pin 37)** is an **open-drain output** that signals data transfer completion:
- Asserted when data is ready for CPU
- Can be advanced by 2-4 clock periods using control registers
- Timing optimized for different memory types (DRAM, ROM)
- **Requires external pull-up resistor** (4.7kΩ typical)

### Bus Error and Halt

- **BERR (pin 36)** - Generated when watch-dog timer expires
- **HALT (pin 35)** - Can halt CPU operation
- **RSTOUT (pin 34)** - Reset output to system

---

## Memory Controller

## DRAM Controller

### Overview

The SCC66470 features an integrated Dynamic RAM controller capable of managing up to **1.5 MB** of DRAM while simultaneously serving as both system memory and video memory. The controller implements sophisticated arbitration logic to provide guaranteed access time windows for multiple bus masters.

### DRAM Driving Modes

The SCC66470 can directly drive up to **16 memory devices** in various configurations:

- **16 devices in 1 bank**: Using 64K×1 or 256K×1 devices
- **4 devices per bank (4 banks)**: Using 64K×4 or 256K×4 devices

**TD bit in CSR** selects device capacity:
- TD = 0: 64K DRAM devices
- TD = 1: 256K DRAM devices

### DRAM Technology Support

The controller supports multiple DRAM technologies selected via **DM1, DM2 bits in CSR register**:

| DM1 | DM2 | Mode | Description |
|-----|-----|------|-------------|
| 0 | 0 | **Normal Mode** | Standard RAS/CAS DRAM timing |
| 0 | 1 | **Nibble Mode** | Fast sequential access to 4-bit nibbles |
| 1 | 0 | **Page Mode** | Fast column access with RAS held LOW |
| 1 | 1 | **Dual-Port Video DRAM** | Separate serial port for video output |

#### Normal Mode
- Standard DRAM access with full RAS/CAS cycle
- Compatible with all common DRAM devices
- Row address latched on RAS falling edge
- Column address latched on CAS falling edge

#### Nibble Mode
- Faster access to sequential 4-bit locations within same row
- First access uses full RAS/CAS timing
- Subsequent 3 accesses only toggle CAS for faster throughput
- Ideal for sequential pixel data reading

#### Page Mode
- RAS remains LOW while multiple column addresses accessed
- Significantly faster for random access within same row
- Commonly used for video frame buffers
- Reduces access time by eliminating RAS precharge on each cycle

#### Dual-Port Video DRAM
- Separate serial port for video display data
- CPU can access random port while display uses serial port
- Display windows available to system bus (except first display cycle of each line)
- Eliminates most CPU/video contention

### DRAM Interface Signals

| Signal | Pins | Direction | Function |
|--------|------|-----------|----------|
| MA0-MA8 | 10, 9-3, 116 | Output | Multiplexed Row/Column Address (9 bits) |
| MD0-MD15 | 84-102 | Bidir | Memory Data Bus (16 bits) |
| RASN | 113 | Output | Row Address Strobe (active LOW) |
| CAS1N-CAS4N | 112-109 | Output | Column Address Strobe per bank (active LOW) |
| UWRN | 115 | Output | Upper Byte Write Enable (active LOW) |
| LWRN | 114 | Output | Lower Byte Write Enable (active LOW) |

**Address Multiplexing:**
- MA0-MA7: Used for 64K devices (8-bit addressing)
- MA0-MA8: Used for 256K devices (9-bit addressing)
- Row address presented first on MA lines with RASN falling edge
- Column address presented next on MA lines with CASN falling edge

### Memory Bank Organization

The DRAM is organized in up to **4 banks**, each with independent CAS control:

| Bank | CAS Signal | Address Range (256K mode) | Address Range (64K mode) |
|------|------------|---------------------------|--------------------------|
| Bank 1 | CAS1N | 0x000000-0x01FFFF | 0x000000-0x07FFFF |
| Bank 2 | CAS2N | 0x020000-0x03FFFF | 0x080000-0x0BFFFF |
| Bank 3 | CAS3N | 0x040000-0x05FFFF | 0x0C0000-0x0DFFFF |
| Bank 4 | CAS4N | 0x060000-0x07FFFF | 0x0E0000-0x0FFFFF |

**Special 256K Mode Behavior:**
- **CAS4N HIGH**: Indicates display, ICA/DCA, or refresh window
- **CAS4N Tri-state**: Indicates CPU or coprocessor access window
- During reset, CAS1N-CAS4N are **inputs** for configuration detection

### DRAM Access Arbitration

The controller provides time-multiplexed access for multiple masters with guaranteed timing windows:

**Bus Masters:**
1. **System Bus** - CPU or DMA cycles
2. **Display Controller** - Video data fetching
3. **ICA/DCA Controller** - Image/Display Contributor Architecture
4. **DRAM Refresh Controller** - Automatic refresh cycles
5. **Coprocessor Bus** - External processor access via CYREQ/CYACK

**Timing Window Structure:**

Each DRAM access window consists of **16 XTAL periods** divided into 2 sub-windows:

- **1st sub-window**: Video-related function (Display/ICA/DCA) or DRAM refresh
- **2nd sub-window**: System bus access (CPU/DMA) or coprocessor bus

**Access Priorities:**
1. Refresh (highest - mandatory for DRAM integrity)
2. Display (guaranteed bandwidth for stable video)
3. ICA/DCA (display enhancement operations)
4. CPU/Coprocessor (remaining available windows)

**Free-Running Mode:**
- When display and refresh are disabled, entire DRAM bandwidth available to CPU
- No timing windows - immediate access
- Maximum system memory performance

### Refresh Mechanism

**Automatic Refresh Controller:**
- Transparent refresh during video blanking periods when possible
- Guaranteed refresh regardless of CPU activity
- Prevents DRAM data loss

**Refresh Types:**
- **CAS-before-RAS refresh**: CAS asserted before RAS for internal address counter
- **RAS-only refresh**: External row address provided

**Refresh Timing:**
- Refresh cycles occur during horizontal and vertical blanking
- Each bank refreshed independently
- Typical refresh requirement: All rows every 64 µs (for standard DRAM)

**Refresh Areas in Video Frame:**
- Dedicated refresh windows in inactive display periods
- Indicated by CAS4N HIGH in 256K mode
- No CPU access during refresh window

### CPU Access During Display

The SCC66470 allows CPU access to any portion of DRAM **during active video display**:

- CPU can access system/video memory without blanking display
- Arbitration guarantees both display and CPU get required bandwidth
- Access occurs during 2nd sub-window of 16-clock timing period
- No wait states in free areas outside display active time

**Access Scenarios:**
- **Display enabled**: CPU uses 2nd sub-window slots
- **Display disabled**: Full bandwidth free-running access
- **Dual-port VRAM**: Nearly zero contention (except first cycle of line)

### DTACK Timing Configuration

Access timing can be customized via CSR register bits:

| CSR Bit | Function | Effect |
|---------|----------|--------|
| ED | Early DTACK (read) | Advances DTACK by 2 clock periods |
| EW | Early DTACK (write) | Advances DTACK on writes by 2-4 clocks |
| DD | DTACK Delay | Additional delay for ROM timing |
| DD1, DD2 | DTACK Delay ROM | ROM access DTACK timing (0-3 delays) |

- **System I/O**: Acknowledged after approximately 2 clock periods (4 if EW set)
- **System ROM**: Acknowledged after approximately 16 clock periods
- **Internal Registers**: Acknowledged immediately after arbitration
- **DRAM access**: Variable depending on current timing window availability

---

## Video Display System

### Display Specifications

| Parameter | Value |
|-----------|-------|
| **Maximum Resolution** | 768 × 560 pixels |
| **Color Depth** | 4 or 8 bits per pixel |
| **Colors** | 8 (4-bit) or 256 (8-bit) |
| **Pixel Clock** | Up to 15 MHz |
| **Refresh Rates** | 50 Hz, 60 Hz |
| **Scan Modes** | Normal, Double frequency |
| **Standards** | European (PAL), USA/Japan (NTSC) |

### Video Output Interface

#### Video Data Outputs (V0-V7)
- **8-bit digital video output** (pins 80, 79, 78, 77, 73, 72, 71, 70)
- 3-state outputs for display disable
- Can output pixels or control information
- Drives external DAC or palette for analog video

#### Synchronization Signals

| Signal | Pin | Function |
|--------|-----|----------|
| **PCLK** | 75 | Pixel Clock - data valid on rising edge |
| **HSYNC** | 83 | Horizontal Sync (active LOW, bidirectional) |
| **VSYNC** | 82 | Vertical Sync (active LOW, bidirectional) |
| **CSYNC** | 56 | Composite Sync (active LOW) |
| **BLANK** | 81 | Blanking signal (active LOW) |
| **DA** | 57 | Display Active (active HIGH) |

#### Palette Control
- **WRP (pin 69)** - Write Palette strobe
- Indicates when V0-V7 contains control data for external palette
- Used with external palette RAM or back-end video processors

### Display Modes

#### Resolution Programming
Programmable parameters include:
- **Horizontal total** - Total pixels per line
- **Horizontal display** - Active pixels per line
- **Horizontal sync position** and width
- **Vertical total** - Total lines per frame
- **Vertical display** - Active lines per frame
- **Vertical sync position** and width

#### Bits Per Pixel
- **4-bit mode** - 8 colors, higher resolution or less memory
- **8-bit mode** - 256 colors, full color depth

#### Display Memory Organization
- **Full bit-map** - Linear frame buffer
- **Bit-plane organization** - Separate planes for each bit
- **Programmable base address** - Display can start anywhere in DRAM

### Special Display Features

#### Run-Length Decoding
- **Hardware decoder** for compressed image files
- Real-time decompression during display
- Reduces memory requirements for static images

#### Mosaic Effect
- **Pixel replication** for low-resolution images
- Each pixel can be displayed as 2×2, 4×4, etc.
- Smooth scaling without CPU intervention

#### Multiple Display Planes
- **Foreground and background** support
- **Cursor/sprite overlays**
- Hardware composition

### Synchronization Modes

#### Master Mode
- SCC66470 generates all timing signals
- HSYNC and VSYNC are outputs
- Internal sync generator controls all timing

#### Slave Mode
- Synchronizes to external video source
- HSYNC and VSYNC are inputs
- Locks display to external timing

#### Dual Mode
- Two SCC66470s synchronized together
- Master generates timing, slave follows
- Used for increased color depth (4+4 = 8 bits, 256 colors from dual 16-color palettes)

---

## Display Control Architecture (DCA/ICA)

### Overview

The SCC66470 features a sophisticated display control mechanism consisting of:

- **DCA (Display Control Array)**: Dynamic per-line display control
- **ICA (Image Contributor Array)**: Overlay and multi-plane composition

These subsystems enable advanced visual effects without CPU intervention, including scrolling, split screens, multiple planes, and hardware overlays.

### Display Control Array (DCA)

The DCA is a **programmable instruction list** stored in memory that controls display parameters on a per-line basis. The DCA pointer (DCP register) specifies the memory location of the instruction list.

**DCA Capabilities:**
- Change display base address per line (smooth horizontal scrolling)
- Modify line width/stride (perspective effects)
- Switch between display files (split screen)  
- Control ICA enable per line
- Generate interrupts at specific screen positions

**DCA Memory Allocation:**

| Mode | DCA Size | Description |
|------|----------|-------------|
| Normal | 64 bytes | Full DCA mode with complete control |
| Reduced | 16 bytes | Limited DCA for simple effects |
| Disabled | 0 bytes | Static display, no DCA processing |

**DCA Fetch Timing:**
- DCA instructions fetched during horizontal blanking
- Number of possible fetches depends on:
  - Horizontal resolution
  - Double frequency mode (SS bit)
  - Character/Figure mode (CF1, CF2 bits)
  - Interlace/Double scan mode (IC, DC bits)

**Table: DCA Possible Fetches**

| IC | DC | Double Freq | SS | CF1 | CF2 | DCA Bytes |
|----|----|----|-----|-----|-----|-----------|
| X  | X  | X   | 0   | X   | X   | 16 (Reduced) |
| X  | X  | X   | 1   | X   | 0   | 16 |
| 0  | X  | yes | 1   | 0   | 1   | 64 |
| 0  | X  | no  | 1   | 0   | 1   | 32 |
| 0  | X  | no  | 1   | 1   | 1   | 32 |
| 0  | X  | no  | 1   | 1   | 1   | 64 |

*Note: In SLOW mode, the number of fetches is halved, and DCA allocated memory size is also halved in physical screen mode. An automatic STOP instruction is performed at the end of the available area.*

### ICA/DCA Instruction Set

ICA/DCA instructions are **Long Word Aligned** (32-bit) and **Long Word Wide** (4 bytes each).

**Instruction Format:**

```
Bit 31-28: Instruction opcode
Bit 27-0:  Instruction parameters (address, data, control)
```

**Basic DCA Instructions:**

| Opcode | Mnemonic | Description |
|--------|----------|-------------|
| 0000 | **STOP** | Stop the control sequence; instruction fetches are stopped |
| 0001 | **NOP** | No operation; continue to next instruction |
| 0010 | **SET_BASE** | Set display base address for current line |
| 0011 | **SET_STRIDE** | Set line width/stride for current line |
| 0100 | **SET_ICA** | Enable/configure ICA for overlays |
| 0101 | **INTERRUPT** | Generate interrupt at specific line |
| 0110 | **LOOP** | Repeat sequence for multiple lines |
| 0111 | **BRANCH** | Jump to another DCA address |

**DCA Execution Flow:**
1. DCA pointer loaded from DCP register at frame start
2. During each horizontal blanking, next instruction(s) fetched
3. Instructions execute to modify display parameters for upcoming line
4. Process continues until STOP instruction or frame end
5. DCA automatically restarts at next frame

**DCA Applications:**
- **Smooth scrolling**: Change base address per line
- **Split screen**: Switch display files at specific line
- **Parallax scrolling**: Multiple layers moving at different speeds
- **Status bars**: Fixed display area with scrolling game area
- **Raster effects**: Per-line color or mode changes

### Image Contributor Array (ICA)

The ICA provides **hardware overlay** and **multi-plane** composition:

**ICA Features:**
- Overlay sprites/cursors without CPU intervention
- Transparency keying (color key masking)
- Multiple layers with priority control
- Position control per line via DCA

**ICA Control:**
- Enabled via DCR register (IC bit)
- Position and parameters controlled by DCA instructions
- Can be enabled/disabled per line for selective overlays

**ICA/DCA Interaction:**
The DCA can dynamically control ICA parameters:
- Enable/disable ICA per scanline
- Change ICA source address
- Modify ICA position
- Control transparency and priority

**Timing:**
- ICA instructions processed during horizontal blanking
- DCA and ICA share timing window slots
- Both operate without CPU intervention once configured

**Performance:**
- IT1 interrupt flag set when DCA completes an interrupt instruction
- CPU can monitor DCA progress via status register
- Allows synchronization of software effects with hardware timing

### Display File Types

The SCC66470 supports multiple display file formats selected by **FT1, FT2 bits in DCR2 register**:

| FT1 | FT2 | Display File Type | Description |
|-----|-----|-------------------|-------------|
| 0 | 0 | **Type A** | Standard linear bitmap |
| 0 | 1 | **Type B** | Planar bitmap (bit planes) |
| 1 | 0 | **Type C** | Run-length encoded bitmap |
| 1 | 1 | **Type D** | Character/tile mode |

**Type A - Linear Bitmap:**
- Contiguous pixel data
- Each pixel value stored sequentially
- Simple addressing: Address = Base + (Y × Stride) + X

**Type B - Planar:**
- Each bit plane stored separately
- Plane 0: All bit 0s of pixels
- Plane 1: All bit 1s of pixels
- Allows independent plane manipulation

**Type C - Run-Length Encoded:**
- Compressed format for static images
- Hardware decoder decompresses in real-time
- Format: [count][pixel_value] pairs
- Reduces memory usage significantly

**Type D - Character/Tile Mode:**
- Character generator ROM support (CG bit in CSR)
- Tile-based display (like text mode)
- Character codes in display memory
- Actual pixels fetched from character ROM (CSCG pin)

---

## Pixel Accelerator (PIXAC)

### Overview

The **Pixel Accelerator (PIXAC)** is a dedicated hardware graphics coprocessor integrated within the SCC66470 that performs high-speed pixel manipulation operations without CPU intervention. It functions as a programmable **bit-block transfer (BitBlt) engine** with advanced features for 2D graphics acceleration.

**Key Capabilities:**
- **16-bit data path** for fast pixel processing
- **Automatic addressing** with stride support
- **Transparency/color keying** in hardware
- **Logical operations** (AND, OR, XOR, NOT)
- **Zoom and shrink** operations
- **Pattern fills** and **coloring**
- **Pixel comparison** and **conditional operations**
- **Collision detection** support

### PIXAC Architecture

**Main Components:**
1. **Command Sequencer**: Interprets and executes PIXAC instructions
2. **Source Register (A)**: Source operand address/data
3. **Destination Register (B)**: Destination address/data
4. **ALU**: 16-bit arithmetic/logic unit for pixel operations
5. **Barrel Shifter**: Bit alignment and rotation (SHIFT register)
6. **Comparator**: Pixel value comparison (CMP operation)
7. **Color Selector**: Foreground/background color substitution
8. **Mask Unit**: Selective pixel masking (MASK register)
9. **Index Unit**: Bit/nibble indexing (INDEX register)

**Data Path Width**: 16 bits (processes 1-4 pixels simultaneously depending on bit depth)

### PIXAC Operation Categories

The PIXAC performs **four main types of operations**:

1. **Copy Operations** - Transfer pixel data
2. **Exchange Operations** - Swap source and destination
3. **Color Operations** - Apply foreground/background colors
4. **Compress Operations** - Bit-to-pixel expansion

### Detailed Operation Modes

#### 1. Copy Operations

**COPY**
- Source pixels copied directly to destination
- No transparency handling
- Fastest operation mode
- Use for solid block transfers

**PATCH**
- Source pixels copied to destination
- **Transparent pixels skipped** (not overwritten)
- Transparency determined by TC register comparison
- Ideal for sprites and overlays

**Usage:** Clearing patterns can be achieved by repeatedly copying a source word to create WRITE operations

#### 2. Exchange Operations

**EXCHANGE**
- Source and destination pixels **swapped**
- Bidirectional data exchange
- Useful for double-buffering tricks

**SWAP**
- Same as EXCHANGE but **transparent pixels not exchanged**
- Selective swapping based on color key
- Preserves transparent areas

#### 3. Color Operations

**COLOUR1**
- Non-transparent source pixels → Foreground color (FC register)
- Transparent source pixels → Destination unchanged
- Creates foreground-only patterns

**COLOUR2**
- Non-transparent source pixels → Foreground color (FC register)  
- Transparent source pixels → Background color (BC register)
- Full two-color pattern generation

**BCOLOUR1** (Bit-to-Color 1)
- Source contains **bit pattern** (1 bit per pixel)
- Bit = 1 → Foreground color (FC register)
- Bit = 0 → Destination unchanged
- INDEX register points to source nibble (auto-incremented)
- Expands bitmaps to colored pixels

**BCOLOUR2** (Bit-to-Color 2)
- Source contains **bit pattern**
- Bit = 1 → Foreground color (FC register)
- Bit = 0 → Background color (BC register)
- Full two-color expansion from 1-bit source

#### 4. Compress Operations

These operations expand compressed bit patterns into full pixel data, reducing memory requirements for fonts and patterns.

### PIXAC Control Register (PCR) Bits

| Bit | Name | Function |
|-----|------|----------|
| 15 | N | N-bit mode - Selects operation bit width |
| 14 | INV | Invert - Inverts operation result |
| 13 | BIT | Bit mode - Enables bit-level operations (BCOLOUR modes) |
| 12-11 | TT | Transparency Type - Transparency handling:<br/>00=No transparency, 01=Source transparent, 10=Dest transparent, 11=Both |
| 10 | NI | No Increment - Disables auto-increment addressing |
| 9 | COL | Color mode - Enables COLOUR operations |
| 8 | EXC | Exchange - Enables EXCHANGE/SWAP operations |
| 7 | CPY | Copy - Enables COPY/PATCH operations |
| 6 | CMP | Compare - Enables pixel comparison |
| 5 | RTL | Right to Left - Reverses shift direction:<br/>0=Left-to-right shift, 1=Right-to-left shift |
| 4 | SHK | Shrink - Enables pixel shrink/reduce |
| 3-0 | ZOM | Zoom factor - Pixel replication:<br/>0000=1:1, 0001=2×, 0010=3×, ... 1111=16× |

### PIXAC Registers

#### Operand Registers
- **A (0x1FFFF0)**: Source address or immediate value
- **B (0x1FFFF1)**: Destination address or immediate value

#### Control Registers
- **PCR (0x1FFFF4)**: PIXAC Control Register (operation selection)
- **MASK (0x1FFFF7)**: Pixel mask for selective operations (16-bit mask)
- **SHIFT (0x1FFFF8)**: Barrel shifter amount (0-15 bits)
- **INDEX (0x1FFFB)**: Nibble/bit index pointer (auto-increment)

#### Color Registers
- **FC (0x1FFFFC)**: Foreground Color (16-bit color value)
- **BC (0x1FFFFD)**: Background Color (16-bit color value)
- **TC (0x1FFFFE)**: Transparent Color Key (16-bit color value)

### PIXAC Operation Sequence

**Typical PIXAC Programming Flow:**

1. **Setup Source**: Write source address to Register A
2. **Setup Destination**: Write destination address to Register B
3. **Set Colors**: Load FC, BC, TC registers if needed
4. **Configure Mask/Shift**: Set MASK and SHIFT registers if needed
5. **Start Operation**: Write PCR with operation control bits
6. **Wait for Completion**: Poll CSR status register IT2 bit or wait for interrupt
7. **Check Result**: Read CSR to verify completion (IT2 flag set)

**Auto-Increment Addressing:**
- Source and destination addresses auto-increment after each pixel/word
- NI bit disables auto-increment for repeated operations
- Stride/skip not directly supported (use software loop for non-contiguous data)

### PIXAC Special Features

#### Transparency Handling

Transparency is pixel-value-based using **TC register**:
- Any pixel matching TC value is considered transparent
- Transparent pixels handled according to operation mode
- Hardware comparison at full speed (no CPU intervention)

**Transparency Modes (TT bits):**
- **00**: No transparency (all pixels processed)
- **01**: Source transparency (source pixels matching TC skipped)
- **10**: Destination transparency (dest pixels matching TC skipped)  
- **11**: Both source and dest transparency

#### Zoom/Shrink Operations

**Zoom (ZOM bits):**
- Replicates each source pixel N times
- ZOM = 0: 1:1 (no zoom)
- ZOM = 1: 2× zoom (each pixel becomes 2×2)
- ZOM = 15: 16× zoom (each pixel becomes 16×16)
- Hardware pixel replication without CPU loops

**Shrink (SHK bit):**
- Reduces image by sampling every Nth pixel
- Inverse of zoom operation
- Simple downscaling without filtering

#### Barrel Shifter (SHIFT Register)

The integrated barrel shifter enables:
- **Bit alignment**: Align source data to any bit boundary
- **Rotation**: Rotate pixel patterns
- **Scrolling**: Hardware-assisted smooth scrolling

**Shift Direction (RTL bit):**
- RTL = 0: Left-to-right shift (normal)
- RTL = 1: Right-to-left shift (inverted sequence for misaligned nibbles)

**Shift Amount**: 0-15 bits specified in SHIFT register

#### Masking (MASK Register)

- **16-bit mask** applied to operations
- Bit = 1: Process corresponding pixel
- Bit = 0: Skip corresponding pixel (leave destination unchanged)
- Enables selective pixel processing without loops

**Applications:**
- Draw with custom brush shapes
- Protect specific pixels during fills
- Create stencil effects

### PIXAC Performance

**Speed Advantages:**
- Operates **independently from CPU** (true coprocessor)
- **16-bit data path** processes multiple pixels per cycle
- **Hardware transparency** eliminates conditional branching
- **Auto-increment addressing** reduces instruction overhead
- **IT2 interrupt** signals completion for efficient multitasking

**Typical Performance:**
- Block copy: ~2-4 cycles per 16-bit word (2-4 pixels @ 8bpp)
- Transparent copy: ~3-6 cycles per word (transparency checking overhead)
- Color fill: ~2-3 cycles per word

**Compared to CPU:**
- **5-10× faster** than software bit-blt for simple copies
- **10-20× faster** for transparent/masked operations
- **20-50× faster** for zoom/color expansion operations

### PIXAC Limitations

- **No line drawing** (point-to-point) - CPU must provide endpoints
- **No polygon fill** - CPU must decompose to rectangles
- **No filtering** on shrink operations (nearest-neighbor sampling)
- **Limited stride support** - requires software loops for non-contiguous regions
- **No clipping** - CPU must clip coordinates to valid ranges

### Implicit Pixel Accelerator Addressing (IPA)

**IPA Signal (pin 55):**
- When **HIGH** during CPU access, provides accelerated access to PIXAC registers
- Reduces instruction count for graphics operations
- Improves overall throughput for PIXAC-intensive code
- System-dependent feature (requires external address decode logic)

### PIXAC Programming Example

**Transparent Sprite Copy (pseudo-code):**

```
1. Write sprite source address → Register A
2. Write screen destination address → Register B  
3. Write transparent color (e.g., 0x00 for black) → TC register
4. Write PCR: CPY=1 (copy), TT=01 (source transparent)
5. Poll CSR until IT2=1 (PIXAC complete)
6. Clear IT2 by reading CSR
```

**Two-Color Pattern Fill:**

```
1. Write pattern bits address → Register A
2. Write destination address → Register B
3. Write foreground color → FC
4. Write background color → BC
5. Write INDEX = 0 (start at first nibble)
6. Write PCR: BIT=1, COL=1 (BCOLOUR2 mode)
7. Wait for IT2 interrupt
```
- **Control and status** flags

---

## Coprocessor Interface

### High-Speed External Processor Access

The SCC66470 provides a dedicated interface for external coprocessors or specialized graphics processors:

### Coprocessor Signals

| Signal | Pin | Function |
|--------|-----|----------|
| **CYREQ** | 103 | Cycle Request input (active LOW) |
| **CYACK** | 107 | Cycle Acknowledge output (active LOW) |
| **DT** | 108 | Data Transfer strobe (active LOW) |

### Features

- **Direct DRAM access** - Coprocessor can access display/system memory
- **High-priority arbitration** - Coprocessor gets priority over CPU
- **PIXAC access** - External processor can use pixel accelerator
- **Mailbox implementation** - Large data exchange with host systems
- **No CPU intervention** - Coprocessor operates independently

### Applications

1. **DSP for image processing** - Real-time filtering, compression
2. **3D graphics processors** - Polygon rendering, texture mapping
3. **Host computer interface** - PC or workstation as coprocessor
4. **Specialized video processors** - Effects, transitions, overlays

---

## Interrupt System

### Interrupt Output

**INT (pin 54)** - Open-drain interrupt output (active LOW)
- **Requires external pull-up resistor** (4.7kΩ typical)
- Signals CPU of events requiring attention

### Interrupt Sources

The SCC66470 can generate interrupts from:

1. **DCA (Dynamic Control Array) Interrupt**
   - Generated when DCA fetches interrupt instruction
   - Sets IT1 bit in CSR register
   - Used for display list processing completion

2. **PIXAC Interrupt**
   - Generated when pixel accelerator operation completes
   - Coprocessor can reset PIXAC code to trigger interrupt
   - Sets IT2 bit in CSR register
   - Signals completion of graphics operations

### Interrupt Control

Control via CSR (Control/Status Register):
- **IT1 bit** - DCA interrupt status flag
- **IT2 bit** - PIXAC interrupt status flag
- **DI1 bit** - Disable IT1 from asserting INT pin
- **DI2 bit** - Disable IT2 from asserting INT pin

### Interrupt Handling

1. Interrupt source asserts condition
2. Corresponding IT bit is set in CSR
3. If not disabled (DI bit), INT pin asserted
4. CPU reads CSR register
5. IT bits are automatically cleared on read
6. INT pin is deasserted

---

## Register Map

### Internal Registers Overview

The SCC66470 contains numerous memory-mapped registers accessible only when the chip is selected (CS asserted). Registers have different memory addresses in **Master/Slave TV** and **Slave Dual** modes to allow independent access when multiple devices are used.

**Note**: Addresses shown in Table 20 below are valid for **Master and Slave TV mode only**. In Slave Dual mode, register addresses are offset to different locations (see Address Map Table 1).

### Table 20: Complete SCC66470 Register Map

| Acronym | Address | R/W | Description | Key Bit Fields |
|---------|---------|-----|-------------|----------------|
| **CSR** | 0x1FFFE0 | W | Control and Status Register (Write) | DI1, DI2, EW, DD1, DD2, DM1, DM2, TD, CG, DD, ED, ST |
| **CSR** | 0x1FFFE1 | R | Control and Status Register (Read) | PA, FG, DA, IC, DF, CM, FG, LS, DC, IT1, IT2, BE |
| **DCR** | 0x1FFFE2 | W | Display Control Register | DE, SM, CM, IC, DF, LS, SS |
| **VSR** | 0x1FFFE4 | W | Video Start Register | Video display base address (upper bits) |
| **DCR2** | 0x1FFFE7 | W | Display Control Register 2 | OM1, OM2, ID, MF1, MF2, FT1, FT2 |
| **DCP** | 0x1FFFE8 | W | Display Control Pointer | DCA file pointer |
| **BCR** | 0x1FFFEA | W | Border Color Register | Border color value |
| **SWM** | 0x1FFFEC | W | Stop/Wait Mode Register | Power control modes |
| **STM** | 0x1FFFEF | W | Start Mode Register | Video timing start control |
| **A** | 0x1FFFF0 | W | PIXAC Register A | Operand A address/value |
| **B** | 0x1FFFF1 | W | PIXAC Register B | Operand B address/value |
| **PCR** | 0x1FFFF4 | W | PIXAC Control Register | N, INV, BIT, TT, NI, COL, EXC, CPY, CMP, RTL, SHK, ZOM |
| **MASK** | 0x1FFFF7 | W | PIXAC Mask Register | Pixel mask for operations |
| **SHIFT** | 0x1FFFF8 | W | PIXAC Shift Register | Shift amount for operations |
| **INDEX** | 0x1FFFB | W | PIXAC Index Register | Index value for operations |
| **FC** | 0x1FFFFC | W | PIXAC Foreground Color | Foreground color value |
| **BC** | 0x1FFFFD | W | PIXAC Background Color | Background color value |
| **TC** | 0x1FFFFE | W | PIXAC Transparent Color | Transparency color key |

**Register Access Notes:**
- All registers are write-only except CSR which has separate read/write functions at different addresses
- Reading CSR (0x1FFFE1) returns status; writing CSR (0x1FFFE0) sets control
- '*' in bit field indicates data bit; 'x' indicates don't care/reserved
- Registers must be accessed as 16-bit words aligned on even addresses

### Register Categories

#### System Control Registers
- **CSR**: Main control and status - interrupts, DRAM timing, bus error, watchdog

#### Display Control Registers  
- **DCR**: Display mode, color model, screen enable
- **DCR2**: Output modes, mosaic effects, display file type
- **VSR**: Video memory base address within first 1 MB
- **DCP**: Pointer to Display Control Array (DCA) for dynamic effects
- **BCR**: Border color for overscan area
- **STM/SWM**: Video timing and power management

#### PIXAC Registers (Pixel Accelerator)
- **A, B**: Source and destination operand addresses
- **PCR**: Operation control (copy, compare, zoom, shrink, etc.)
- **MASK**: Pixel masking for selective operations
- **SHIFT**: Bit shift amount for operations
- **INDEX**: Index register for indirect addressing
- **FC, BC, TC**: Foreground, background, and transparent colors

### Detailed Register Descriptions

#### Control and Status Register (CSR)

The CSR register controls system-related functions. When written to (0x1FFFE0), it functions as a CONTROL register. When read from (0x1FFFE1), it returns STATUS information. The control register is reset to zero during initialization.

**CSR Control Register (Write - 0x1FFFE0):**

| Bit | Name | Function |
|-----|------|----------|
| 15 | DI1 | Disable Interrupt 1 - Masks IT1 (DCA) interrupt |
| 14 | DI2 | Disable Interrupt 2 - Masks IT2 (PIXAC) interrupt |
| 13-11 | - | Reserved |
| 10 | EW | Early Write DTACK - Advances DTACK on write by 2-4 clocks |
| 9-8 | DD1, DD2 | DTACK Delay for ROM - Controls ROM access timing (0-3 delays) |
| 7-6 | DM1, DM2 | DRAM Mode - Selects DRAM type:<br/>00=Normal, 01=Nibble, 10=Page, 11=Dual-port |
| 5 | TD | Type DRAM - Selects DRAM capacity:<br/>0=64K devices, 1=256K devices |
| 4 | CG | Character Generator - Enables character generator ROM access |
| 3 | DD | DTACK Delay - Additional ROM timing control |
| 2 | ED | Early DTACK - Advances read DTACK by 2 clocks |
| 1 | ST | Stop - Stops video timing generator |
| 0 | BE | Bus Error Enable - Enables watchdog timer bus error generation |

**CSR Status Register (Read - 0x1FFFE1):**

| Bit | Name | Function |
|-----|------|----------|
| 15 | PA | PIXAC Active - PIXAC operation in progress |
| 14 | FG | Figure - DCA figure processing active |
| 13 | DA | Display Active - Display timing active |
| 12 | IC | Internal Cycle - Internal access in progress |
| 11 | DF | Display File - Display file processing active |
| 10 | CM | Color Mode - Current color mode active |
| 9 | FG | Foreground - Foreground processing active |
| 8 | LS | Line Start - Line start condition |
| 7-4 | - | Reserved |
| 3 | DC | Display Complete - Display frame complete |
| 2 | IT1 | Interrupt 1 - DCA operation complete (cleared on CSR read) |
| 1 | IT2 | Interrupt 2 - PIXAC operation complete (cleared on CSR read) |
| 0 | BE | Bus Error Flag - Watchdog timer timeout occurred |

#### Display Control Register (DCR - 0x1FFFE2)

Controls display mode, synchronization, and screen enable.

| Bit | Name | Function |
|-----|------|----------|
| 15 | DE | Display Enable - Enables video output |
| 14-13 | - | Reserved |
| 12 | SM | Synchronization Mode - 0=Master, 1=Slave |
| 11 | CM | Color Mode - Selects color encoding method |
| 10 | IC | Interlace - Enables interlaced video |
| 9 | DF | Display File - Enables DCA display file processing |
| 8 | LS | Line Start - Line start trigger |
| 7-1 | - | Reserved |
| 0 | SS | Screen Start - Screen start trigger |

#### Display Control Register 2 (DCR2 - 0x1FFFE7)

Controls output modes, mosaic effects, and display file types.

| Bit | Name | Function |
|-----|------|----------|
| 15-14 | OM1, OM2 | Output Mode - Selects RGB, composite, or Y/C output |
| 13 | ID | Interlace/Double - Display mode selection |
| 12-11 | MF1, MF2 | Mosaic Factor - Pixel replication for mosaic effect:<br/>00=No mosaic, 01=2×, 10=4×, 11=8× |
| 10-8 | FT1, FT2 | File Type - Display file format selection |
| 7-0 | - | Reserved |

#### Video Start Register (VSR - 0x1FFFE4)

Specifies the base address of the video display memory within the first 1 MB of address space. The register holds the upper address bits; lower bits determine the line width and pixel format.

**Format**: 16-bit address pointer aligned to display memory boundaries.

#### Display Control Pointer (DCP - 0x1FFFE8)

Points to the Display Control Array (DCA) file in memory. The DCA contains instructions for dynamic video effects, multiple planes, and per-line display control.

**Format**: 16-bit pointer to DCA instruction list.

#### Border Color Register (BCR - 0x1FFFEA)

Defines the color displayed in the overscan/border area outside the active display region.

**Format**: 16-bit color value in current display color mode.

#### PIXAC Control Register (PCR - 0x1FFFF4)

Controls the Pixel Accelerator (PIXAC) operations.

| Bit | Name | Function |
|-----|------|----------|
| 15 | N | N-bit mode - Selects operation bit width |
| 14 | INV | Invert - Inverts operation result |
| 13 | BIT | Bit mode - Enables bit-level operations |
| 12-11 | TT | Transparency Type - Transparency handling mode |
| 10 | NI | No Increment - Disables auto-increment addressing |
| 9 | COL | Color - Color mode operation |
| 8 | EXC | Exchange - Swaps source and destination |
| 7 | CPY | Copy - Enables copy operation |
| 6 | CMP | Compare - Enables compare operation |
| 5 | RTL | Right to Left - Reverses operation direction |
| 4 | SHK | Shrink - Enables shrink/reduce operation |
| 3-0 | ZOM | Zoom - Zoom/magnification factor |

#### PIXAC Operand Registers (A, B - 0x1FFFF0, 0x1FFFF1)

- **Register A**: First operand address or immediate value
- **Register B**: Second operand address or immediate value

Used for source and destination addresses in PIXAC operations. Support both direct addressing and immediate data depending on operation mode.

#### PIXAC Data Registers

- **MASK (0x1FFFF7)**: Bit mask for selective pixel operations
- **SHIFT (0x1FFFF8)**: Shift count for barrel shifter operations
- **INDEX (0x1FFFB)**: Index offset for indirect addressing modes
- **FC (0x1FFFFC)**: Foreground color for drawing operations
- **BC (0x1FFFFD)**: Background color for pattern fills
- **TC (0x1FFFFE)**: Transparent color key for masking

---

## Timing Specifications

### Clock Specifications

| Parameter | Symbol | Min | Typ | Max | Unit |
|-----------|--------|-----|-----|-----|------|
| Crystal Frequency | f_XTAL | - | 30.3 | - | MHz |
| XT/2 Frequency | f_XT/2 | - | 15.15 | - | MHz |
| XT/4 Frequency | f_XT/4 | - | 7.575 | - | MHz |
| Pixel Clock | f_PCLK | - | - | 15 | MHz |

### System Bus Timing

The SCC66470 timing is synchronized to the system clock and is compatible with 680XX processors running at various speeds.

#### DTACK Timing
- **DRAM access:** Acknowledged as soon as data is available
- **ROM access:** ~16 clock periods (programmable with DD bits)
- **Register access:** Immediate after arbitration
- **Programmable delays** via CSR register for different memory speeds

### Video Timing

#### Typical Display Modes

**NTSC (60 Hz):**
- Lines per frame: 525 (active ~480)
- Horizontal frequency: ~15.73 kHz
- Vertical frequency: 60 Hz

**PAL (50 Hz):**
- Lines per frame: 625 (active ~576)
- Horizontal frequency: ~15.625 kHz
- Vertical frequency: 50 Hz

#### Programmable Parameters
- All timing parameters fully programmable
- Supports non-standard resolutions
- Double-scan modes for reduced flicker

---

## Design Considerations

### Critical Design Requirements

#### 1. Open-Drain Outputs - Pull-up Resistors Required

Two pins **MUST** have external pull-up resistors (4.7kΩ to VDD recommended):

| Pin | Signal | Function |
|-----|--------|----------|
| 37 | DTACK | Data Transfer Acknowledge |
| 54 | INT | Interrupt Request |

**Without pull-ups, these signals will not function correctly!**

#### 2. Crystal Circuit

**XTAL1 (pin 119)** and **XTAL2 (pin 2)** require:
- **30.3 MHz crystal** for CD-i applications
- **Load capacitors** (typically 15-30 pF each to ground)
- **Series resistor** (optional, for amplitude control)
- XTAL1 can accept external CMOS clock input if crystal is not used

#### 3. Test Pin

**TST (pin 60)** - Must be tied to **VSS (ground)** for normal operation
- Used only for factory testing
- Leaving floating or HIGH will cause malfunction

#### 4. Reset Input

**RSTIN (pin 58)** - Active LOW reset input
- **Schmitt trigger input** with hysteresis
- **Internal pull-up** present
- Can be driven by RC network or reset supervisor IC
- Must be held LOW for at least several clock cycles

#### 5. Master/Slave Configuration

**M/S (pin 59)** - Configures device as Master or Slave
- **LOW = Slave mode** - Synchronizes to external sync
- **HIGH = Master mode** - Generates sync signals
- Must be stable at power-up and reset

#### 6. Power Supply Decoupling

With **8 VDD pins** and **7 VSS pins**, proper decoupling is essential:
- **100 nF ceramic capacitor** at each VDD pin (close to IC)
- **10 µF tantalum or electrolytic** near device
- **Star-ground** or ground plane for VSS connections
- Separate analog and digital grounds if possible

#### 7. Signal Integrity

**3-state buses** require careful design:
- **Terminate long traces** (series resistors, typically 22-33Ω)
- **Memory data bus (MD0-MD15)** - Critical for DRAM timing
- **System data bus (D0-D15)** - Consider bus contention
- **Address buses** - Fan-out and loading considerations

#### 8. Memory Layout

For optimal performance:
- **Place DRAM chips close** to SCC66470
- **Match trace lengths** on address/data buses
- **Keep RAS/CAS traces short** and equal length
- **Consider using DRAM with SOJ packages** for better signal integrity

#### 9. Video Output

**V0-V7 (video outputs)** typically drive:
- **External 8-bit DAC** for analog RGB output
- **Palette RAM** (e.g., Bt478) for color lookup
- **Video encoder** for composite/S-Video
- **Series termination** (22-33Ω) recommended for DAC inputs

#### 10. Coprocessor Interface

If not using coprocessor:
- **CYREQ (pin 103)** - Tie to VDD (HIGH) to disable
- **CYACK and DT** can be left unconnected (outputs)

### Typical Application Circuit

```
                                 +5V
                                  │
                                  ├─── VDD (8 pins)
                                  │    (0.1µF each + 10µF)
                                  │
        30.3 MHz              ┌───┴────┐
         Crystal ─────────────┤ XTAL1  │
           │    15-30pF       │        │
           └──────┴───────────┤ XTAL2  │
                          GND │        │
                              │SCC66470│
   CPU (68000) ──────────────┤        │
   Address/Data/Control       │        ├──────── DRAM (1-4 banks)
                              │        │         256K×4 or 64K×16
   4.7kΩ    +5V              │        │
     │       │               │ DTACK  │
     └───────┤               │  INT   │
             │               │        │
   ROM ──────┤ CSROM         │        ├──────── Video DAC
   I/O ──────┤ CSIO          │  V0-V7 │         (8-bit)
             │               │  PCLK  │
   TST ──────┤ (to GND)      │ HSYNC  │
   M/S ──────┤ (config)      │ VSYNC  ├──────── To Monitor
             │               │ BLANK  │
   RSTIN ────┤               │        │
                          ───┤ VSS    │
                         GND └────────┘
                             (7 pins)
```

### CD-i System Integration

The SCC66470 was designed specifically for CD-i systems:
- **Works with SCC68070** main processor
- **Shares DRAM** between CPU and video
- **Handles all video generation** and system control
- **Reduced chip count** vs. discrete solution
- **Standardized CD-i display formats**

---

## Applications

### Primary Application: CD-i Systems

The SCC66470 is the standard video controller for **Philips CD-i (Compact Disc Interactive)** players, providing:
- Full-screen video playback
- Interactive graphics overlays
- Menu systems and user interface
- Photo CD display
- CD+G (Graphics) support

### Other Applications

#### Home Computers
- Low-cost color display controller
- Integrated memory controller reduces parts
- Hardware graphics acceleration
- Multiple video standards support

#### Personal Computers
- Graphics card controller
- Video capture/frame grabber interface
- Multimedia applications

#### Intelligent Color Terminals
- High-resolution text and graphics
- VT100/ANSI terminal emulation
- X-Window terminals
- CAD/CAM workstations

#### Home Entertainment
- Video game consoles
- Set-top boxes
- Interactive TV systems
- Karaoke machines

#### Industrial Applications
- Man-machine interfaces (HMI)
- Process control displays
- Medical imaging displays
- Test equipment with graphical displays

#### Graphics/Text/I/O Systems
- Multi-function I/O controller
- Graphics workstations
- Video editing systems
- Animation systems

---

## Register Details

### Control/Status Register (CSR)

The CSR is the master control register for the SCC66470. It controls:

- **DRAM configuration** (type, mode, timing)
- **Bus timing** (DTACK delays)
- **Interrupt control** (enable/disable, status)
- **Bus error** (watch-dog timer)
- **System configuration**

### Display Control Registers

#### Base Address Registers
- **Display base address** - Starting address of frame buffer
- **Line width** - Bytes per line (stride)
- Allows display to be placed anywhere in DRAM

#### Resolution Registers
- **Horizontal display** - Active pixels per line
- **Vertical display** - Active lines per field
- **Horizontal total** - Total pixels including blanking
- **Vertical total** - Total lines including blanking

#### Synchronization Registers
- **HSYNC position** - Where horizontal sync starts
- **HSYNC width** - Duration of horizontal sync
- **VSYNC position** - Where vertical sync starts
- **VSYNC width** - Duration of vertical sync

### DCA (Dynamic Control Array)

The DCA is a display list processor that can:
- **Automatically update** display parameters
- **Change display mode** mid-screen (split screen)
- **Generate interrupts** at specific times
- **Implement scrolling** and windowing

### PIXAC Registers

Control the pixel accelerator:
- **Source/Destination addresses**
- **Operation size** (width × height)
- **Logical operation** (copy, OR, AND, XOR, etc.)
- **Transparency** control
- **Status flags** (busy, complete)

---

## Performance Characteristics

### Memory Bandwidth

The SCC66470 provides excellent memory bandwidth through:
- **Shared DRAM** for CPU and video
- **Interleaved access** - Video during display, CPU during blanking
- **Page mode DRAM** support for faster access
- **No wait states** during active display (CPU can still access memory)

### Graphics Performance

Hardware acceleration provides:
- **Fast bit-block transfers** - 16 bits per operation
- **Logical operations** in hardware (AND, OR, XOR)
- **Fill operations** - Rectangle fills without CPU
- **Coprocessor interface** for external acceleration

### Typical Pixel Rates

| Resolution | Refresh | Pixel Clock | Bandwidth |
|------------|---------|-------------|-----------|
| 384×280 | 60 Hz | ~7.5 MHz | ~2.1 MB/s (8-bit) |
| 384×560 | 50 Hz | ~11 MHz | ~4.3 MB/s (8-bit) |
| 768×280 | 60 Hz | ~15 MHz | ~4.2 MB/s (8-bit) |
| 384×280 | 60 Hz | ~7.5 MHz | ~1.05 MB/s (4-bit) |

---

## Differences from Other Controllers

### vs. Generic VGA Controllers

**Advantages:**
- **Integrated memory controller** (VGA requires separate)
- **Hardware graphics acceleration** (PIXAC)
- **Multiple DRAM types** supported
- **TV standards** (50/60 Hz) not just VGA timings
- **Coprocessor interface** for expansion

**Limitations:**
- **Maximum 256 colors** direct (vs. 256K colors in VGA)
- **Non-standard** (CD-i specific vs. PC standard)

### vs. Amiga Denise/Lisa

**Similarities:**
- Custom chip for specific system
- Hardware sprites/overlays
- Multiple video modes

**SCC66470 Advantages:**
- **Higher resolution** capability (768×560 vs 640×512)
- **Integrated DRAM controller**
- **Coprocessor interface**
- **680XX bus compatible**

---

## CD-i System Integration

### Historical Context

The SCC66470 was specifically designed as the **primary video and system controller** for the **Philips CD-i (Compact Disc Interactive)** platform, co-developed by Philips and Sony in the mid-1980s. The CD-i system represented one of the first attempts to create a consumer multimedia platform combining video games, educational content, and entertainment on a single standardized system.

### CD-i Platform Overview

**Development Timeline:**
- **1984**: Development of CD-i format began (2 years after CD audio launch)
- **March 1986**: First public announcement at Microsoft's CD-ROM Conference in Seattle
- **1988**: First professional CD-i systems (180/181/182 modular series)
- **December 1991**: Consumer launch in North America (CDI 910)
- **1992-1996**: Active consumer market period
- **1998**: Format officially discontinued by Philips

**Target Markets:**
- Home entertainment and multimedia
- Educational software and edutainment
- Interactive encyclopedias and reference
- Video games and arcade-style titles
- Business presentations and kiosks
- Training and point-of-sale applications

### SCC66470 in CD-i Architecture

The SCC66470 worked in conjunction with the **Philips SCC68070** (16/32-bit CPU) to form the core of the CD-i system:

```
┌──────────────────────────────────────────────────────────────┐
│                   CD-i System Architecture                    │
└──────────────────────────────────────────────────────────────┘

┌─────────────────┐         ┌──────────────────────────────────┐
│   SCC68070      │◄───────►│       SCC66470 VSC               │
│   @ 15.5 MHz    │  68k    │   Video & System Controller      │
│                 │  Bus    │                                  │
│  - CPU Core     │         │  - Video Generation (768×560)    │
│  - DMA (2ch)    │         │  - DRAM Controller (1.5MB)       │
│  - I²C          │         │  - Pixel Accelerator (PIXAC)     │
│  - UART         │         │  - Coprocessor Interface         │
│  - Timers       │         │  - ROM/IO Control                │
└─────────────────┘         └──────────────────────────────────┘
         │                              │
         │                              │
         ├──────────────────────────────┤
         │                              │
         ▼                              ▼
┌──────────────────┐         ┌──────────────────────────────┐
│   Shared DRAM    │         │    Video Output              │
│   Memory Pool    │         │                              │
│   (1 MB typical) │         │  - NTSC/PAL Encoder          │
│                  │         │  - RGB Output (SCART)        │
│  - Program Code  │         │  - S-Video (certain models)  │
│  - Video Buffer  │         │  - Composite Video           │
│  - Audio Data    │         │  - 256 colors on screen      │
│  - Temp Data     │         │  - 16.7M color palette       │
└──────────────────┘         └──────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────┐
│      Additional CD-i Components        │
│                                        │
│  - MCD 221: Audio ADPCM Controller     │
│  - CD-ROM Drive (single speed)         │
│  - MPEG-1 Cartridge (optional, DVC)   │
│  - Input Controllers                   │
└────────────────────────────────────────┘
```

### Technical Specifications in CD-i Context

**Display Capabilities in CD-i Players:**
- **Standard Resolutions**: 256×224 to 512×480 pixels (marketed specification)
- **Maximum Capability**: 768×560 pixels (SCC66470 hardware capability)
- **Color Support**: 
  - **On-screen**: 32,768 colors simultaneous (16-bit high color)
  - **Palette**: 16.7 million colors (24-bit true color)
  - **Common mode**: 256 colors from palette
- **Video Standards**: Both NTSC and PAL output encoding
- **Refresh Rates**: 50 Hz (PAL) and 60 Hz (NTSC)

**Memory Configuration in CD-i Systems:**
- **Main RAM**: 128 KB to 1 MB depending on model
- **Video RAM**: Shared with main RAM (unified memory architecture)
- **ROM**: 512 KB for CD-RTOS (CD Real-Time Operating System, based on OS-9)
- **DRAM Controller**: Integrated in SCC66470, managing all memory access

**System Performance:**
- **CPU Speed**: 15.5 MHz (SCC68070)
- **Pixel Clock**: Up to 15 MHz (SCC66470)
- **Memory Bandwidth**: Shared between CPU, video, and audio subsystems
- **Graphics Acceleration**: PIXAC hardware for faster bitmap operations

### CD-i Player Models Using SCC66470

The SCC66470 was used in multiple generations of CD-i players:

**Philips Consumer Models:**
- **CDI 910 (NA)/ 205 (EU)**: First consumer model (Dec 1991), $799 launch price
- **CDI 210**: Popular early model
- **CDI 220**: Widely distributed version
- **CDI 450**: Budget gaming-focused model (1994)
- **CDI 550**: Included MPEG cartridge
- **CDI 470/490**: Educational market focus
- **CDI 21TCDi30**: Integrated TV+CD-i system

**Professional Models:**
- **180/181/182**: Modular professional system (1988)
- **600 Series** (601, 602, 604, 605, 615, 660, 670): Development systems
- **300 Series** (310, 350, 360, 370): Portable professional players

**Third-Party Manufacturers:**
- **Sony**: "Intelligent Discman" IVO portable CD-i players (1990-1991)
- **GoldStar (LG)**: GDI-700 with Motorola 68341 (faster than Philips models)
- **Bang & Olufsen**: BeoCenter AV5 (TV with integrated CD-i, 1997-2001)
- **Kyocera**, **Memorex**, **Grundig**: Various licensed models

### Graphics Capabilities in Practice

**Real-World CD-i Applications:**

1. **Video Games**:
   - Sprite-based games using PIXAC acceleration
   - Full-motion video (FMV) games with MPEG cartridge
   - Notable titles: Dragon's Lair, Mad Dog McCree, Burn:Cycle
   - Nintendo licensed titles: Hotel Mario, Zelda CD-i games

2. **Educational Content**:
   - Interactive encyclopedias with graphics and video
   - Museum tours with high-resolution images
   - Children's edutainment (Busytown, Berenstain Bears)

3. **Multimedia Entertainment**:
   - Music CDs with interactive features (Todd Rundgren's "No World Order")
   - Game show adaptations (Jeopardy!, Name That Tune)
   - Video playback with Digital Video Cartridge

4. **Business Applications**:
   - Point-of-sale demonstrations (Peugeot 605 automobile)
   - Training programs (Renault staff training)
   - Kiosk systems (retail and information)

### SCC66470 Programming Model for CD-i

**Memory Map (Typical CD-i System Implementation):**

*Note: This represents the CD-i system's address map as seen by the SCC68070 CPU. This differs from the SCC66470's internal address decoding (see Table 1 in Architecture section) because CD-i systems use external address decode logic to remap the ROM to the bottom of memory for CPU boot requirements.*

```
0x000000 - 0x07FFFF : System ROM (512 KB) - CD-RTOS
0x080000 - 0x0FFFFF : Reserved
0x100000 - 0x1FFFFF : DRAM (1 MB typical in consumer models)
0x200000 - 0x2FFFFF : Video RAM (part of shared DRAM)
0x300000 - 0x3003FF : SCC66470 Registers
0x300400 - 0x3007FF : Reserved
0x400000 - 0x4FFFFF : I/O and Peripherals
```

**Address Mapping Note:**
- The SCC66470 chip internally decodes ROM at **0x180000-0x1FFBFF** (Table 1)
- CD-i systems remap ROM to **0x000000-0x07FFFF** using external glue logic
- This allows the SCC68070 CPU to boot from ROM at address 0x000000 as required by 68000 architecture
- The **CSROMN** output from SCC66470 controls the actual ROM chip regardless of address translation

**Video Memory Organization:**
- Bit-mapped frame buffer in shared DRAM
- CPU and video controller share memory bandwidth
- PIXAC provides DMA for fast bitmap operations
- Run-length encoded images for compression

**Software Development:**
- **OS-9 Real-Time Operating System** (CD-RTOS)
- **C and Assembly** programming languages
- **OptImage Balboa Runtime Libraries** (authoring tools)
- **Script Systems ABCD-I** (development environment)
- **MediaMogul** (multimedia authoring)

### Networking and Advanced Features

**CD-Online / Web-i (1995-1996):**
- Internet access via 14.4k modem
- Email and web browsing capabilities
- Online multiplayer gaming (e.g., RAM Raid)
- Networked multimedia via TeleCD-i technology
- Web browser with limited functionality due to memory constraints

**Technical Limitations:**
- Maximum 80 bookmarks
- 10 Usenet articles at a time
- No Netscape Navigator support
- Virtual keyboard for text input
- High RAM usage overwrote saved game data

### SCC66470 Successor: MCD 212

In later CD-i models, Philips replaced the SCC66470 with the **MCD 212**, an enhanced version with:
- Improved video capabilities
- Better memory controller
- Additional features for later CD-i specifications
- Maintained backward compatibility

Both chips served the same architectural role in CD-i systems.

### CD-i Market Performance

**Sales Figures:**
- **1 million units worldwide** (by October 1994)
- **400,000 units in USA** (by 1996)
- **60,000 units in Netherlands** (by December 1994)
- **Initial price**: $799-999 (1991), later reduced to $599

**Market Reception:**
- High development costs for Philips
- Competition from PC CD-ROM drives and game consoles
- Innovative multimedia concept ahead of its time
- Limited game library compared to dedicated consoles
- Criticized for underpowered gaming performance
- Positive reception for multimedia and educational content

**Discontinuation:**
- Consumer production ended in 1996
- Format officially discontinued in 1998
- Final CD-i game: "Solar Crusade" by Infogrames (1999)
- Continued use in professional/kiosk applications until early 2000s

### Legacy and Historical Significance

The SCC66470, as part of the CD-i platform, represents:

1. **Pioneering Multimedia Integration**: First mainstream attempt at unified multimedia player
2. **Early Internet on TV**: CD-Online was an early "Internet on TV" implementation
3. **Hardware Innovation**: Integrated video + system controller in single chip
4. **Design Philosophy**: Unified memory architecture became standard in later systems
5. **Educational Impact**: Widely used in schools and libraries for educational content

**Modern Relevance:**
- **Retro Gaming Community**: CD-i preservation and homebrew development
- **Museum Collections**: Preserved as historical multimedia artifact
- **Design Lessons**: Informed later multimedia platform designs (DVD players, game consoles)
- **Emulation**: CD-i emulators (CD-i Emulator, etc.) preserve software library

### Technical Comparison: CD-i vs. Contemporaries

| Feature | CD-i (SCC66470) | Sega CD | 3DO | PC CD-ROM |
|---------|-----------------|---------|-----|-----------|
| **Release** | 1991 | 1991 | 1993 | 1989-1990 |
| **CPU** | 68070 @ 15.5MHz | 68000 @ 12.5MHz | ARM60 @ 12.5MHz | 386/486 |
| **Graphics** | SCC66470 VSC | VDP (Sega) | Custom | VGA/SVGA |
| **Resolution** | 768×560 max | 320×224 | 640×480 | 640×480+ |
| **Colors** | 32,768 on screen | 512 on screen | 32,768 on screen | 256+ |
| **RAM** | 1 MB | 768 KB | 2-3 MB | 4-16 MB |
| **Price** | $799 | $299 add-on | $699 | $1500+ |

---

## Troubleshooting Guide

### Common Issues

#### No Video Output
1. Check **TST pin** - Must be tied to ground
2. Verify **crystal oscillator** - Check XTAL1/XTAL2, XT/2, XT/4 outputs
3. Check **M/S configuration** - Should be Master for standalone
4. Verify **display enable** registers
5. Check **DRAM** initialization and refresh

#### Display Instability
1. Check **DRAM timing** configuration (CSR register)
2. Verify **DRAM type** setting matches actual devices
3. Check **power supply decoupling** - Add capacitors if needed
4. Verify **RAS/CAS timing** with oscilloscope

#### CPU Cannot Access Memory
1. Check **CS input** - Must be asserted for SCC66470 access
2. Verify **DTACK pull-up** resistor (4.7kΩ to +5V)
3. Check **address decoding** - Correct address range?
4. Look for **bus contention** on data bus

#### Interrupts Not Working
1. Check **INT pull-up** resistor (4.7kΩ to +5V)
2. Verify **interrupt enable** bits in CSR
3. Check **interrupt sources** are generating events
4. Read **CSR register** to clear interrupt flags

#### Graphics Corruption
1. Check **memory bandwidth** - Too much contention?
2. Verify **DRAM refresh** is working
3. Check **signal integrity** on memory bus
4. Look for **power supply noise**

---

## Revision History

| Version | Date | Description |
|---------|------|-------------|
| 1.0 | 2025-10-19 | Initial comprehensive documentation |
| 1.1 | 2025-10-20 | Added extensive CD-i System Integration section with historical context, player models, market performance, and technical comparisons |
| 1.2 | 2025-10-20 | Added complete Table 1 address map from datasheet; clarified ROM address mapping differences between SCC66470 chip internal decoding and CD-i system implementation |
| 2.0 | 2025-10-20 | **Major technical enhancement**: Complete register table (Table 20) with all 17 registers; Detailed register bit descriptions (CSR, DCR, DCR2, VSR, DCP, BCR, PCR, PIXAC registers); Comprehensive DRAM controller section (arbitration, timing modes, refresh, bank organization); Display Control Architecture (DCA/ICA) with instruction set; Enhanced PIXAC documentation with full operation modes, barrel shifter, transparency, zoom/shrink; Display file types and formats |

---

## References

### Primary Documentation
1. **SCC66470/03 Product Specification** - Philips Semiconductors, October 29, 1991
2. **SCC66470 QFP-120 Pinout Specification** - Complete pin table with functions

### Related Documents
- **CD-i Full Functional Specification** - Philips Interactive Media
- **SCC68070 User Manual** - CD-i main processor
- **680XX Processor Family** documentation
- **Green Book Specification** - CD-i system standard (Philips/Sony, May 1994)
- **CD-RTOS Documentation** - CD Real-Time Operating System (OS-9 based)

### Web Resources
- **Wikipedia: Compact Disc Interactive** - Comprehensive CD-i platform history and specifications
- **CD-i technical information** - Historical technical data
- **Philips CD-i History** - Development and market information

### Application Notes
- CD-i system design guidelines
- DRAM controller configuration
- Video timing generation
- Graphics acceleration programming
- CD-i multimedia authoring tools

---

## Notes

This document was compiled from:
- Official Philips SCC66470/03 Product Specification (61 pages) via OCR extraction
- QFP-120 complete pinout specification
- Technical analysis of functional blocks
- **Wikipedia CD-i article** - Historical context and market information
- CD-i platform documentation and research

The SCC66470 is a **legacy component** no longer in production but remains important for:
- **CD-i system maintenance** and preservation
- **Retro computing projects**
- **Educational purposes** - example of integrated multimedia controller
- **Historical significance** - pioneering multimedia technology from the early 1990s

---

**Document prepared:** October 19, 2025  
**Enhanced with CD-i context:** October 20, 2025  
**Based on:** Philips SCC66470/03 official documentation, October 29, 1991

---

*End of Document*
