# Microchip ATmega328P Microcontroller
## Comprehensive Technical Documentation

---

## Document Information

**Data Source**: Official Microchip product page and available documentation

**Product Page**: https://www.microchip.com/en-us/product/atmega328p

**Official Datasheets**:
- ATmega48A/PA/88A/PA/168A/PA/328/P Data Sheet (DS40002061B)
  - Download: https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/DataSheets/ATmega48A-PA-88A-PA-168A-PA-328-P-DS-DS40002061B.pdf
- ATmega328P Automotive - Complete Datasheet (Atmel-7810)
  - Download: https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/DataSheets/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf

**Status**: Not Recommended for new designs (legacy product, still widely available)

**Last Updated**: Based on Microchip website information (October 2025)

---

## Overview

The **Microchip ATmega328P** is a popular 8-bit AVR RISC-based microcontroller. Despite being marked as "not recommended for new designs" by Microchip, it remains widely used in embedded systems development due to its simplicity, low cost, and extensive documentation.

**Key Highlights:**
- **AVR 8-bit RISC CPU** running up to 20 MHz
- **32 KB Flash ROM** for program storage
- **2 KB SRAM** for data memory
- **1 KB EEPROM** for non-volatile data storage
- **Wide voltage range**: 1.8V to 5.5V
- **Operating temperature**: -40°C to +85°C (industrial), +105°C (extended)
- **23 I/O pins** (28-pin DIP) or 26 I/O pins (32-pin packages)
- **Rich peripherals**: 3× Timers, USART, SPI, I²C, 6-ch 10-bit ADC, Analog Comparator
- **ISP programmable** via standard 6-pin header

---

## Product Family

### ATmega328P Variants

| Part Number | Package | Pins | I/O Pins | Special Features |
|-------------|---------|------|----------|------------------|
| **ATmega328P-PU** | PDIP | 28 | 23 | Through-hole, prototyping |
| **ATmega328P-AU** | TQFP | 32 | 26 | SMD, extra 3 I/O pins |
| **ATmega328P-MU** | VQFN | 32 | 26 | Ultra-compact SMD |
| **ATmega328P-AUR** | TQFP (tape&reel) | 32 | 26 | Production volumes |
| **ATmega328P-MNR** | VQFN (tape&reel) | 28 | 23 | Compact production |

**Package Types:**
- **PDIP-28**: Through-hole, easy prototyping, breadboard friendly
- **TQFP-32**: 0.8mm pitch SMD, professional PCBs
- **VQFN-32/28**: Compact leadless package, better thermal performance

---

## Technical Specifications

### Core Specifications

| Parameter | Specification |
|-----------|---------------|
| **CPU Core** | AVR 8-bit RISC architecture |
| **Performance** | 20 MIPS @ 20 MHz (1 MIPS per MHz) |
| **Maximum Frequency** | 20 MHz |
| **Operating Voltage** | 1.8V to 5.5V |
| **Operating Temperature** | -40°C to +85°C (Industrial) |
| **Speed Grades** | 8 MHz @ 2.7-5.5V, 16 MHz @ 4.5-5.5V, 20 MHz @ 4.5-5.5V |
| **Power Consumption** | Low power with multiple sleep modes |

### Memory

| Type | Size | Description |
|------|------|-------------|
| **Flash Memory** | 32 KB | Program storage, 10,000 write/erase cycles |
| **SRAM** | 2 KB | Data memory (volatile) |
| **EEPROM** | 1 KB | Non-volatile data storage, 100,000 write/erase cycles |

**Memory Map:**
- Flash: 0x0000 - 0x7FFF (32K words, 16-bit)
- SRAM: 0x0100 - 0x08FF (2048 bytes)
- EEPROM: 0x000 - 0x3FF (1024 bytes)

### Clock Options

#### Internal Oscillators
- **8 MHz RC Oscillator** - Factory calibrated, ±10% accuracy
- **128 kHz Internal Oscillator** - Low-power watchdog timer

#### External Clock Options
- **External Crystal/Resonator**: Up to 20 MHz
- **External Clock Input**: Direct clock input
- **Low Frequency Crystal**: 32.768 kHz for RTC applications

