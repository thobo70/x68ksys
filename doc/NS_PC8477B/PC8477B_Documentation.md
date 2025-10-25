# PC8477B (SuperFDC™) Advanced Floppy Disk Controller - Technical Documentation

**National Semiconductor Corporation**  
**Product Specification: August 1993**

---

## Table of Contents

1. [Overview](#overview)
2. [Key Features](#key-features)
3. [General Description](#general-description)
4. [Package Information](#package-information)
5. [Pin Descriptions](#pin-descriptions)
   - [PLCC-68 Pinout](#plcc-68-pinout)
   - [PQFP-60 Pinout](#pqfp-60-pinout)
6. [Functional Block Diagram](#functional-block-diagram)
7. [Register Description](#register-description)
8. [Command Set](#command-set)
9. [Functional Description](#functional-description)
10. [Data Separator](#data-separator)
11. [Write Precompensation](#write-precompensation)
12. [Perpendicular Recording Mode](#perpendicular-recording-mode)
13. [FIFO Operation](#fifo-operation)
14. [DMA and Interrupt Modes](#dma-and-interrupt-modes)
15. [Power Management](#power-management)
16. [Electrical Characteristics](#electrical-characteristics)
17. [Design Considerations](#design-considerations)
18. [PC-AT System Integration](#pc-at-system-integration)
19. [Applications](#applications)

---

## Overview

The **PC8477B (SuperFDC™)** is a high-performance CMOS advanced floppy disk controller designed by National Semiconductor as an enhanced version of the DP8473. It provides complete floppy disk controller functionality with advanced features for PC-AT, PS/2, EISA, and embedded systems.

### Document Information
- **Product Code:** PC8477B
- **Technology:** CMOS
- **Specification Date:** August 1993
- **Manufacturer:** National Semiconductor Corporation

### SuperFDC™ Trademark
SuperFDC™ is a trademark of National Semiconductor Corporation, indicating advanced floppy disk controller technology.

---

## Key Features

### Compatibility
- **Pin and software compatible** with Intel 82077AA FDC
- **Software compatible** with National's DP8473
- **Software compatible** with NEC µPD765 floppy disk controllers
- **Fits all PC-AT, EISA, and PS/2 designs**

### Performance Features
- **16-byte FIFO** (Burst and Non-Burst modes)
  - Programmable threshold
  - Increases system performance at higher data rates
  - Optimized for multi-tasking bus structures
  - Default disabled for backward compatibility

### Data Rates
- **250/300 kb/s** - Standard density
- **500 kb/s** - High density
- **1 Mb/s** - Extended density (ED media)
- Supports both MFM and FM encoding (FM not guaranteed through testing)

### Advanced Recording Features
- **Perpendicular Mode Recording** drive support
  - For Extended Density (ED) media
  - 2.88 MB data capacity on ED floppy drives
  - 4 MB raw capacity
- **Write precompensation** - Software programmable
  - Default: 125 ns at 250/300/500 kb/s
  - Default: 41.67 ns at 1 Mb/s
  - Programmable up to 250 ns
  - Can be disabled

### Data Separator
- **High performance internal analog data separator**
  - No external filter components required
  - Improved window margin performance vs. DP8473
  - Compatible with floppy and floppy-tape drives
  - Meets strict data separator requirements

### System Integration
- **Integrates all PC-AT and PS/2 logic**
  - On-chip oscillator (24 MHz crystal)
  - PC-compatible FDC address decode
  - PS/2 Model 30 and Model 50/60/80 diagnostic registers
  - DMA control circuitry
  - Data Rate and Digital Output registers

### Power Management
- **Low power CMOS design**
- **Manual power down mode**
- **Automatic power down mode** for complete software transparency

### Interface Characteristics
- **High current CMOS disk interface outputs** (48 mA totem-pole)
  - Compatible with CMOS drive inputs
  - Compatible with 150Ω resistor terminated disk drive inputs
- **12 mA microprocessor bus interface buffers**
  - Direct connection to system bus

### Package Options
- **68-pin PLCC** package (Plastic Leaded Chip Carrier)
- **60-pin PQFP** package (Plastic Quad Flat Pack)
  - Ideal for space-limited applications

---

## General Description

The PC8477B advanced floppy disk controller is suitable for all PC-AT, EISA, PS/2, and general-purpose applications. The operational mode (PC-AT, PS/2, or Model 30) is determined by hardware strapping of the **IDENT** and **MFM** pins during reset.

### Operational Modes

The PC8477B can be configured for three different system modes:

| IDENT Pin | MFM Pin | Mode | Description |
|-----------|---------|------|-------------|
| 1 | 1 or NC | **PC-AT Mode** | Standard ISA bus PC compatibility |
| 1 | 0 | **Illegal** | Do not use this combination |
| 0 | 1 or NC | **PS/2 Mode** | IBM PS/2 compatibility |
| 0 | 0 | **Model 30 Mode** | PS/2 Model 30 compatibility |

#### PC-AT Mode
- DMA enable bit in DOR is valid
- TC (Terminal Count) is active HIGH
- Status Registers A and B are disabled (TRI-STATE)
- Standard ISA bus operation

#### Model 30 Mode
- DMA enable bit in DOR is valid
- TC (Terminal Count) is active HIGH
- Status Registers A and B are enabled
- PS/2 Model 30 specific features

#### PS/2 Mode
- DMA enable bit in DOR is don't care (DRQ and INT always enabled)
- TC (Terminal Count) is active LOW
- Status Registers A and B are enabled
- Full PS/2 diagnostic support

### Complete System Solution

The PC8477B provides a complete floppy controller solution requiring only:
- **PC8477B controller**
- **24 MHz crystal**
- **Device chip select** logic
- **Resistor package** for termination

No external data separator components, filters, or additional timing logic required.

### Data Format Support

The PC8477B supports:
- **IBM formats** - Standard PC floppy formats
- **Perpendicular formats** - ED media formats
- **ISO formats** - International standard formats
- All standard sector sizes and track formats

### Enhanced Features vs. Standard FDCs

1. **16-byte FIFO** - Reduces CPU overhead and improves multi-tasking performance
2. **Perpendicular Recording** - Supports newest ED drives (2.88 MB)
3. **Integrated data separator** - No external components
4. **Programmable write precompensation** - Optimizes recording
5. **Low power modes** - Automatic and manual power management
6. **Enhanced diagnostic registers** - PS/2 compatibility
7. **Higher data rates** - Up to 1 Mb/s for tape and ED drives

---

## Package Information

### Package Options

#### PLCC-68 Package
- **68-pin Plastic Leaded Chip Carrier**
- **Order Number:** PC8477BV-1
- **Package Code:** V68A
- Standard through-hole or surface mount
- Full feature set with all pins accessible

#### PQFP-60 Package
- **60-pin Plastic Quad Flat Pack**
- **Order Number:** PC8477BVF-1
- **Package Code:** VF60A
- Space-saving surface mount package
- Some pins removed/consolidated vs. PLCC-68

### Package Differences

When converting from 68-pin PLCC to 60-pin PQFP, eight pins were removed or modified:

1. **NC pins (42, 43)** on PLCC → **GND pins (14, 15)** on PQFP
2. **NC pins (44, 47)** on PLCC → Removed on PQFP
3. **HIFIL (38)** and **LOFIL (37)** on PLCC → Removed on PQFP (no external caps needed)
4. **PLL0 (39)** and **PLL1 (40)** on PLCC → **GND pins (11, 12)** on PQFP
5. **GND pins (9, 12, 21, 65)** on PLCC → Internally connected on PQFP

The PQFP package is fully functional with internal data separator requiring no external components.

---

## Pin Descriptions

### Signal Groups

The PC8477B pins are organized into functional groups:

1. **Microprocessor Interface** - Address, data, control
2. **DMA Interface** - DMA request/acknowledge, terminal count
3. **Disk Interface** - Drive select, motor control, step, direction
4. **Data Interface** - Read data, write data, write gate
5. **Status Inputs** - Track 0, index, write protect, disk change
6. **Configuration** - Mode selection, density select
7. **Clock** - Crystal oscillator
8. **Power** - VCC, GND, analog supplies

---

## PLCC-68 Pinout

### Complete Pin Table

| PLCC Pin | PQFP Pin | Symbol | Type | Function |
|----------|----------|--------|------|----------|
| 1 | 38 | WP | I | Write Protect - Indicates disk is write protected |
| 2 | 39 | TRK0 | I | Track 0 - Indicates head is at track zero |
| 3 | 40 | DACK | I | DMA Acknowledge - Active LOW DMA acknowledge |
| 4 | 41 | RD | I | Read - Active LOW microprocessor read |
| 5 | 42 | WR | I | Write - Active LOW microprocessor write |
| 6 | 43 | CS | I | Chip Select - Active LOW chip select |
| 7 | 44 | A0 | I | Address bit 0 (LSB) |
| 8 | 45 | A1 | I | Address bit 1 |
| 9 | - | GND | PWR | Ground (internal on PQFP) |
| 10 | 46 | A2 | I | Address bit 2 (MSB) |
| 11 | 47 | D0 | I/O | Data bus bit 0 (LSB) |
| 12 | - | GND | PWR | Ground (internal on PQFP) |
| 13 | 48 | D1 | I/O | Data bus bit 1 |
| 14 | 49 | D2 | I/O | Data bus bit 2 |
| 15 | 50 | D3 | I/O | Data bus bit 3 |
| 16 | - | GND | PWR | Ground |
| 17 | 52 | D4 | I/O | Data bus bit 4 |
| 18 | 53 | VCC | PWR | +5V Power supply |
| 19 | 54 | D5 | I/O | Data bus bit 5 |
| 20 | 55 | D6 | I/O | Data bus bit 6 |
| 21 | - | GND | PWR | Ground (internal on PQFP) |
| 22 | 56 | D7 | I/O | Data bus bit 7 (MSB) |
| 23 | 57 | INT | O | Interrupt - Active HIGH interrupt request |
| 24 | 58 | DRQ | O | DMA Request - Active HIGH DMA request |
| 25 | 59 | TC | I | Terminal Count - DMA transfer complete |
| 26 | 60 | INDEX | I | Index - Beginning of track pulse |
| 27 | 1 | IDENT | I | Identity - Mode select (sampled at reset) |
| 28 | 2 | DRATE0 | O | Data Rate bit 0 output |
| 29 | 3 | DRATE1 | O | Data Rate bit 1 output |
| 30 | 4 | DRV2 | I | Drive 2 - Indicates second drive installed |
| 31 | 5 | DSKCHG | I | Disk Change - Drive door opened indicator |
| 32 | 6 | RESET | I | Reset - Active HIGH chip reset |
| 33 | 7 | XTAL1/CLK | I | Crystal 1 / External Clock input (24 MHz) |
| 34 | 8 | XTAL2 | I | Crystal 2 output (24 MHz) |
| 35 | 9 | INVERT | I | Invert - Disk interface polarity control |
| 36 | 10 | GND | PWR | Ground |
| 37 | - | LOFIL | NC | Low Filter - No connect (internal) |
| 38 | - | HIFIL | NC | High Filter - No connect (internal) |
| 39 | 11 | PLL0 | NC | PLL 0 - No connect (GND on PQFP) |
| 40 | 12 | PLL1 | NC | PLL 1 - No connect (GND on PQFP) |
| 41 | 13 | RDATA | I | Read Data - Serial data from disk drive |
| 42 | 14 | NC | NC | No Connect (GND on PQFP) |
| 43 | 15 | NC | NC | No Connect (GND on PQFP) |
| 44 | - | NC | NC | No Connect (removed on PQFP) |
| 45 | 16 | GNDA | PWR | Analog Ground - Data separator ground |
| 46 | 17 | AVCC | PWR | Analog VCC - Data separator +5V supply |
| 47 | - | NC | NC | No Connect (removed on PQFP) |
| 48 | 18 | MFM | I/O | MFM/FM encoding mode (sampled at reset) |
| 49 | 19 | DENSEL | O | Density Select - High/low density indicator |
| 50 | 20 | GND | PWR | Ground |
| 51 | 21 | HDSEL | O | Head Select - Side 0/1 selection |
| 52 | 22 | WGATE | O | Write Gate - Write enable to drive |
| 53 | 23 | WDATA | O | Write Data - Precompensated serial write data |
| 54 | 24 | GND | PWR | Ground |
| 55 | 25 | STEP | O | Step - Step pulse to drive |
| 56 | 26 | DIR | O | Direction - Step in/out control |
| 57 | 27 | MTR0 | O | Motor 0 - Drive 0 motor enable |
| 58 | 28 | DR0 | O | Drive Select 0 output |
| 59 | 29 | GND | PWR | Ground |
| 60 | 30 | VCC | PWR | +5V Power supply |
| 61 | 31 | MTR1 | O | Motor 1 - Drive 1 motor enable |
| 62 | 32 | DR1 | O | Drive Select 1 output |
| 63 | 33 | MTR2 | O | Motor 2 - Drive 2 motor enable |
| 64 | 34 | DR2 | O | Drive Select 2 output |
| 65 | - | GND | PWR | Ground (internal on PQFP) |
| 66 | 35 | MTR3 | O | Motor 3 - Drive 3 motor enable |
| 67 | 36 | DR3 | O | Drive Select 3 output |
| 68 | 37 | VCC | PWR | +5V Power supply |

### PLCC-68 Pin Summary

- **Total Pins:** 68
- **Signal Pins:** 50
- **Power (VCC):** 3 pins (18, 60, 68)
- **Analog Power (AVCC):** 1 pin (46)
- **Ground (GND):** 9 pins (9, 12, 16, 21, 36, 50, 54, 59, 65)
- **Analog Ground (GNDA):** 1 pin (45)
- **No Connect (NC):** 4 pins (37, 38, 39, 40, 42, 43, 44, 47)

---

## PQFP-60 Pinout

### Complete Pin Table

| PQFP Pin | PLCC Pin | Symbol | Type | Function |
|----------|----------|--------|------|----------|
| 1 | 27 | IDENT | I | Identity - Mode select (sampled at reset) |
| 2 | 28 | DRATE0 | O | Data Rate bit 0 output |
| 3 | 29 | DRATE1 | O | Data Rate bit 1 output |
| 4 | 30 | DRV2 | I | Drive 2 present indicator |
| 5 | 31 | DSKCHG | I | Disk Change input |
| 6 | 32 | RESET | I | Reset input (active HIGH) |
| 7 | 33 | XTAL1/CLK | I | Crystal/Clock input (24 MHz) |
| 8 | 34 | XTAL2 | I | Crystal output |
| 9 | 35 | INVERT | I | Interface polarity control |
| 10 | 36 | GND | PWR | Ground |
| 11 | 39 | PLL0 → GND | PWR | Ground (was PLL0 on PLCC) |
| 12 | 40 | PLL1 → GND | PWR | Ground (was PLL1 on PLCC) |
| 13 | 41 | RDATA | I | Read Data input |
| 14 | 42 | NC → GND | PWR | Ground (was NC on PLCC) |
| 15 | 43 | NC → GND | PWR | Ground (was NC on PLCC) |
| 16 | 45 | GNDA | PWR | Analog Ground |
| 17 | 46 | AVCC | PWR | Analog +5V supply |
| 18 | 48 | MFM | I/O | MFM/FM mode indicator |
| 19 | 49 | DENSEL | O | Density Select output |
| 20 | 50 | GND | PWR | Ground |
| 21 | 51 | HDSEL | O | Head Select output |
| 22 | 52 | WGATE | O | Write Gate output |
| 23 | 53 | WDATA | O | Write Data output |
| 24 | 54 | GND | PWR | Ground |
| 25 | 55 | STEP | O | Step pulse output |
| 26 | 56 | DIR | O | Direction output |
| 27 | 57 | MTR0 | O | Motor 0 enable |
| 28 | 58 | DR0 | O | Drive Select 0 |
| 29 | 59 | GND | PWR | Ground |
| 30 | 60 | VCC | PWR | +5V Power supply |
| 31 | 61 | MTR1 | O | Motor 1 enable |
| 32 | 62 | DR1 | O | Drive Select 1 |
| 33 | 63 | MTR2 | O | Motor 2 enable |
| 34 | 64 | DR2 | O | Drive Select 2 |
| 35 | 66 | MTR3 | O | Motor 3 enable |
| 36 | 67 | DR3 | O | Drive Select 3 |
| 37 | 68 | VCC | PWR | +5V Power supply |
| 38 | 1 | WP | I | Write Protect input |
| 39 | 2 | TRK0 | I | Track 0 input |
| 40 | 3 | DACK | I | DMA Acknowledge |
| 41 | 4 | RD | I | Read strobe |
| 42 | 5 | WR | I | Write strobe |
| 43 | 6 | CS | I | Chip Select |
| 44 | 7 | A0 | I | Address bit 0 |
| 45 | 8 | A1 | I | Address bit 1 |
| 46 | 10 | A2 | I | Address bit 2 |
| 47 | 11 | D0 | I/O | Data bus bit 0 |
| 48 | 13 | D1 | I/O | Data bus bit 1 |
| 49 | 14 | D2 | I/O | Data bus bit 2 |
| 50 | 15 | D3 | I/O | Data bus bit 3 |
| 51 | 16 | GND | PWR | Ground |
| 52 | 17 | D4 | I/O | Data bus bit 4 |
| 53 | 18 | VCC | PWR | +5V Power supply |
| 54 | 19 | D5 | I/O | Data bus bit 5 |
| 55 | 20 | D6 | I/O | Data bus bit 6 |
| 56 | 22 | D7 | I/O | Data bus bit 7 |
| 57 | 23 | INT | O | Interrupt request |
| 58 | 24 | DRQ | O | DMA Request |
| 59 | 25 | TC | I | Terminal Count |
| 60 | 26 | INDEX | I | Index pulse |

### PQFP-60 Pin Summary

- **Total Pins:** 60
- **Signal Pins:** 46
- **Power (VCC):** 3 pins (30, 37, 53)
- **Analog Power (AVCC):** 1 pin (17)
- **Ground (GND):** 9 pins (10, 11, 12, 14, 15, 20, 24, 29, 51)
- **Analog Ground (GNDA):** 1 pin (16)

**Note:** The PQFP package has the same functionality as PLCC but in a smaller footprint. Ground pins 11, 12, 14, 15 were NC or PLL pins on the PLCC.

---

## Functional Block Diagram

```
┌────────────────────────────────────────────────────────────────────┐
│                           PC8477B                                   │
│                    SuperFDC™ Controller                             │
│                                                                      │
│  ┌──────────────┐         ┌─────────────────┐                     │
│  │   24 MHz     │         │                 │                      │
│  │  Crystal     ├────────►│  Clock & Timing │                     │
│  │  Oscillator  │         │   Generator     │                      │
│  └──────────────┘         └────────┬────────┘                     │
│   XTAL1  XTAL2                     │                               │
│                                    │                                │
│  ┌───────────────────┐      ┌──────▼──────────┐                   │
│  │  Microprocessor   │      │                 │                    │
│  │    Interface      │◄────►│  Control Logic  │                   │
│  │  - Address Decode │      │  & Sequencer    │                   │
│  │  - Data Bus (8)   │      │                 │                    │
│  │  - CS, RD, WR     │      └─────────────────┘                   │
│  └─────────┬─────────┘               │                             │
│            │                          │                             │
│    A0-A2, D0-D7                      │                             │
│    CS, RD, WR                        │                             │
│                                      │                             │
│  ┌─────────────────┐         ┌───────▼──────────┐                 │
│  │   16-Byte FIFO  │◄───────►│   Register File  │                 │
│  │  - Burst Mode   │         │  - Status Regs   │                 │
│  │  - Non-Burst    │         │  - Control Regs  │                 │
│  │  - Threshold    │         │  - Command Regs  │                 │
│  └─────────┬───────┘         └──────────────────┘                 │
│            │                                                        │
│  ┌─────────▼─────────────────────────────────┐                    │
│  │         Data Separator & PLL              │                    │
│  │  - Phase Locked Loop                      │                    │
│  │  - Clock Recovery                         │                    │
│  │  - No External Components                 │                    │
│  └────┬───────────────────────────────┬──────┘                    │
│       │                               │                            │
│   RDATA (in)                      WDATA (out)                      │
│                                   WGATE (out)                      │
│                                                                     │
│  ┌────────────────────────────────────────────┐                   │
│  │    Write Precompensation Logic             │                   │
│  │  - Programmable 0-250ns                    │                   │
│  │  - Defaults: 125ns @ 250/300/500kb/s      │                   │
│  │  -          41.67ns @ 1Mb/s                │                   │
│  └────────────────────────────────────────────┘                   │
│                                                                     │
│  ┌────────────────────────────────────────────┐                   │
│  │         Disk Interface Control             │                   │
│  │  - Drive Select (DR0-DR3)                 │                   │
│  │  - Motor Control (MTR0-MTR3)              │                   │
│  │  - Head Select (HDSEL)                    │                   │
│  │  - Step & Direction (STEP, DIR)           │                   │
│  │  - Density Select (DENSEL)                │                   │
│  │  - 48mA Drive Capability                  │                   │
│  └────────────────────────────────────────────┘                   │
│              │                                                      │
│       To Floppy Drives                                            │
│                                                                     │
│  ┌────────────────────────────────────────────┐                   │
│  │         DMA Interface                      │                   │
│  │  - DMA Request (DRQ)                      │                   │
│  │  - DMA Acknowledge (DACK)                 │                   │
│  │  - Terminal Count (TC)                    │                   │
│  └────────────────────────────────────────────┘                   │
│                                                                     │
│  ┌────────────────────────────────────────────┐                   │
│  │    Low Power Management                    │                   │
│  │  - Auto Power Down                         │                   │
│  │  - Manual Power Down                       │                   │
│  └────────────────────────────────────────────┘                   │
│                                                                     │
│  Status Inputs: TRK0, INDEX, WP, DSKCHG, DRV2                    │
│  Mode Control: IDENT, MFM, INVERT, RESET                         │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Register Description

The PC8477B contains numerous memory-mapped registers accessible through the address lines A0-A2 and chip select (CS).

### Register Address Map

| A2 | A1 | A0 | PC-AT Mode | PS/2 Mode | Model 30 Mode | Access |
|----|----|----|------------|-----------|---------------|--------|
| 0 | 0 | 0 | SRA | SRA | SRA | Read |
| 0 | 0 | 1 | SRB | SRB | SRB | Read |
| 0 | 1 | 0 | DOR | DOR | DOR | Write |
| 0 | 1 | 0 | - | TDR | TDR | Read |
| 0 | 1 | 1 | TDR | TDR | TDR | Write |
| 1 | 0 | 0 | MSR | MSR | MSR | Read |
| 1 | 0 | 0 | DSR | DSR | DSR | Write |
| 1 | 0 | 1 | FIFO | FIFO | FIFO | Read/Write |
| 1 | 1 | 0 | - | DIR | DIR | Read |
| 1 | 1 | 1 | DIR | CCR | CCR | Read |
| 1 | 1 | 1 | CCR | - | - | Write |

### Key Registers

#### Status Register A (SRA)
- **Interrupt Pending** status
- **Drive 2 Installed** status (PS/2)
- **Step signal** state
- **Direction signal** state
- **Data rate** selection status

#### Status Register B (SRB)
- **Drive Select** status
- **Write Enable** status
- **Read Data** status
- **Write Data** status
- **Motor Enable** status (PS/2)

#### Digital Output Register (DOR)
- **Drive Select** (2 bits) - Select drive 0-3
- **Drive Enable** (4 bits) - Enable drives individually
- **DMA/INT Enable** - Enable DMA and interrupt (PC-AT mode)
- **Reset** - Software reset control
- **Motor Enable** (4 bits) - Motor control for 4 drives

#### Main Status Register (MSR)
- **Request For Master** (RQM) - Ready for command/data
- **Data Input/Output** (DIO) - Transfer direction
- **Non-DMA Mode** - Execution in non-DMA mode
- **Command Busy** (CB) - Command in progress
- **Drive Busy** (4 bits) - Individual drive busy status

#### Data Rate Select Register (DSR)
- **Data Rate** selection (2 bits)
  - 00: 500 kb/s (MFM), 250 kb/s (FM)
  - 01: 300 kb/s (MFM), 150 kb/s (FM)
  - 10: 250 kb/s (MFM), 125 kb/s (FM)
  - 11: 1 Mb/s (MFM)
- **Software Reset**
- **Low Power Mode** enable
- **Precompensation** select

#### Configuration Control Register (CCR)
- **Data Rate** selection (alternate to DSR)
- Same encoding as DSR data rate bits

#### FIFO Register
- **Bidirectional** data transfer register
- Command phase: Write commands
- Execution phase: Read/write data
- Result phase: Read status

---

## Command Set

The PC8477B implements a comprehensive command set compatible with the DP8473, µPD765, and 82077AA.

### Command Categories

#### 1. Read/Write Commands
- **Read Data** - Read sectors from disk
- **Write Data** - Write sectors to disk
- **Read Deleted Data** - Read deleted data sectors
- **Write Deleted Data** - Write deleted data sectors
- **Read Track** - Read entire track
- **Verify** - Verify data without transfer

#### 2. Control Commands
- **Recalibrate** - Move head to track 0
- **Seek** - Move head to specific track
- **Relative Seek** - Step relative to current position
- **Sense Interrupt Status** - Get interrupt cause
- **Sense Drive Status** - Get drive status

#### 3. Format Commands
- **Format Track** - Format a track
- **Read ID** - Read sector ID from track

#### 4. Configuration Commands
- **Specify** - Set timing parameters
  - Step Rate Time (SRT)
  - Head Load Time (HLT)
  - Head Unload Time (HUT)
  - Non-DMA mode enable
- **Configure** - Set FIFO and other parameters
  - FIFO threshold
  - Implied seeks
  - FIFO disable
  - Drive polling disable
- **Mode** - Set operational parameters
  - DENSEL pin configuration
  - Data separator diagnostic modes
- **Lock** - Lock/unlock configuration
- **Perpendicular Mode** - Configure perpendicular recording

#### 5. Diagnostic Commands
- **Dumpreg** - Read internal registers
- **Version** - Read controller version
- **NSC** - National Semiconductor specific command
- **Invalid** - Tests invalid command handling

#### 6. Scan Commands
- **Scan Equal** - Compare sectors to pattern
- **Scan Low or Equal** - Find sectors ≤ pattern
- **Scan High or Equal** - Find sectors ≥ pattern

### Command Phases

All commands follow a three-phase protocol:

1. **Command Phase**
   - CPU writes command bytes to FIFO
   - MSR.RQM indicates ready for next byte
   - MSR.DIO = 0 (CPU → FDC)

2. **Execution Phase**
   - Controller executes command
   - Data transfer occurs (if applicable)
   - DMA or Non-DMA mode
   - MSR.CB = 1 (Command Busy)

3. **Result Phase**
   - CPU reads result bytes from FIFO
   - Status registers contain results
   - MSR.DIO = 1 (FDC → CPU)

---

## Functional Description

### Controller Phases

The PC8477B operates in several distinct phases:

#### Idle Phase
- No command in progress
- Ready to accept new command
- MSR.RQM = 1, MSR.CB = 0

#### Command Phase
- Receiving command bytes from CPU
- MSR.RQM = 1 when ready for next byte
- MSR.DIO = 0

#### Execution Phase
- Executing the command
- May include data transfer
- MSR.CB = 1

#### Result Phase
- Returning status/result bytes
- MSR.RQM = 1 when data available
- MSR.DIO = 1

#### Drive Polling Phase (optional)
- Automatically checks drive status
- Can be disabled via Configure command

---

## Data Separator

### High-Performance Analog Data Separator

The PC8477B includes an integrated analog data separator with:

- **Phase-Locked Loop (PLL)** for clock recovery
- **No external components required** (filter capacitors eliminated)
- **Improved window margin performance** vs. DP8473
- **Compatible with strict floppy/tape requirements**

### Features

- **Automatic data rate tracking**
- **Dynamic window margin adjustment**
- **Handles media variations**
- **Supports ±3% ISV (Instantaneous Speed Variation)**
- **Works with all standard floppy formats**

### Window Margin Performance

The PC8477B provides excellent dynamic window margin performance:

- **Typical window margin:** > 30% at all data rates
- **With ±3% ISV:** Still maintains adequate margin
- **Automatic adaptation** to media quality
- **No calibration required**

### Removed External Components

Unlike older controllers:
- **HIFIL pin** - No longer requires external capacitor
- **LOFIL pin** - No longer requires external capacitor
- **PLL0/PLL1 pins** - Internal PLL, no external components

The PQFP package eliminates these pins entirely (converted to ground).

---

## Write Precompensation

### Purpose

Write precompensation compensates for bit-shift caused by magnetic interaction between adjacent flux transitions on the disk.

### Default Precompensation Values

| Data Rate | Default Precompensation |
|-----------|-------------------------|
| 250 kb/s | 125 ns |
| 300 kb/s | 125 ns |
| 500 kb/s | 125 ns |
| 1 Mb/s | 41.67 ns |

### Programmable Precompensation

Via **Digital Output Register (DOR)** and **Data Rate Select Register (DSR)**:

- **Precompensation can be disabled** (0 ns)
- **Programmable values:** 0, 41.67, 83.33, 125, 166.67, 208.33, 250 ns
- **Automatically selected** based on data rate
- **Can be overridden** by software

### Operation

Precompensation shifts write data bits:
- **Early** for trailing bits of closely spaced transitions
- **Late** for leading bits of closely spaced transitions
- **Amount** depends on data rate and track position

---

## Perpendicular Recording Mode

### Extended Density (ED) Support

The PC8477B supports **Perpendicular Recording Mode** for:
- **Extended Density (ED)** floppy drives
- **2.88 MB formatted capacity** (4 MB raw)
- **1 Mb/s data rate**
- **New high-density media**

### Perpendicular vs. Longitudinal Recording

#### Longitudinal Recording (Standard)
- Flux transitions parallel to disk surface
- Standard HD (1.44 MB) and DD (720 KB) media

#### Perpendicular Recording (ED)
- Flux transitions perpendicular to disk surface
- **Higher density** possible
- Requires special drive with:
  - **R/W head** - Main recording head
  - **Pre-erase head** - Prepares media

### Perpendicular Mode Command

The **Perpendicular Mode Command** configures:
- **Enable/disable** perpendicular mode
- **WGATE** signal behavior
- **GAP** signal control
- Drive-specific perpendicular format

---

## FIFO Operation

### 16-Byte FIFO Buffer

The PC8477B includes a **16-byte FIFO** for data buffering:

#### Benefits
- **Reduces CPU overhead** at high data rates
- **Improves multi-tasking** performance
- **Handles bus latency** better
- **Reduces lost data** errors

#### Modes

**Burst Mode**
- FIFO fills/empties in bursts
- DRQ asserted when threshold reached
- Optimized for DMA block transfers

**Non-Burst Mode**
- DRQ asserted for each byte
- Compatible with standard DMA

### Programmable Threshold

Via **Configure Command**:
- Set FIFO threshold (1-16 bytes)
- When threshold reached, DRQ asserted
- Balance between latency and overhead

### Default State

- **FIFO disabled by default** for backward compatibility
- Must be enabled via **Configure Command**
- Once enabled, affects all data transfers

---

## DMA and Interrupt Modes

### DMA Mode (Default)

#### Operation
1. Command issued to controller
2. Controller requests DMA via **DRQ**
3. DMA controller asserts **DACK**
4. Data transferred via **D0-D7**
5. **TC** signal ends transfer

#### Features
- **Standard PC DMA** compatible
- **FIFO support** for improved performance
- **Burst and Non-Burst** modes

### Non-DMA Mode (Interrupt Mode)

#### Operation
1. Command issued with Non-DMA bit set
2. Controller generates **INT** for each byte
3. CPU reads/writes via **FIFO** register
4. Continue until command complete

#### Advantages
- **No DMA controller required**
- **Software controlled** transfer
- Useful for **embedded systems**

### Software Polling Mode

- CPU polls **MSR.RQM** and **MSR.DIO**
- No interrupts, no DMA
- **Lowest overhead** but highest CPU usage

---

## Power Management

### Low Power Modes

The PC8477B includes sophisticated power management:

#### Automatic Power Down
- **Transparent to software**
- Controller automatically enters low power when idle
- **Wakes up** on register access
- **No special software required**

#### Manual Power Down
- Software controlled via **DSR register**
- **Deeper power savings**
- Requires software initialization on wake-up

### Power Down Conditions

Automatic power down occurs when:
- No command in progress
- No motor running
- Timeout period expired

### Benefits

- **Reduces system power** consumption
- **Extends battery life** in portables
- **Reduces heat** generation
- **No performance penalty** with automatic mode

---

## Electrical Characteristics

### Absolute Maximum Ratings

| Parameter | Min | Max | Unit |
|-----------|-----|-----|------|
| Supply Voltage (VCC) | -0.3 | +7.0 | V |
| Input Voltage | -0.3 | VCC+0.3 | V |
| Storage Temperature | -65 | +150 | °C |

### DC Characteristics

**Conditions:** VCC = 5V ±5%, TA = 0°C to 70°C

| Parameter | Symbol | Min | Typ | Max | Unit |
|-----------|--------|-----|-----|-----|------|
| Input HIGH Voltage | VIH | 2.0 | - | VCC | V |
| Input LOW Voltage | VIL | 0 | - | 0.8 | V |
| Output HIGH Voltage | VOH | 2.4 | - | - | V |
| Output LOW Voltage | VOL | - | - | 0.4 | V |
| Input Leakage | IIL | - | - | ±10 | µA |
| Supply Current (Active) | ICC | - | 50 | 80 | mA |
| Supply Current (Power Down) | ICC(PD) | - | 5 | 15 | mA |

### Output Drive Characteristics

#### Standard Outputs (Data Bus, Control)
- **12 mA sink** capability
- **4 mA source** capability
- Direct drive to system bus

#### Disk Interface Outputs
- **48 mA sink** capability (totem-pole)
- Drives CMOS inputs directly
- Drives 150Ω terminated lines

### Clock Specifications

| Parameter | Min | Typ | Max | Unit |
|-----------|-----|-----|-----|------|
| Crystal Frequency | 23.5 | 24.0 | 24.5 | MHz |
| External Clock Frequency | 23.5 | 24.0 | 24.5 | MHz |
| External Clock Duty Cycle | 40 | 50 | 60 | % |

---

## Design Considerations

### Critical Design Requirements

#### 1. Crystal Circuit

**XTAL1/CLK (pin 33/7)** and **XTAL2 (pin 34/8)**:
- **24 MHz parallel-resonant crystal** required
- **Load capacitors:** 15-30 pF each to ground
- **Series resistor:** 1 MΩ (optional, for oscillation control)
- **Alternative:** External 24 MHz TTL/CMOS clock on XTAL1 (leave XTAL2 open)

#### 2. Power Supply Decoupling

With multiple VCC and GND pins, proper decoupling is essential:
- **100 nF ceramic capacitor** at each VCC pin (close to IC)
- **10 µF electrolytic** near device
- **Separate analog supply** decoupling (AVCC, GNDA)
  - 100 nF ceramic at AVCC pin
  - Star-ground or separate analog ground plane

#### 3. Mode Configuration (IDENT and MFM)

**Critical:** These pins are sampled only during RESET:
- **Must be stable** before RESET release
- **Use pull-up/pull-down resistors** (10 kΩ)
- Cannot be changed without resetting controller

| Application | IDENT | MFM | Mode |
|-------------|-------|-----|------|
| PC-AT/ISA | HIGH | HIGH | PC-AT |
| PS/2 Models 50/60/80 | LOW | HIGH | PS/2 |
| PS/2 Model 30 | LOW | LOW | Model 30 |

#### 4. INVERT Pin Configuration

**INVERT (pin 35/9)** controls disk interface polarity:

**LOW (Ground) - Standard Configuration:**
- Internal buffers and Schmitt receivers enabled
- Disk interface signals active LOW
- **Direct connection to floppy drives**
- Most common configuration

**HIGH (VCC) - Inverted Configuration:**
- Internal buffers disabled
- External receivers and buffers required
- Disk interface signals active HIGH
- For custom interface designs

**Recommendation:** Tie LOW for standard floppy drives.

#### 5. Unused Inputs

Proper handling of unused inputs:
- **DRV2** - Pull HIGH if second drive not installed
- **DSKCHG** - Pull HIGH if not used
- **TC** - Pull to inactive level (HIGH for PC-AT, LOW for PS/2)

#### 6. Data Bus Interface

The **D0-D7** bidirectional data bus:
- **12 mA drive** capability
- Can drive system bus directly
- **Series termination** (22-33 Ω) recommended for long traces
- Ensure no bus contention

#### 7. Disk Interface Signals

All disk outputs (DR0-3, MTR0-3, STEP, DIR, HDSEL, WGATE, WDATA, DENSEL):
- **48 mA totem-pole** drivers
- Drive CMOS inputs directly
- Can drive 150 Ω terminated lines
- **Keep traces short** to reduce EMI

#### 8. Read Data Input

**RDATA (pin 41/13)** requirements:
- **AC-coupled** from drive (100 nF series cap)
- **Termination resistor** if needed (typically 1 kΩ to VCC)
- Signal should be **centered around VCC/2**
- Amplitude: 150 mV to 1V peak-to-peak

#### 9. Reset Circuit

**RESET (pin 32/6)** considerations:
- **Active HIGH** reset input
- **Schmitt trigger** input (no pull-up needed)
- Must be asserted for **minimum 10 ms** at power-on
- Recommended: Use dedicated reset IC
- Can be driven from system reset or RC network

### Typical Application Circuit

```
                            +5V
                             │
                             ├─── VCC (multiple pins)
                             │    (0.1µF each + 10µF)
                             │
        24 MHz           ┌───┴────┐
        Crystal ─────────┤ XTAL1  │
          │   15-30pF    │        │
          └────┴─────────┤ XTAL2  │
                     GND │        │
                         │        │
                         │PC8477B │
   CPU ──────────────────┤        │
   (8-bit ISA bus)       │ D0-D7  │
   A0-A2, CS, RD, WR     │ A0-A2  │
                         │        │
   DMA Controller ───────┤ DRQ    │
   DRQ/DACK/TC          │ DACK   │
                         │ TC     │
                         │        │
   10kΩ    +5V          │ IDENT  ├─── To GND or VCC (mode)
     │      │           │ MFM    ├─── To GND or VCC (mode)
     └──────┤           │ INVERT ├─── To GND (standard)
            │           │        │
   Floppy Drives ────────┤        │
   (4 drives possible)   │ DR0-3  │
   Data, Control        │ MTR0-3 │
                         │ STEP   │
   RDATA ─────||────────┤ DIR    │
         100nF           │ HDSEL  ├─── To Drives
                         │ WDATA  │
   TRK0, INDEX, WP ─────┤ WGATE  │
   DSKCHG              │ DENSEL │
                         │        │
   Reset Circuit ────────┤ RESET  │
                      ───┤ GND    │
                     GND └────────┘
```

---

## PC-AT System Integration

### Typical PC-AT Floppy Subsystem

The PC8477B provides a complete solution requiring:

1. **PC8477B controller**
2. **24 MHz crystal** and load caps
3. **Address decode** logic (generates CS)
4. **Resistor networks** for pull-ups/termination
5. **Floppy cable** and connectors

### I/O Address Mapping (PC-AT)

Standard PC floppy controller addresses:

| Address | Register | Access |
|---------|----------|--------|
| 3F0h | SRA | Read |
| 3F1h | SRB | Read |
| 3F2h | DOR | Write |
| 3F3h | TDR | Write |
| 3F4h | MSR | Read |
| 3F4h | DSR | Write |
| 3F5h | FIFO | Read/Write |
| 3F7h | DIR | Read |
| 3F7h | CCR | Write |

### DMA Channel

- **DMA Channel 2** - Standard PC-AT assignment
- 8237A DMA controller compatibility
- Programmed for single-byte transfers (normally)
- FIFO can enable burst transfers

### Interrupt Request

- **IRQ 6** - Standard PC-AT assignment
- Edge-triggered interrupt
- Must be acknowledged by reading status

### Initialization Sequence

1. **Hardware reset** (RESET pin)
2. **Configure mode** (IDENT/MFM pins sampled)
3. **Software reset** (via DOR or DSR)
4. **Issue Specify command** (timing parameters)
5. **Issue Configure command** (FIFO, polling)
6. **Issue Mode command** (DENSEL configuration)
7. **Recalibrate drives**
8. **Ready for operation**

---

## Applications

### Primary Applications

#### PC-Compatible Systems
- **ISA bus PCs** (PC-AT architecture)
- **EISA systems**
- **Industrial PCs**
- **Embedded PC/104**

#### PS/2 Systems
- **IBM PS/2 Models 50/60/80**
- **PS/2 Model 30**
- PS/2-compatible systems

#### General Purpose
- **Data acquisition systems** with floppy storage
- **Industrial controllers** with floppy backup
- **Medical equipment** with floppy I/O
- **Test equipment** with floppy data logging

### Floppy Drive Support

#### Standard Drives
- **5.25" drives:**
  - 360 KB (DD) @ 300 kb/s
  - 1.2 MB (HD) @ 500 kb/s
- **3.5" drives:**
  - 720 KB (DD) @ 250 kb/s
  - 1.44 MB (HD) @ 500 kb/s
  - 2.88 MB (ED) @ 1 Mb/s

#### Tape Drives
- **Floppy tape** backup drives
- **QIC interface** tape drives
- Up to **1 Mb/s** data rate
- Uses same interface as floppy

### Benefits for System Designers

1. **Reduced component count** - Integrated data separator, no external filters
2. **Lower cost** - Single chip solution
3. **Higher reliability** - Fewer components, no adjustments
4. **Better performance** - FIFO, higher data rates
5. **Easier design** - Pin-compatible with 82077AA
6. **Future proof** - Supports ED media (2.88 MB)

---

## Enhanced Features vs. 82077AA

### PC8477B Advantages

| Feature | PC8477B | Intel 82077AA |
|---------|---------|---------------|
| **FIFO Size** | 16 bytes | 16 bytes |
| **Data Separator** | Integrated, no external parts | Integrated |
| **Write Precomp** | Programmable 0-250ns | Fixed/limited |
| **Power Management** | Auto + manual modes | Limited |
| **Perpendicular Mode** | Full support | Full support |
| **Package Options** | PLCC-68, PQFP-60 | PLCC-68, PQFP-44 |
| **Manufacturer** | National Semiconductor | Intel |

### Compatibility Notes

- **Pin compatible** with 82077AA (68-pin PLCC)
- **Software compatible** - Same command set
- **Drop-in replacement** in most applications
- May require BIOS update for enhanced features

---

## Troubleshooting Guide

### Common Issues

#### No Drive Detection
1. Check **RESET** signal - Must be asserted at power-on
2. Verify **IDENT/MFM** pins - Correct mode selected?
3. Check **DOR register** - Motors and drive selects enabled?
4. Verify **power supplies** - VCC, AVCC at 5V?
5. Check **crystal oscillator** - 24 MHz present on XTAL1/XTAL2?

#### Read/Write Errors
1. Check **data separator** - RDATA signal quality?
2. Verify **write precompensation** - Correct for data rate?
3. Check **data rate** - Match media type (DSR/CCR)?
4. Verify **DENSEL** output - Correct density signaled?
5. Test **cable** - Twisted pair cable, proper termination?

#### DMA Transfer Problems
1. Verify **DACK** signal - DMA acknowledge working?
2. Check **TC** signal - Polarity correct for mode?
3. Test **DRQ** output - Request being generated?
4. Verify **DOR bit D3** - DMA enabled (PC-AT mode)?
5. Check **FIFO configuration** - Threshold reasonable?

#### Intermittent Operation
1. Check **power supply ripple** - Clean 5V?
2. Verify **decoupling** - Caps at all VCC pins?
3. Check **ground connections** - GNDA separate?
4. Test **crystal circuit** - Stable oscillation?
5. Verify **thermal issues** - Adequate cooling?

#### Can't Enter Low Power Mode
1. Check **DSR register** - Low power bit set?
2. Verify **all motors off** - MTR0-3 inactive?
3. Ensure **no command active** - Controller idle?
4. Check **timeout** - Waited long enough?

---

## Command Summary Reference

### Command Codes

| Command | Code | Parameters | Result Bytes | Description |
|---------|------|------------|--------------|-------------|
| **Read Data** | 06h/66h | 8 | 7 | Read sectors from disk |
| **Write Data** | 05h/45h | 8 | 7 | Write sectors to disk |
| **Read Deleted Data** | 0Ch/4Ch | 8 | 7 | Read deleted sectors |
| **Write Deleted Data** | 09h/49h | 8 | 7 | Write deleted sectors |
| **Read Track** | 02h/42h | 8 | 7 | Read entire track |
| **Verify** | 16h/56h | 8 | 7 | Verify sectors |
| **Format Track** | 0Dh/4Dh | 5 | 7 | Format a track |
| **Read ID** | 0Ah/4Ah | 1 | 7 | Read sector ID |
| **Scan Equal** | 11h/51h | 8 | 7 | Scan for equal data |
| **Scan Low/Equal** | 19h/59h | 8 | 7 | Scan for ≤ data |
| **Scan High/Equal** | 1Dh/5Dh | 8 | 7 | Scan for ≥ data |
| **Recalibrate** | 07h | 1 | 0 | Move to track 0 |
| **Seek** | 0Fh | 2 | 0 | Seek to track |
| **Relative Seek** | 8Fh | 2 | 0 | Relative seek |
| **Sense Int Status** | 08h | 0 | 2 | Get interrupt status |
| **Sense Drive Status** | 04h | 1 | 1 | Get drive status |
| **Specify** | 03h | 2 | 0 | Set timing parameters |
| **Configure** | 13h | 3 | 0 | Configure FIFO/features |
| **Mode** | 01h | 4 | 0 | Set mode parameters |
| **Lock** | 14h/94h | 0 | 1 | Lock/unlock config |
| **Dumpreg** | 0Eh | 0 | 10 | Dump internal registers |
| **Version** | 10h | 0 | 1 | Get version ID |
| **Perpendicular Mode** | 12h | 1 | 0 | Configure perp. mode |
| **NSC** | 18h | Variable | Variable | NSC specific command |

**Note:** Commands with two codes support MT (Multi-Track) and/or SK (Skip) flag variations.

---

## Revision History

| Version | Date | Description |
|---------|------|-------------|
| 1.0 | 2025-10-19 | Initial comprehensive documentation based on NS datasheet |

---

## References

### Primary Documentation
1. **PC8477B (SuperFDC™) Product Specification** - National Semiconductor, August 1993 (54 pages)

### Related Specifications
- **Intel 82077AA** - Compatible floppy controller
- **NEC µPD765** - Industry-standard FDC
- **National DP8473** - Predecessor controller

### Application Notes
- PC-AT floppy subsystem design
- PS/2 floppy interface
- FIFO configuration and optimization
- Data separator operation

---

## Notes

This document was compiled from:
- Official National Semiconductor PC8477B Product Specification (August 1993)
- Pin descriptions for both PLCC-68 and PQFP-60 packages
- Technical analysis of features and operation

The PC8477B is a **legacy component** but may still be available through:
- Specialty distributors
- Surplus electronics suppliers
- NOS (New Old Stock) sources

Modern applications may consider:
- USB floppy controller ICs
- FPGA-based floppy emulators
- Software-defined solutions

The PC8477B remains important for:
- **Maintaining legacy PC systems**
- **Industrial equipment** with floppy interfaces
- **Data recovery** from old media
- **Retro computing** projects
- **Historical preservation**

---

**Document prepared:** October 19, 2025  
**Based on:** National Semiconductor PC8477B official documentation, August 1993

---

*End of Document*