**Clock Prescaler**: Configurable divide-by-1 to divide-by-256

---

## Block Diagram

```
                    ┌─────────────────────────────────────────┐
                    │         ATmega328P MCU                  │
                    │                                         │
  VCC ──────────────┤ Power Supply                            │
  GND ──────────────┤ Ground                                  │
  AVCC ─────────────┤ Analog Power                            │
  AREF ─────────────┤ ADC Reference                           │
                    │                                         │
  XTAL1 ────────────┤                   ┌──────────────────┐  │
  XTAL2 ────────────┤ Clock Control ────┤  AVR 8-bit RISC  │  │
                    │ - Internal 8 MHz  │  up to 20 MHz    │  │
                    │ - External XTAL   └──────────────────┘  │
                    │                            │            │
                    │    ┌───────────────────────┼──────────┐ │
                    │    │   Memory System       │          │ │
                    │    │  - 32 KB Flash        │          │ │
                    │    │  - 2 KB SRAM          │          │ │
                    │    │  - 1 KB EEPROM        │          │ │
                    │    └───────────────────────┘          │ │
                    │                                         │
                    │    ┌─────────────────────────────────┐ │
  PB0-PB7 ──────────┤────┤ GPIO Port B (8 pins)            │ │
  PC0-PC6 ──────────┤────┤ GPIO Port C (7 pins)            │ │
  PD0-PD7 ──────────┤────┤ GPIO Port D (8 pins)            │ │
                    │    └─────────────────────────────────┘ │
                    │                                         │
                    │    ┌─────────────────────────────────┐ │
                    │    │  Timers                         │ │
                    │    │  - Timer0 (8-bit, 2 PWM)        │ │
                    │    │  - Timer1 (16-bit, 2 PWM)       │ │
                    │    │  - Timer2 (8-bit, 2 PWM, RTC)   │ │
                    │    │  Total: 6 PWM channels          │ │
                    │    └─────────────────────────────────┘ │
                    │                                         │
                    │    ┌─────────────────────────────────┐ │
  RXD/TXD ──────────┤────┤ USART (up to 2 Mbps)            │ │
                    │    └─────────────────────────────────┘ │
                    │                                         │
                    │    ┌─────────────────────────────────┐ │
  MOSI/MISO/SCK/SS ─┤────┤ SPI (up to f/2 MHz)             │ │
                    │    └─────────────────────────────────┘ │
                    │                                         │
                    │    ┌─────────────────────────────────┐ │
  SDA/SCL ──────────┤────┤ TWI/I²C (up to 400 kHz)         │ │
                    │    └─────────────────────────────────┘ │
                    │                                         │
                    │    ┌─────────────────────────────────┐ │
  ADC0-ADC5 ────────┤────┤ 10-bit ADC (6 channels)         │ │
  ADC6-ADC7 ────────┤────┤ ADC6/7 (32-pin only)            │ │
                    │    │ Up to 15 kSPS                   │ │
                    │    └─────────────────────────────────┘ │
                    │                                         │
                    │    ┌─────────────────────────────────┐ │
                    │    │ Other Peripherals               │ │
                    │    │ - Watchdog Timer (WDT)          │ │
                    │    │ - Analog Comparator             │ │
                    │    │ - Interrupt Controller (26 int) │ │
                    │    │ - Power Management              │ │
                    │    │ - Brown-out Detection           │ │
                    │    └─────────────────────────────────┘ │
                    │                                         │
  RESET ────────────┤ Reset Input (active low)                │
                    │                                         │
                    └─────────────────────────────────────────┘
```

---

## Pinout

### PDIP-28 Package (DIP28)

**Most common through-hole package for prototyping**

```
          ATmega328P (PDIP-28)
          Top View (Notch at top)
          
  PC6   │ 1  ┌─┐          28 │ PC5
  PD0   │ 2               27 │ PC4
  PD1   │ 3               26 │ PC3
  PD2   │ 4               25 │ PC2
  PD3   │ 5               24 │ PC1
  PD4   │ 6               23 │ PC0
  VCC   │ 7               22 │ GND
  GND   │ 8               21 │ AREF
  PB6   │ 9               20 │ AVCC
  PB7   │10               19 │ PB5
  PD5   │11               18 │ PB4
  PD6   │12               17 │ PB3
  PD7   │13               16 │ PB2
  PB0   │14               15 │ PB1
        
  Package: PDIP-28 (Dual In-line Package)
  Pin Pitch: 2.54mm (100 mil standard)
  Width: 7.62mm (0.3")
```

### Complete Pin Table (PDIP-28)

**⚠️ Note: Complete pinout will be added after datasheet extraction**

| Pin | Port | Primary Function | Alternate Functions |
|-----|------|------------------|---------------------|
| 1   | PC6  | RESET/PCINT14 | Reset (with pull-up) |
| 2   | PD0  | RXD | PCINT16, Digital I/O |
| 3   | PD1  | TXD | PCINT17, Digital I/O |
| 4   | PD2  | INT0 | PCINT18, Digital I/O |
| 5   | PD3  | INT1, OC2B | PCINT19, PWM, Digital I/O |
| 6   | PD4  | T0, XCK | PCINT20, Digital I/O |
| 7   | VCC  | Power Supply | +1.8V to +5.5V |
| 8   | GND  | Ground | System ground |
| 9   | PB6  | XTAL1 | PCINT6, TOSC1, Crystal/Clock input |
| 10  | PB7  | XTAL2 | PCINT7, TOSC2, Crystal output |
| 11  | PD5  | OC0B, T1 | PCINT21, PWM, Digital I/O |
| 12  | PD6  | OC0A, AIN0 | PCINT22, PWM, Digital I/O |
| 13  | PD7  | AIN1 | PCINT23, Digital I/O |
| 14  | PB0  | ICP1, CLKO | PCINT0, Digital I/O |
| 15  | PB1  | OC1A | PCINT1, PWM, Digital I/O |
| 16  | PB2  | SS, OC1B | PCINT2, PWM, SPI SS, Digital I/O |
| 17  | PB3  | MOSI, OC2A | PCINT3, PWM, SPI MOSI, Digital I/O |
| 18  | PB4  | MISO | PCINT4, SPI MISO, Digital I/O |
| 19  | PB5  | SCK | PCINT5, SPI SCK, Digital I/O |
| 20  | AVCC | ADC Power | Analog supply voltage |
| 21  | AREF | ADC Reference | External analog reference |
| 22  | GND  | Ground | Analog ground |
| 23  | PC0  | ADC0 | PCINT8, Analog input 0 |
| 24  | PC1  | ADC1 | PCINT9, Analog input 1 |
| 25  | PC2  | ADC2 | PCINT10, Analog input 2 |
| 26  | PC3  | ADC3 | PCINT11, Analog input 3 |
| 27  | PC4  | ADC4, SDA | PCINT12, I²C SDA, Analog input 4 |
| 28  | PC5  | ADC5, SCL | PCINT13, I²C SCL, Analog input 5 |

**Notes:**
- All I/O pins can be configured as input or output with optional internal pull-up
- Maximum current per I/O pin: 40 mA (DC current)
- Maximum total current for all I/O: 200 mA
- PCINT: Pin Change Interrupt capable
- PWM: Pulse Width Modulation output available

---

## Peripherals

### Timers/Counters

#### Timer0 (8-bit)
- **Resolution**: 8-bit
- **PWM Channels**: 2 (OC0A on PD6, OC0B on PD5)
- **Modes**: Normal, CTC, Fast PWM, Phase Correct PWM
- **Prescaler**: 1, 8, 64, 256, 1024

#### Timer1 (16-bit)
- **Resolution**: 16-bit
- **PWM Channels**: 2 (OC1A on PB1, OC1B on PB2)
- **Modes**: Normal, CTC, Fast PWM, Phase Correct PWM, Phase & Frequency Correct PWM
- **Input Capture**: ICP1 on PB0
- **Prescaler**: 1, 8, 64, 256, 1024

#### Timer2 (8-bit with RTC support)
- **Resolution**: 8-bit
- **PWM Channels**: 2 (OC2A on PB3, OC2B on PD3)
- **Modes**: Normal, CTC, Fast PWM, Phase Correct PWM
- **Asynchronous Operation**: Can run from external 32.768 kHz crystal
- **Prescaler**: 1, 8, 32, 64, 128, 256, 1024

**Total PWM Outputs**: 6 channels

---

### USART (Universal Synchronous/Asynchronous Receiver/Transmitter)

**Pins**: 
- RXD: PD0 (Pin 2)
- TXD: PD1 (Pin 3)

**Baud Rates**: Up to 2 Mbps (at maximum system clock)

**Modes**:
- Asynchronous UART
- Synchronous USART
- Master SPI mode

**Features**:
- Full duplex operation
- Hardware flow control (RTS/CTS)
- Fractional baud rate generator
- Parity: Even, Odd, None
- Stop bits: 1 or 2
- Data bits: 5, 6, 7, 8, or 9
- Multi-processor communication mode

---

### SPI (Serial Peripheral Interface)

**Pins**:
- MOSI: PB3 (Pin 17)
- MISO: PB4 (Pin 18)
- SCK: PB5 (Pin 19)
- SS: PB2 (Pin 16)

**Speed**: Up to f_OSC/2 (10 MHz at 20 MHz system clock)

**Modes**: Master or Slave

**Data Order**: MSB first or LSB first

**SPI Modes**: All 4 modes (CPOL, CPHA configurable)

**Applications**: SD cards, displays, sensors, memory chips

---

### TWI/I²C (Two-Wire Interface)

**Pins**:
- SDA: PC4 (Pin 27)
- SCL: PC5 (Pin 28)

**Speed**:
- Standard mode: Up to 100 kHz
- Fast mode: Up to 400 kHz

**Configuration**: Master or Slave mode

**Features**:
- 7-bit and 10-bit addressing
- Multi-master capability
- Slave address recognition
- General call support
- Bus arbitration

**Note**: Requires external pull-up resistors (typically 4.7kΩ)

---

### ADC (Analog-to-Digital Converter)

**Resolution**: 10-bit (0-1023)

**Channels**:
- PDIP-28: 6 channels (ADC0-ADC5 on PC0-PC5)
- TQFP-32/VQFN-32: 8 channels (adds ADC6-ADC7)

**Conversion Speed**: 15 kSPS @ maximum resolution

**Reference Options**:
- External AREF pin
- AVCC with external capacitor
- Internal 1.1V reference

**Features**:
- Single-ended input
- Free-running or single conversion mode
- Interrupt on conversion complete
- Auto-trigger from various sources
- Differential input with gain (on some channels)

---

### Analog Comparator

**Inputs**:
- Positive: AIN0 (PD6, Pin 12)
- Negative: AIN1 (PD7, Pin 13) or ADC channels

**Features**:
- Interrupt on rising, falling, or toggle
- Input capture trigger for Timer1
- Can use internal bandgap reference

---

### Watchdog Timer (WDT)

**Function**: Resets MCU if software hangs

**Timeout Periods**: 16 ms to 8 seconds (configurable)

**Modes**:
- Reset mode (system reset on timeout)
- Interrupt mode (interrupt on timeout)
- Interrupt and reset mode

**Clock Source**: Separate 128 kHz oscillator

---

## Electrical Characteristics

**⚠️ Note: Detailed specifications will be added after datasheet extraction**

### Absolute Maximum Ratings

| Parameter | Min | Max | Unit |
|-----------|-----|-----|------|
| Operating Temperature | -40 | +85 | °C |
| Storage Temperature | -65 | +150 | °C |
| Voltage on VCC to GND | -0.5 | +6.0 | V |
| Voltage on any pin to GND | -0.5 | VCC+0.5 | V |
| Maximum DC Current per I/O | - | 40 | mA |
| Maximum DC Current VCC and GND | - | 200 | mA |

### DC Characteristics (Typical values, VCC=5V, T=25°C)

| Parameter | Symbol | Min | Typ | Max | Unit | Conditions |
|-----------|--------|-----|-----|-----|------|------------|
| Supply Voltage | VCC | 1.8 | - | 5.5 | V | |
| Supply Current (Active) | ICC | - | 5 | - | mA | @ 16 MHz, 5V |
| Supply Current (Idle) | ICC | - | 1.5 | - | mA | @ 16 MHz, 5V |
| Supply Current (Power-Down) | ICC | - | 1 | 5 | µA | WDT enabled |
| Power-Down (WDT disabled) | ICC | - | 0.1 | 1 | µA | T=25°C |
| Input Low Voltage | VIL | -0.5 | - | 0.3VCC | V | |
| Input High Voltage | VIH | 0.6VCC | - | VCC+0.5 | V | |
| Output Low Voltage | VOL | - | - | 0.4 | V | IOL=20mA, VCC=5V |
| Output High Voltage | VOH | 4.2 | - | - | V | IOH=-20mA, VCC=5V |

---

## Power Management

### Operating Modes

#### Active Mode
- CPU and all peripherals running
- Full performance

#### Idle Mode
- CPU stopped, peripherals running
- Wake-up from any interrupt
- Power saving: ~85% reduction

#### ADC Noise Reduction Mode
- CPU stopped during ADC conversion
- Reduces noise for better ADC accuracy

#### Power-Down Mode
- All clocks stopped except asynchronous modules
- Minimum power consumption (<1 µA typical)
- Wake-up from: WDT, external interrupt, TWI address match

#### Power-Save Mode
- Similar to Power-Down
- Timer2 continues running (if clocked asynchronously)

#### Standby Mode
- Crystal oscillator running
- Fast wake-up time

#### Extended Standby Mode
- Like Standby plus Timer2 running

### Wake-up Sources
- External interrupts (INT0, INT1)
- Pin change interrupts (PCINT)
- Watchdog timer interrupt
- TWI address match
- Timer2 interrupt (in Power-Save mode)

---

## Programming and Debugging

### Programming Methods

#### ISP (In-System Programming)
**Via SPI interface:**
- MOSI, MISO, SCK, RESET, VCC, GND
- **Programmer**: USBasp, AVRISP mkII, Atmel-ICE

#### High-Voltage Programming
- 12V on RESET pin
- Can recover from incorrect fuse settings
- Requires special programmer

#### debugWIRE
- Single-wire debugging interface on RESET pin
- Requires debugger hardware

### Fuse Bits

**Low Fuse (LFUSE)**:
- Clock source selection
- Clock startup time
- Clock divider

**High Fuse (HFUSE)**:
- EEPROM preservation on chip erase
- Bootloader size
- RESET pin configuration
- debugWIRE enable

**Extended Fuse (EFUSE)**:
- Brown-out detection level

**Typical Default Fuses**:
- Low: 0x62 (Internal 8 MHz RC, CKDIV8 enabled)
- High: 0xD9 (EESAVE disabled, 512-word boot section)
- Extended: 0xFF (Brown-out at 1.8V)

**For External 16 MHz Crystal**:
- Low: 0xFF (External crystal, max startup time)
- High: 0xD9
- Extended: 0xFD (Brown-out at 2.7V)

---

## Development Tools

### Software Tools

**Official Tools:**
- **Microchip Studio** (formerly Atmel Studio) - Full-featured IDE
- **MPLAB X IDE** - Microchip's cross-platform IDE
- **MPLAB XC8 Compiler** - Optimizing C compiler
- **AVR-GCC** - Open-source GCC toolchain (recommended)

**Alternative Tools:**
- **SDCC** - Small Device C Compiler (experimental AVR support)
- **PlatformIO** - Professional IDE (VS Code extension)
- **avr-libc** - Standard C library for AVR

**Programming Languages:**
- C/C++ (primary)
- Assembly (for optimization)

### Hardware Tools

**Programmers:**
- **USBasp** - Low-cost USB ISP programmer
- **AVRISP mkII** - Official Atmel programmer
- **Atmel-ICE** - Full debugging and programming

**Development Boards:**
- Custom breakout boards for PDIP-28/TQFP-32 packages
- Many third-party options available

**Debuggers:**
- **Atmel-ICE** - Hardware debugger with debugWIRE support
- **AVRISP mkII** - ISP programmer with limited debugging

---

### Typical Applications

- Simple control systems
- Data acquisition and sensor interfaces
- Motor controllers
- Display controllers
- HMI (Human-Machine Interface)
- Battery-powered devices
- Embedded instrumentation

### Educational Use
- Microcontroller learning
- Electronics education
- Programming courses
- STEM projects

---

## Design Considerations

### Minimum Circuit (Standalone Operation)

**Required Components:**
```
ATmega328P
- Pin 7: VCC (+5V)
- Pin 8, 22: GND
- Pin 20: AVCC (+5V via 10µF capacitor)
- Pin 21: AREF (0.1µF to GND)
- Pin 1: 10kΩ pull-up to VCC (RESET)

Crystal Circuit (16 MHz):
- Pin 9: XTAL1 → 16 MHz crystal + 22pF to GND
- Pin 10: XTAL2 → 16 MHz crystal + 22pF to GND

Decoupling:
- 100nF ceramic near VCC/GND
- 10µF electrolytic on power supply
```

### Power Supply Recommendations

**Voltage Levels:**
- **5V operation**: Maximum performance (20 MHz possible)
- **3.3V operation**: Common for battery applications (12 MHz recommended)
- **Battery**: 2× AA batteries (3V) with 8 MHz internal oscillator

**Current Requirements:**
- Active mode: ~5 mA @ 16 MHz, 5V
- Sleep mode: <1 µA (excellent for battery applications)

### Reset Circuit

**External Reset Button:**
- 10kΩ pull-up resistor to VCC
- Push button to GND
- Optional: 100nF capacitor across button (debouncing)

### Crystal Selection

**16 MHz Crystal** (common frequency):
- Load capacitance: 18-22 pF
- Accuracy: ±50 ppm
- Connect via 22 pF capacitors to GND

**32.768 kHz Crystal** (RTC applications):
- For Timer2 asynchronous operation
- Low-power timekeeping

---

## Package Information

### PDIP-28 Package

**Dimensions:**
- Length: 35.56 mm
- Width: 7.62 mm (0.3")
- Pin pitch: 2.54 mm (100 mil)
- Easy hand soldering
- Breadboard compatible

### TQFP-32 Package

**Dimensions:**
- Body: 7×7 mm
- Pin pitch: 0.8 mm
- Height: 1.0 mm max
- Professional PCB assembly

### VQFN-32 Package

**Dimensions:**
- Body: 5×5 mm (ultra-compact)
- Pin pitch: 0.5 mm
- Height: 0.9 mm max
- Thermal pad for better heat dissipation
- Reflow soldering required

---

## Resources and Documentation

### Official Documentation

**Datasheets:**
- ATmega328P Complete Datasheet (640+ pages)
- ATmega328P Summary Datasheet (short version)

**Application Notes:**
- AVR Hardware Design Considerations
- AVR Low Power Design
- EEPROM Handling
- ADC Characteristics and Optimization

**Technical Documents:**
- AVR Instruction Set Manual
- AVR Assembler User Guide
- AVR Libc Reference Manual

### Community Resources

**Community Resources:**
- AVRFreaks.net - AVR community forum
- Microchip Developer Help - Technical support
- GitHub - Open-source projects

**Learning Resources:**

**Tutorials:**
- AVR Programming tutorials
- Microchip University courses
- Embedded systems online resources

**Books:**
- "Make: AVR Programming" by Elliot Williams
- "AVR Microcontroller and Embedded Systems" by Mazidi
- "Embedded C Programming and the Atmel AVR" by Barnett et al.

---

## Migration Path

### ATmega328P Status

**Current Status**: "Not Recommended for New Designs" by Microchip

**Reason**: Newer AVR families offer better performance and features

**Reality**: Still widely used due to:
- Extensive documentation
- Wide availability
- Low cost
- Proven reliability
- Large code base and examples

### Recommended Alternatives for New Designs

**From Microchip AVR Family:**
- **ATmega328PB** - Drop-in compatible with more peripherals
- **ATmega4809** - New megaAVR 0-series with improved peripherals
- **AVR DA/DB/DD Series** - Latest AVR with better peripherals
- **AVR128DA48** - High-performance modern AVR

**From Other Microchip Families:**
- **SAMD21** - 32-bit ARM Cortex-M0+
- **SAMD51** - 32-bit ARM Cortex-M4F
- **PIC16F/18F** - Alternative 8-bit architecture

**Why ATmega328P is still relevant:**
- Proven reliability
- Educational value
- Low cost (~$2-3)
- Extensive documentation

---

## Ordering Information

### Part Number Format

**Example**: ATmega328P-PU

**Breakdown:**
- **ATmega328P** - Base part number
- **P** - picoPower (low power version)
- **PU** - Package code (P = PDIP, U = Pb-free)

### Common Part Numbers

| Part Number | Package | Temperature | Availability |
|-------------|---------|-------------|--------------|
| ATmega328P-PU | PDIP-28 | -40°C to +85°C | High |
| ATmega328P-AU | TQFP-32 | -40°C to +85°C | High |
| ATmega328P-MU | VQFN-32 | -40°C to +85°C | Medium |
| ATmega328P-AUR | TQFP-32 (T&R) | -40°C to +85°C | High (production) |
| ATmega328P-MNR | VQFN-28 (T&R) | -40°C to +85°C | Medium (production) |

**Typical Price** (October 2025): $2-4 USD per unit (quantity dependent)

**Availability**: Widely available from distributors (Digi-Key, Mouser, Arrow, etc.)

---

## Comparison with Related MCUs

| Feature | ATmega328P | ATmega328PB | ATmega4809 | SAMD21 |
|---------|------------|-------------|------------|--------|
| **Architecture** | AVR 8-bit | AVR 8-bit | megaAVR 0 | ARM Cortex-M0+ |
| **Flash** | 32 KB | 32 KB | 48 KB | 256 KB |
| **SRAM** | 2 KB | 2 KB | 6 KB | 32 KB |
| **Max Frequency** | 20 MHz | 20 MHz | 20 MHz | 48 MHz |
| **Timers** | 3 | 5 | 5 | 6 |
| **USART** | 1 | 2 | 4 | 6 |
| **SPI** | 1 | 2 | 1 | 6 |
| **I²C** | 1 | 2 | 1 | 6 |
| **ADC Resolution** | 10-bit | 10-bit | 10-bit | 12-bit |
| **ADC Channels** | 6/8 | 12 | 16 | 14 |
| **PWM Channels** | 6 | 9 | 6 | 12 |
| **Price** | $2-3 | $3-4 | $2-3 | $3-5 |

---

## Summary

The **ATmega328P** remains a widely-used microcontroller despite being marked as "not recommended for new designs". Its strengths include:

**Pros:**
- ✅ **Well documented** - Extensive tutorials and examples
- ✅ **Easy to use** - Beginner-friendly development
- ✅ **Affordable** - Low cost (~$2-3)
- ✅ **Widely available** - Easy to source
- ✅ **Breadboard friendly** - PDIP-28 package for prototyping
- ✅ **Low power** - Excellent sleep modes (<1 µA)
- ✅ **Proven reliability** - Mature, tested design
- ✅ **Standard toolchain** - avr-gcc and SDCC support

**Cons:**
- ❌ Limited memory (32 KB Flash, 2 KB RAM)
- ❌ 8-bit architecture (slower than ARM)
- ❌ Single USART, SPI, I²C
- ❌ Only 6 ADC channels (PDIP-28)
- ❌ No USB, CAN, DAC, or advanced peripherals
- ❌ Legacy status - newer alternatives available

**Best Use Cases:**
- Learning embedded systems and programming
- Embedded prototypes and development
- Low-power sensor applications
- Simple control systems
- Educational and hobbyist projects
- Cost-sensitive applications

**When to Choose Alternatives:**
- Need more memory or peripherals
- Require USB, CAN, or advanced interfaces
- Higher performance requirements
- New commercial product design
- Real-time OS applications

---

**Document Status**: Initial structure created. Detailed pinout, electrical specifications, and register information will be added after datasheet extraction.

**Next Steps**: Download and extract official Microchip datasheet for complete technical specifications.

---
