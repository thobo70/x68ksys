# TL7702A/TL7702ACP Documentation

## Overview

The **TL7702A** (and its commercial temperature range variant **TL7702ACP**) is a precision power supply supervisor integrated circuit manufactured by Texas Instruments. It provides microprocessor reset supervision, watchdog timing, and power supply voltage monitoring functions. The device ensures reliable microprocessor operation by generating a reset signal during power-up, power-down, and brownout conditions.

### Key Features

- **Precision Supply Voltage Monitoring**: ±2% threshold accuracy over temperature
- **Adjustable Reset Threshold**: External resistor divider sets trip point
- **Power-On Reset Generation**: Automatic reset during power-up
- **Watchdog Timer**: Optional watchdog function for system monitoring
- **Manual Reset Input**: External reset button capability
- **Reset Output**: Active-low, open-drain output with optional pull-up
- **Low Supply Current**: Typically 200µA operating current
- **Wide Supply Voltage Range**: 2.7V to 18V operation
- **Temperature Range**: 
  - TL7702AI: -40°C to +85°C (Industrial)
  - TL7702ACP: 0°C to +70°C (Commercial)
- **Small Package**: 8-pin DIP or SOIC package

### Applications

- Microprocessor and microcontroller reset supervision
- Power supply monitoring and brownout detection
- Watchdog timer for system reliability
- Battery-backed systems
- Embedded systems and industrial controls
- Medical equipment
- Automotive electronics (industrial grade)
- Telecommunications equipment

### Part Number Variants

- **TL7702ACP**: 8-pin plastic DIP, 0°C to 70°C (Commercial)
- **TL7702ACD**: 8-pin SOIC, 0°C to 70°C (Commercial)
- **TL7702AIP**: 8-pin plastic DIP, -40°C to 85°C (Industrial)
- **TL7702AID**: 8-pin SOIC, -40°C to 85°C (Industrial)

---

## Pin Configuration

### 8-Pin DIP Package (P Package)

```
           TL7702ACP
           (TOP VIEW)
        
    SENSE  1 ├──────┤ 8  Vcc
    SENSE  2 │      │ 7  WDI (Watchdog Input)
      GND  3 │      │ 6  RESET (Output)
    RESIN  4 └──────┘ 5  WDO (Watchdog Output)
```

### 8-Pin SOIC Package (D Package)

```
           TL7702ACD
           (TOP VIEW)
        
    SENSE  1 ├──────┤ 8  Vcc
    SENSE  2 │      │ 7  WDI (Watchdog Input)
      GND  3 │      │ 6  RESET (Output)
    RESIN  4 └──────┘ 5  WDO (Watchdog Output)
```

### Pin Descriptions

| Pin | Symbol | Type | Description |
|-----|--------|------|-------------|
| 1 | SENSE | Input | Positive sense input for voltage monitoring (high side of divider) |
| 2 | SENSE | Input | Negative sense input for voltage monitoring (low side of divider) |
| 3 | GND | Ground | Ground reference (0V) |
| 4 | RESIN | Input | Manual reset input (active low), pull high for normal operation |
| 5 | WDO | Output | Watchdog output (open drain), goes low on watchdog timeout |
| 6 | RESET | Output | Reset output (open drain, active low), requires external pull-up |
| 7 | WDI | Input | Watchdog input, must toggle periodically to prevent timeout |
| 8 | Vcc | Power | Positive supply voltage (2.7V to 18V) |

---

## Pin Functions

### SENSE Inputs (Pins 1 and 2)

**Description**: Differential voltage monitoring inputs that detect when the supply voltage drops below or rises above a preset threshold.

**Function**:
- **Pin 1 (SENSE+)**: Connected to the high side of resistor divider from monitored supply
- **Pin 2 (SENSE-)**: Connected to the low side of resistor divider (to ground through R2)
- **Internal reference**: 1.15V typical (±2% accuracy)
- **Threshold comparison**: When V(SENSE1) - V(SENSE2) < 1.15V, RESET asserts low

**Typical Connection**:
```
Vcc (Monitored) ──┬─────────── System Supply
                  │
                  R1
                  │
                  ├───────────► SENSE (Pin 1)
                  │
                  R2
                  │
                  ├───────────► SENSE (Pin 2)
                  │
                 GND

Threshold Voltage = 1.15V × (R1 + R2) / R2
```

**Hysteresis**: Typically 80mV (prevents reset oscillation near threshold)

### RESET Output (Pin 6)

**Description**: Active-low, open-drain reset output that drives the microprocessor reset input.

**Characteristics**:
- **Output type**: Open-drain (requires external pull-up resistor)
- **Active state**: Low (asserts reset)
- **Inactive state**: High-impedance (released by pull-up)
- **Sink current**: 3mA minimum
- **Output voltage low**: 0.4V maximum @ 3mA sink

**RESET Conditions** (output pulls low when):
1. Vcc below minimum operating voltage (~2.7V)
2. SENSE voltage below threshold (V(SENSE1-SENSE2) < 1.15V)
3. RESIN pulled low (manual reset)
4. Power-on reset delay period (typically 200ms after threshold exceeded)
5. Watchdog timeout (if enabled)

**Reset Release**:
- RESET releases (goes high-Z) when all fault conditions clear
- Includes built-in delay (typically 200ms) after SENSE threshold met
- Ensures stable power supply before releasing microprocessor

### RESIN Input (Pin 4)

**Description**: Manual reset input for external reset button or signal.

**Function**:
- **Active low**: Pulling this pin low asserts RESET output low
- **Internal pull-up**: Weak internal pull-up (typically 50kΩ to 100kΩ)
- **External connection**: Can connect reset button to ground, or tie high if unused
- **Debouncing**: Internal circuitry provides some debounce functionality
- **Priority**: Overrides all other reset release conditions when asserted

**Typical Connection**:
```
Option 1 (Push Button):
    Vcc ───┬─── RESIN (Pin 4)
           │
         [BTN]
           │
          GND

Option 2 (Unused):
    Vcc ─── RESIN (Pin 4)  [or leave floating due to internal pull-up]
```

### WDI Input (Pin 7) - Watchdog Input

**Description**: Watchdog input that must be toggled periodically to prevent watchdog timeout.

**Function**:
- **Watchdog enable**: Pulling WDI low enables watchdog function
- **Watchdog disable**: Tie WDI high to disable watchdog timer
- **Toggle requirement**: Must transition low-to-high or high-to-low within timeout period
- **Timeout period**: Typically 1.6 seconds (1.2s min, 2.0s max)
- **Edge-triggered**: Each transition resets the watchdog counter
- **Minimum toggle time**: 1µs minimum pulse width

**Watchdog Timeout Action**:
- WDO output pulls low for ~200ms
- Can be connected to RESIN to generate system reset
- Or monitored separately for fault indication

**Typical Connections**:
```
Watchdog Enabled:
    Microprocessor GPIO ─── WDI (Pin 7)
    
Watchdog Disabled:
    Vcc ─── WDI (Pin 7)
    
Watchdog Reset Function:
    WDO (Pin 5) ─── RESIN (Pin 4)  [watchdog timeout causes reset]
```

### WDO Output (Pin 5) - Watchdog Output

**Description**: Open-drain watchdog timeout indicator output.

**Function**:
- **Output type**: Open-drain (requires external pull-up if used)
- **Normal state**: High-impedance (pulled high by external resistor)
- **Timeout state**: Pulls low for ~200ms when watchdog times out
- **Pulse duration**: Approximately 200ms low pulse on timeout
- **Sink current**: 3mA minimum

**Typical Connections**:
```
Option 1 (Generate Reset on Watchdog Timeout):
    WDO (Pin 5) ─── RESIN (Pin 4)
    
Option 2 (Watchdog Status LED):
    Vcc ───┬─── [LED] ─── [Resistor] ─── WDO (Pin 5)
           
Option 3 (Unused):
    Leave floating (no pull-up needed if not used)
```

### Vcc (Pin 8) - Power Supply

**Description**: Positive power supply input.

**Specifications**:
- **Operating range**: 2.7V to 18V
- **Absolute maximum**: -0.3V to 20V
- **Supply current**: 200µA typical, 400µA maximum
- **Power-on threshold**: Device operates above ~2.7V
- **Decoupling**: 0.1µF ceramic capacitor to GND recommended

### GND (Pin 3) - Ground

**Description**: Ground reference pin (0V).

**Connection**: Connect directly to system ground plane.

---

## Functional Block Diagram

```
                           ┌─────────────────────────────────────────┐
                           │          TL7702A/ACP                    │
                           │                                         │
    SENSE (1) ────────────►│ +     VOLTAGE                           │
                           │      COMPARATOR                         │
    SENSE (2) ────────────►│ -    (1.15V Ref)                        │
                           │         │                               │
                           │         │ ±2% Accuracy                  │
                           │         ↓                               │
                           │    ┌─────────┐                          │
                           │    │ CONTROL │                          │
                           │    │  LOGIC  │                          │
    RESIN (4) ─────────────┼───►│   &     │                          │
              (Manual)     │    │ TIMING  │                          │
                           │    └────┬────┘                          │
                           │         │                               │
                           │         │  Reset                        │
                           │         │  Delay                        │
                           │         │ (~200ms)                      │
                           │         ↓                               │
                           │    ┌─────────┐                          │
                           │    │  RESET  │                          │
    RESET (6) ◄────────────┼────┤ BUFFER  │ (Open Drain)             │
              (Open Drain) │    │         │                          │
                           │    └─────────┘                          │
                           │                                         │
    WDI (7) ───────────────┼───►┌──────────────┐                     │
           (Toggle Input)  │    │  WATCHDOG    │                     │
                           │    │   TIMER      │                     │
                           │    │ (~1.6 sec)   │                     │
                           │    └──────┬───────┘                     │
                           │           │                             │
                           │           ↓ Timeout                     │
                           │    ┌─────────────┐                      │
    WDO (5) ◄──────────────┼────┤    WDO      │ (Open Drain)         │
           (Open Drain)    │    │   BUFFER    │ (~200ms pulse)       │
                           │    └─────────────┘                      │
                           │                                         │
    Vcc (8) ───────────────┼────► Power Supply                       │
                           │                                         │
    GND (3) ───────────────┼────► Ground                             │
                           │                                         │
                           └─────────────────────────────────────────┘
```

---

## Operating Principles

### Voltage Monitoring and Reset Generation

**Power Supply Monitoring**:
1. External resistor divider scales monitored voltage to SENSE inputs
2. Internal comparator compares (SENSE1 - SENSE2) voltage to 1.15V reference
3. When differential voltage < 1.15V: fault condition detected
4. When differential voltage > 1.15V + hysteresis: fault cleared

**Reset Timing**:
```
Vcc (Monitored)
                     Threshold
                        │
    ────────────┐       │       ┌─────────────────
                │       │       │
                └───────┼───────┘
                        │       ↑
                        │       │ Hysteresis (~80mV)
                        ↓       │
RESET Output    
    ────────────────────┐       ┌──────────────────
                        │       │
                        └───────┘
                        ←──→ ←─→
                        Delay Reset
                        ~200ms Delay
                               ~200ms
```

**Power-On Reset Sequence**:
1. Vcc rises from 0V
2. When Vcc > 2.7V: Device begins operation
3. RESET output held low initially
4. When SENSE threshold exceeded: Start reset delay timer
5. After ~200ms delay: RESET released (goes high-Z)
6. Microprocessor begins normal operation

**Brownout Detection**:
1. SENSE voltage drops below threshold during operation
2. RESET immediately asserts low
3. Microprocessor held in reset state
4. When SENSE voltage recovers above threshold + hysteresis
5. Reset delay timer starts (~200ms)
6. RESET releases, microprocessor restarts

### Watchdog Timer Operation

**Watchdog Enable/Disable**:
- **Enabled**: WDI must toggle periodically (any edge resets timer)
- **Disabled**: Tie WDI to Vcc (high)

**Normal Watchdog Operation**:
1. Microprocessor toggles WDI within timeout period (< 1.6s)
2. Each edge resets watchdog counter
3. WDO remains high-impedance (inactive)
4. System operates normally

**Watchdog Timeout**:
1. WDI not toggled within timeout period (~1.6 seconds)
2. Watchdog timer expires
3. WDO pulls low for ~200ms pulse
4. If WDO connected to RESIN: System reset occurs
5. Watchdog timer automatically resets after pulse

**Watchdog Timing Diagram**:
```
WDI Input
    ────┐    ┌────┐    ┌────┐              ┌────
        └────┘    └────┘    └──────────────┘
        ←─→←──→←──→←──→←──────────→
         OK  OK  OK  OK    > 1.6s
                           TIMEOUT!
                           
WDO Output
    ─────────────────────────────┐      ┌────────
                                 └──────┘
                                 ←─────→
                                 ~200ms
                                 
RESET (if WDO→RESIN)
    ─────────────────────────────┐      ┌────────
                                 └──────┘
```

### Manual Reset Function

**Reset Button Operation**:
1. User presses reset button (pulls RESIN low)
2. RESET output immediately pulls low
3. Microprocessor enters reset state
4. User releases button (RESIN returns high)
5. Reset delay timer starts (~200ms)
6. RESET releases, microprocessor restarts

**RESIN Timing**:
```
RESIN Input (Button)
    ────────┐                    ┌─────────────
            └────────────────────┘
            ←────────────────────→
            Button Pressed
            
RESET Output
    ────────┐                    ┌────┌─────────
            └────────────────────┘    └─────────
            ←────────────────────→←──→
            Button Held Down      Delay
                                 ~200ms
```

---

## Electrical Characteristics

### Absolute Maximum Ratings

| Parameter | Rating | Unit |
|-----------|--------|------|
| Supply voltage (Vcc) | -0.3 to 20 | V |
| Voltage on any pin | -0.3 to Vcc + 0.3 | V |
| Output sink current (RESET, WDO) | 10 | mA |
| Operating temperature (TL7702ACP) | 0 to 70 | °C |
| Operating temperature (TL7702AI) | -40 to 85 | °C |
| Storage temperature | -65 to 150 | °C |
| Lead temperature (soldering, 10s) | 260 | °C |

### DC Electrical Characteristics

**At Vcc = 5V, TA = 25°C (unless otherwise noted)**

| Parameter | Symbol | Min | Typ | Max | Unit | Conditions |
|-----------|--------|-----|-----|-----|------|------------|
| **Supply Voltage** | | | | | | |
| Operating supply voltage | Vcc | 2.7 | 5.0 | 18 | V | |
| Supply current | Icc | - | 200 | 400 | µA | No load |
| **SENSE Input** | | | | | | |
| Sense threshold voltage | Vth(SENSE) | 1.127 | 1.15 | 1.173 | V | V(SENSE1-SENSE2) |
| Threshold accuracy | - | -2.0 | - | +2.0 | % | Over temperature |
| Hysteresis voltage | Vhys | - | 80 | - | mV | Typical |
| Input bias current | Ib(SENSE) | - | 0.01 | 1.0 | µA | At SENSE pins |
| Input resistance | Rin(SENSE) | 100 | - | - | MΩ | Between pins 1-2 |
| **RESET Output** | | | | | | |
| Output low voltage | Vol(RESET) | - | 0.2 | 0.4 | V | Isink = 3mA |
| Output leakage current | Ileak(RESET) | - | - | 1.0 | µA | RESET high-Z |
| Sink current capability | Isink(RESET) | 3 | - | - | mA | Vol = 0.4V |
| **RESIN Input** | | | | | | |
| Input low voltage | Vil(RESIN) | - | - | 0.8 | V | |
| Input high voltage | Vih(RESIN) | 2.0 | - | - | V | |
| Pull-up resistance | Rpu(RESIN) | 50 | 100 | 200 | kΩ | Internal |
| Input current | Iin(RESIN) | - | 10 | 50 | µA | RESIN = 0V |
| **WDI Input** | | | | | | |
| Input low voltage | Vil(WDI) | - | - | 0.8 | V | |
| Input high voltage | Vih(WDI) | 2.0 | - | - | V | |
| Input current | Iin(WDI) | - | ±0.01 | ±1.0 | µA | |
| **WDO Output** | | | | | | |
| Output low voltage | Vol(WDO) | - | 0.2 | 0.4 | V | Isink = 3mA |
| Output leakage current | Ileak(WDO) | - | - | 1.0 | µA | WDO high-Z |
| Sink current capability | Isink(WDO) | 3 | - | - | mA | Vol = 0.4V |

### AC Electrical Characteristics / Timing Specifications

**At Vcc = 5V, TA = 25°C (unless otherwise noted)**

| Parameter | Symbol | Min | Typ | Max | Unit | Conditions |
|-----------|--------|-----|-----|-----|------|------------|
| **Reset Timing** | | | | | | |
| Reset delay time | td(RESET) | 160 | 200 | 240 | ms | SENSE above threshold |
| Minimum RESIN pulse width | tw(RESIN) | 1 | - | - | µs | Manual reset |
| Reset release delay | td(release) | 160 | 200 | 240 | ms | After RESIN released |
| **Watchdog Timing** | | | | | | |
| Watchdog timeout period | tWD(timeout) | 1.2 | 1.6 | 2.0 | s | Without WDI toggle |
| Minimum WDI pulse width | tw(WDI) | 1 | - | - | µs | Edge detection |
| WDO pulse duration | tw(WDO) | 160 | 200 | 240 | ms | Timeout pulse |
| Maximum WDI toggle frequency | fWDI(max) | - | - | 1000 | Hz | 1ms min period |
| **Power-On Reset** | | | | | | |
| Power-on reset delay | td(POR) | 160 | 200 | 240 | ms | After Vcc valid |
| Minimum Vcc ramp time | tr(Vcc) | - | - | - | - | No minimum |

---

## Application Circuits

### Basic Microprocessor Supervision Circuit

```
                                    System Vcc (+5V)
                                         │
                                         ├─────┐
                                         │     │
                                         R1    │ 0.1µF
                                         │     │
                                         ├─────┴───── Vcc (8)
                                         │           TL7702ACP
    Vcc (+5V) ──────────┬────────────────┼─────────► SENSE (1)
                        │                │
                        R3               R2          SENSE (2) ────┐
                        │                │                         │
                        │                ├───────────┐             │
                        │                │           │             │
           ┌────────────┼────────────────┴───────────┴─── GND (3) │
           │            │                                          │
           │           4.7kΩ                                       │
           │   Pull-up  │                             RESIN (4) ───┤
           │            │                                          │
           │            ├──────────────────────────── RESET (6) ◄──┤
           │            │                                     │    │
           │            │                                  Reset   │
           │            │                                  Logic   │
           │            │                             WDI (7) ◄────┤
           │            │                                     │    │
           │            │                             WDO (5) ─────┘
           │            │                                     │
           │            │                                     │
           │            └────────► RESET  ◄─── µP GPIO ──────┘
           │                         │            (Watchdog
           │                         ↓            Toggle)
           │                  ┌──────────┐
           │                  │  MICRO-  │
           │                  │ PROCESSOR│
           │                  └──────────┘
           │
          GND

Component Values:
- R1, R2: Voltage divider sets threshold (see calculation below)
- R3: Pull-up resistor for RESET output (4.7kΩ typical)
- Typical: R1=100kΩ, R2=100kΩ for 2.3V threshold on 5V supply
```

**Threshold Calculation**:
```
Vth(Monitored) = 1.15V × (R1 + R2) / R2

For 5V supply with 10% margin (4.5V threshold):
    4.5V = 1.15V × (R1 + R2) / R2
    R1/R2 = 2.913
    
Example: R2 = 100kΩ, R1 = 291kΩ (use 287kΩ standard value)
```

### Watchdog Timer with System Reset

```
                                    Vcc (+5V)
                                         │
                                         ├─────┬───── R1 (Divider)
                                         │     │
                                        4.7kΩ  ├───── SENSE (1)
                                         │     │      TL7702ACP
Microprocessor                           │     R2
    │                                    │     │
    │  GPIO ─────────────────────────────┼─────┼───── SENSE (2)
    │  (Watchdog Toggle)                 │     │
    │                                    │    GND
    │                                    │
    │                              ┌─────┤
    │                              │     │
    ├─────────────────────────────►│ WDI (7)
    │                              │     
    │                          ┌───┤ WDO (5) 
    │                          │   │
    │                          │   │ RESIN (4) ◄── [Reset Button] ── Vcc
    │                          │   │     │
    │                          └───┼─────┤
    │                              │     │
    │                              │ RESET (6) ────┬────► Reset Input
    │                              │               │
    │                              │ Vcc (8) ──────┤
    │                              │               │
    │                              │ GND (3) ──────┤
    │                              │               │
    └──────────────────────────────┴───────────────┘

Operation:
- Microprocessor toggles WDI periodically (< 1.6 seconds)
- If processor hangs: WDI stops toggling
- After 1.6s timeout: WDO pulses low for 200ms
- WDO connected to RESIN causes system reset
- System restarts automatically
```

### Multiple Voltage Monitoring

```
                    +12V Supply              +5V Supply
                         │                        │
                         │                        │
                         R1a                      R1b
                         │                        │
                         ├────────────┬───────────┤
                         │            │           │
                         R2a        SENSE (1)     R2b
                         │       TL7702ACP        │
                         │            │           │
                         │         SENSE (2)      │
                    ┌────┤            │           ├────┐
                    │    │         GND (3)        │    │
                    │   GND           │          GND   │
                    │             RESIN (4)            │
              D1 ──┤──►              │                 │
            1N4148  │             RESET (6) ──────┬────┤
                    │                │            │    │
              D2 ───┤──►                         4.7k  │
            1N4148                  WDI (7)       │    │
                                       │          │    │
                                    Vcc (8)       │    │
                                       │          │    │
                                    WDO (5)       │    │
                                       │          │    │
                                      GND ────────┴────┘

Operation:
- Two separate voltage dividers monitor +12V and +5V
- Diode OR configuration: either supply low causes reset
- D1 conducts if +12V drops below threshold
- D2 conducts if +5V drops below threshold
- System reset if any monitored supply fails
```

### Battery Backup Monitoring

```
                Main Supply (+5V)    Battery Backup (+3V)
                         │                    │
                         │                    │
                    [Schottky Diode]    [Schottky Diode]
                         │                    │
                         └─────────┬──────────┘
                                   │
                                   │  System Supply
                                   │
                                   R1
                                   │
                                   ├──────────► SENSE (1)
                                   │            TL7702ACP
                                   R2
                                   │
                                   ├──────────► SENSE (2)
                                   │
                                  GND
                                  
Threshold set for 2.5V minimum:
- Monitors combined supply after diode OR
- Ensures reset if both supplies drop
- Protects during battery backup operation
- R1 = 100kΩ, R2 = 172kΩ for 2.5V threshold
```

### Reset Delay Adjustment (External)

```
Note: TL7702A has fixed internal 200ms delay.
For custom delays, use external RC on RESET output:

                                    Vcc
                                     │
                                     R (Pull-up)
                                     │
                                     ├─────┬─────► To µP Reset
                                     │     │
                            RESET (6)│     C
                         TL7702ACP   │     │
                                     └─────┴───── GND

The external RC adds delay to reset release:
    τ = R × C
    
Example: R=10kΩ, C=10µF gives ~100ms additional delay
Total delay = Internal (200ms) + RC delay
```

---

## Application Notes

### Setting the Voltage Threshold

**Threshold Equation**:
```
Vth(Supply) = Vref × (R1 + R2) / R2

Where:
    Vref = 1.15V (internal reference)
    Vth(Supply) = Desired trip voltage
    R1 = Upper resistor (to monitored supply)
    R2 = Lower resistor (to SENSE pin 2)
```

**Design Procedure**:
1. Determine minimum acceptable supply voltage (e.g., 4.5V for 5V ±10% system)
2. Calculate resistor ratio: (R1 + R2) / R2 = Vth / 1.15V
3. Select R2 value (typically 100kΩ for low current draw)
4. Calculate R1 = R2 × [(Vth / 1.15V) - 1]
5. Select nearest standard resistor values (1% tolerance recommended)

**Common Threshold Examples**:

| Supply | Threshold | Margin | R1 | R2 | Ratio |
|--------|-----------|--------|----|----|-------|
| 5.0V | 4.5V | 10% | 287kΩ | 100kΩ | 3.91:1 |
| 5.0V | 4.75V | 5% | 324kΩ | 100kΩ | 4.13:1 |
| 3.3V | 3.0V | 9% | 165kΩ | 100kΩ | 2.61:1 |
| 12.0V | 10.8V | 10% | 843kΩ | 100kΩ | 9.39:1 |

### Resistor Selection Guidelines

**Resistor Divider Current**:
```
I(divider) = Vcc / (R1 + R2)

Recommendations:
- Keep divider current << Icc (supply current)
- Typical divider current: 10µA to 50µA
- Higher resistance = lower power, but more noise susceptible
- Lower resistance = faster response, higher power
- Recommended total resistance: 100kΩ to 1MΩ
```

**Resistor Tolerance Effects**:
- 5% resistors: ±5% threshold variation (plus ±2% Vref tolerance = ±7% total)
- 1% resistors: ±1% threshold variation (plus ±2% Vref tolerance = ±3% total)
- **Recommendation**: Use 1% metal film resistors for precision applications

### Pull-Up Resistor Selection

**RESET Output Pull-Up**:
```
Required for open-drain output to function

Considerations:
- Must pull RESET high when not asserted
- Must not exceed output sink current capability
- Faster rise time requires lower resistance
- Lower resistance = higher power consumption

Pull-up current calculation:
    Ipullup = Vcc / Rpullup
    
Typical values: 4.7kΩ to 10kΩ

Example for 5V system:
    Rpullup = 4.7kΩ
    Ipullup = 5V / 4.7kΩ = 1.06mA (well below 3mA sink limit)
    
Rise time estimate:
    tr ≈ 2.2 × Rpullup × Cload
    
For Rpullup=4.7kΩ, Cload=20pF:
    tr ≈ 2.2 × 4.7kΩ × 20pF ≈ 207ns
```

### Watchdog Timer Programming

**Watchdog Toggle Strategy**:

```c
// Example microcontroller code

#define WDI_PIN  GPIO_PIN_7
#define WD_PERIOD_MS  1000  // Toggle every 1 second (< 1.6s timeout)

void main(void) {
    // Initialize
    gpio_init(WDI_PIN, OUTPUT);
    timer_init(WD_PERIOD_MS);
    
    while(1) {
        // Main program loop
        perform_tasks();
        
        // Toggle watchdog input periodically
        if (timer_expired()) {
            gpio_toggle(WDI_PIN);  // Any edge resets watchdog
            timer_restart();
        }
    }
}
```

**Watchdog Timeout Period**:
- Minimum: 1.2 seconds
- Typical: 1.6 seconds
- Maximum: 2.0 seconds
- **Recommendation**: Toggle WDI at least every 1.0 second for safety margin

**Watchdog Disable**:
- Tie WDI to Vcc (high) to permanently disable
- Useful during development/debugging
- Can be controlled by jumper for field service

### Power-On Reset Timing

**Power Supply Rise Time Effects**:

```
Fast Ramp (< 10ms):
    Vcc ──────────┌─────────── 5.0V
                  │
                  └──────────── 0V
                  
    RESET ────────────────┐
                          └──── (Released after 200ms delay)
                          ←───→
                          200ms

Slow Ramp (> 100ms):
    Vcc ──────┌───────────── 5.0V
              /
             /
            /
    ───────┘
    
    RESET ─────────────────┐
                           └──── (Released after threshold + 200ms)
                           
Note: TL7702A handles both fast and slow ramp rates
      200ms delay starts after SENSE threshold exceeded
```

### Noise Immunity and Filtering

**Decoupling Recommendations**:
```
Vcc Pin:
- 0.1µF ceramic capacitor as close as possible to pins 8 and 3
- 10µF electrolytic for bulk filtering
- Place both capacitors near IC

SENSE Inputs:
- Optional: 0.01µF to 0.1µF capacitor across SENSE pins
- Filters high-frequency noise on monitored supply
- Slows response time (balance filtering vs. speed)
```

**PCB Layout Guidelines**:
- Keep SENSE traces away from switching power supply traces
- Use ground plane for noise immunity
- Route RESET output away from noisy signals
- Minimize trace length from Vcc to decoupling capacitor

### Reset Output Considerations

**Fan-Out Capability**:
- Can drive multiple microprocessor reset inputs
- Open-drain allows wired-OR with other reset sources
- 3mA sink current sufficient for most applications

**Multiple Reset Sources**:
```
    TL7702A RESET (6) ──────┬───────┐
                            │       │
    Other Reset Source ─────┤       │ 4.7kΩ to Vcc
                            │       │
    Manual Button ──────────┤       │
                            │       │
                            └───────┴────► Microprocessor RESET
                            
Wired-OR configuration: Any source can assert reset
```

### Temperature Effects

**Threshold Voltage vs. Temperature**:
- Internal reference: ±2% over full temperature range
- Resistor divider: Choose resistors with matched temperature coefficients
- Total variation: ±2% (Vref) + resistor tolerance

**Operating Temperature Ranges**:
- TL7702ACP: 0°C to +70°C (Commercial)
- TL7702AI: -40°C to +85°C (Industrial)

---

## Design Examples

### Example 1: 5V Microcontroller System

**Requirements**:
- Monitor 5V supply
- Reset threshold: 4.5V (10% margin)
- Watchdog timeout: System reset on hang
- Manual reset button

**Solution**:
```
Components:
- TL7702ACP
- R1 = 287kΩ (1%, 1/4W) - Upper divider resistor
- R2 = 100kΩ (1%, 1/4W) - Lower divider resistor
- R3 = 4.7kΩ (5%, 1/4W) - RESET pull-up
- C1 = 0.1µF (ceramic) - Vcc decoupling
- SW1 = SPST pushbutton - Manual reset

Calculations:
Vth = 1.15V × (287kΩ + 100kΩ) / 100kΩ = 4.45V ✓
Divider current = 5V / 387kΩ = 12.9µA (low power) ✓

Connections:
- SENSE(1) to junction of R1-R2
- SENSE(2) to R2-GND junction
- WDI to microcontroller GPIO (toggle every 1 second)
- WDO to RESIN (watchdog causes reset)
- RESIN to SW1, pull-up via internal resistor
- RESET to microcontroller RESET via R3 pull-up
```

### Example 2: Battery-Backed Real-Time Clock

**Requirements**:
- Monitor primary 5V supply and 3V battery backup
- Reset threshold: 2.7V minimum
- No watchdog needed
- Ensure operation during battery backup

**Solution**:
```
Components:
- TL7702ACP
- R1 = 135kΩ (1%, 1/4W)
- R2 = 100kΩ (1%, 1/4W)
- D1, D2 = 1N5817 Schottky (low Vf)
- R3 = 10kΩ - RESET pull-up
- C1 = 0.1µF - Vcc decoupling

Calculations:
Vth = 1.15V × (135kΩ + 100kΩ) / 100kΩ = 2.70V ✓

Connections:
- +5V via D1 OR +3V battery via D2 to system supply
- Monitor combined supply after diode OR
- WDI tied to Vcc (watchdog disabled)
- WDO left floating (not used)
```

### Example 3: Multi-Rail Power Supply Monitor

**Requirements**:
- Monitor both +12V and +5V rails
- Either rail failure triggers reset
- Reset threshold: +12V @ 10.8V, +5V @ 4.5V

**Solution**:
```
Use two TL7702A devices:

IC1 (TL7702A #1) - Monitors +12V:
- R1a = 843kΩ (for 10.8V threshold)
- R2a = 100kΩ
- RESET output to D1

IC2 (TL7702A #2) - Monitors +5V:
- R1b = 287kΩ (for 4.5V threshold)
- R2b = 100kΩ
- RESET output to D2

Combine outputs:
- D1 (1N4148) cathode to system RESET
- D2 (1N4148) cathode to system RESET
- Pull-up resistor (4.7kΩ) to +5V
- Either RESET output low pulls system RESET low

Alternative: Single IC monitoring critical rail only
```

---

## Timing Diagrams

### Power-On Reset Timing

```
Vcc
    ────────────┌──────────────────────────────
    2.7V    ┌───┘  Threshold (4.5V example)
            │   │ ←─────────────────────────────
    0V ─────┘   ↑
                │ Threshold
                │ Exceeded
                
SENSE (differential)
            ┌───┴─────────────────────────────
    1.15V ──┤         Above Reference
            └───┐
    0V ─────────┘
                ↑
                │
RESET Output
    ────────────┼───────────┐         ┌────────
                │           │         │
    (Low)       │           └─────────┘ (High-Z)
                │           ←────────→
                │            200ms
                │           Delay
                └──────────► Threshold Met
```

### Brownout Detection and Recovery

```
Vcc (Monitored)
    ───────┐     Vth + Hys ───────────────────
           │         │       ┌─────────────────
           │     Vth ┼───┐   │
           └─────────┼───┘   │
                     │   ↑   │
                     │   │   │ Recovery
                     │   │   │
                     ↓   │   ↓
SENSE (differential)
    ───────┐         ┌───────┬────────────────
           │  1.15V ─┤   │   │
           └─────────┘   └───┘
           
RESET Output
    ───────┐             ┌───┼─────┐      ┌────
           │             │   │     │      │
           └─────────────┘   │     └──────┘
                         ↑   │     ←─────→
                         │   │      200ms
                    Immediate│     Delay
                    Assert   └────► Recovery
```

### Watchdog Timeout and Reset

```
WDI (Watchdog Input)
    ─┐  ┐  ┐  ┐  ┐              ┐  ┐  ┐  ─
     └──┘  └──┘  └──┘            └──┘  └──┘
     ←─→←─→←─→←─→←────────────→
      OK OK OK OK   > 1.6 sec
                    NO TOGGLE!
                    
Watchdog Timer (internal)
    ─────────────────────────┬──────────────
    1.6s                     0   Counting...
    
WDO Output
    ─────────────────────────┐      ┌───────
                             └──────┘
                             ←─────→
                              200ms
                             
RESET (if WDO→RESIN)
    ─────────────────────────┐      ┌───────
                             └──────┘
                             ←─────→
                              200ms
                             
System restarts, WDI toggles resume
```

### Manual Reset Operation

```
RESIN Input
    ──────────┐                  ┌────────────
              └──────────────────┘
              ←──────────────────→
              Button Pressed & Held
              
RESET Output
    ──────────┐                  ┌──┐   ┌─────
              │                  │  │   │
              └──────────────────┘  └───┘
              ←──────────────────→  ←─→
              Follows RESIN        200ms
                                   Delay
```

---

## Package Information

### 8-Pin Plastic DIP (P Package)

**Dimensions**:
- Package width: 300 mils (7.62mm)
- Pin pitch: 100 mils (2.54mm)
- Package length: ~0.4 inches (10mm)
- Body height: ~0.2 inches (5mm)

**Pin numbering**: Counter-clockwise from top-left, viewing from top with notch at top

**Thermal resistance**: θJA ≈ 100°C/W (in free air)

### 8-Pin SOIC (D Package)

**Dimensions**:
- Package width: 150 mils (3.81mm) body
- Pin pitch: 50 mils (1.27mm)
- Package length: ~0.19 inches (4.9mm)
- Body height: ~0.06 inches (1.5mm)

**Pin numbering**: Counter-clockwise from top-left, viewing from top with pin 1 indicator

**Thermal resistance**: θJA ≈ 160°C/W (in free air)

---

## Ordering Information

### Part Number Format

```
TL7702A X P
       │ │
       │ └─ Package: P = DIP, D = SOIC
       │
       └─── Temperature: C = Commercial (0-70°C), I = Industrial (-40-85°C)
```

### Available Part Numbers

| Part Number | Temperature Range | Package | Description |
|-------------|-------------------|---------|-------------|
| TL7702ACP | 0°C to 70°C | 8-pin DIP | Commercial, plastic DIP |
| TL7702ACD | 0°C to 70°C | 8-pin SOIC | Commercial, SOIC |
| TL7702AIP | -40°C to 85°C | 8-pin DIP | Industrial, plastic DIP |
| TL7702AID | -40°C to 85°C | 8-pin SOIC | Industrial, SOIC |

---

## Related Devices and Alternatives

### Texas Instruments Family

| Device | Features | Differences from TL7702A |
|--------|----------|--------------------------|
| TL7705A | Single comparator, fixed threshold | No adjustable threshold, simpler |
| TL7709A | Dual comparator | Two independent voltage monitors |
| TL7712A | Single comparator, higher voltage | Up to 40V monitoring |
| TL7715A | Single comparator, complementary outputs | Push-pull output stage |

### Modern Alternatives

| Device | Manufacturer | Features |
|--------|--------------|----------|
| MAX6301 | Maxim/Analog Devices | Precision supervisory circuit |
| ADM809 | Analog Devices | Microprocessor supervisory circuit |
| MCP100 | Microchip | Voltage supervisor with push-pull output |
| STM1001 | STMicroelectronics | Low-power reset supervisor |

### Cross-Reference

- Maxim MAX690/MAX802 - Similar functionality with additional features
- Analog Devices ADM691/ADM693 - Battery-backup supervisor circuits
- Linear Technology LTC690/LTC691 - Microprocessor supervisory circuits

---

## Frequently Asked Questions (FAQ)

### Q1: What happens if I don't connect the WDI pin?

**A**: If WDI is left floating, the watchdog function behavior is undefined. To disable the watchdog, tie WDI to Vcc (high). To enable it, connect to a microprocessor GPIO that toggles periodically.

### Q2: Can I use TL7702A with 3.3V systems?

**A**: Yes, the TL7702A operates down to 2.7V. Set the threshold resistors for appropriate 3.3V monitoring (e.g., 3.0V threshold for 10% margin).

### Q3: What's the difference between TL7702A and TL7702B?

**A**: The "B" version typically has tighter specifications or different timing parameters. Consult the specific datasheet for your variant. This document covers TL7702A.

### Q4: How do I calculate the reset delay time?

**A**: The reset delay is fixed internally at approximately 200ms (160ms min, 240ms max). This delay applies after the SENSE threshold is exceeded or after RESIN is released.

### Q5: Can I parallel multiple RESET outputs?

**A**: Yes, since RESET is open-drain, multiple TL7702A devices (or other open-drain reset sources) can be wire-ORed together with a single pull-up resistor.

### Q6: Why does my RESET not release during power-up?

**A**: Check these possibilities:
1. SENSE threshold not properly set (check R1/R2 values)
2. Supply voltage not reaching threshold
3. RESIN being pulled low (check reset button)
4. Insufficient pull-up resistor on RESET output
5. Watchdog timeout occurring (check WDI connection)

### Q7: What's the purpose of the hysteresis?

**A**: The ~80mV hysteresis prevents oscillation of the RESET output when the supply voltage is near the threshold. Without hysteresis, noise could cause multiple reset pulses.

### Q8: Can I use TL7702A in automotive applications?

**A**: The industrial version (TL7702AI, -40°C to +85°C) is suitable for many automotive applications, but check if AEC-Q100 qualification is required for your specific use case.

---

## Specifications Summary Table

### Quick Reference

| Parameter | Value | Unit | Notes |
|-----------|-------|------|-------|
| **Power Supply** | | | |
| Operating voltage | 2.7 to 18 | V | |
| Supply current | 200 typ, 400 max | µA | Low power |
| **Voltage Monitor** | | | |
| Reference voltage | 1.15 | V | ±2% accuracy |
| Threshold accuracy | ±2 | % | Over temperature |
| Hysteresis | 80 typ | mV | Prevents oscillation |
| **Reset Output** | | | |
| Output type | Open drain | - | Requires pull-up |
| Sink current | 3 min | mA | Vol = 0.4V |
| Reset delay | 200 typ | ms | 160-240ms range |
| **Watchdog Timer** | | | |
| Timeout period | 1.6 typ | s | 1.2-2.0s range |
| Min toggle pulse | 1 | µs | Edge triggered |
| Timeout pulse width | 200 typ | ms | WDO pulse |
| **Package** | | | |
| Pin count | 8 | pins | DIP or SOIC |
| Temperature (CP) | 0 to 70 | °C | Commercial |
| Temperature (I) | -40 to 85 | °C | Industrial |

---

## Design Checklist

### Before PCB Layout
- [ ] Calculate R1/R2 for correct threshold voltage
- [ ] Verify threshold includes appropriate margin (10-15%)
- [ ] Select 1% resistors for precision applications
- [ ] Determine RESET pull-up resistor value (4.7kΩ typical)
- [ ] Decide on watchdog enable/disable (WDI connection)
- [ ] Plan manual reset button location (RESIN connection)
- [ ] Specify decoupling capacitor (0.1µF ceramic)

### PCB Layout
- [ ] Place decoupling capacitor close to Vcc/GND pins
- [ ] Route SENSE traces away from switching noise
- [ ] Use ground plane for noise immunity
- [ ] Keep RESET trace short to microprocessor
- [ ] Provide test points for SENSE voltages
- [ ] Consider LED indicator on RESET output (optional)

### Testing and Validation
- [ ] Verify Vcc supply voltage at IC
- [ ] Measure SENSE voltage differential
- [ ] Test power-on reset sequence
- [ ] Verify reset threshold voltage by lowering supply
- [ ] Test manual reset button operation
- [ ] Verify watchdog timeout (if enabled)
- [ ] Measure reset delay time
- [ ] Check RESET output pull-down voltage (< 0.4V)

---

## Revision History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | Oct 2025 | Initial documentation created | Technical Documentation |

---

## Disclaimer

This documentation is compiled from general technical knowledge of the TL7702A/TL7702ACP power supply supervisor IC. While every effort has been made to ensure accuracy, this document should not be used as a substitute for the official Texas Instruments datasheet. Always consult the manufacturer's datasheet for:

- Latest specifications and parameters
- Detailed electrical characteristics
- Package dimensions and tolerances
- Ordering information and availability
- Application examples and design guidelines
- Reliability data and quality information

**Important**: Verify all critical parameters against the official datasheet before finalizing your design.

---

## References

### Manufacturer Resources
- Texas Instruments Product Page: www.ti.com/product/TL7702A
- TL7702A Datasheet (SLVS056)
- Texas Instruments Application Notes on Power Supply Supervision
- Microprocessor Supervisory Circuits Application Guide

### Related Standards
- IEC 61000-4-11: Voltage dips, short interruptions immunity testing
- IEC 61000-4-29: Voltage dips, short interruptions on DC power ports

### Additional Reading
- "Microprocessor Supervisory Circuits" - Texas Instruments Application Report
- "Power Supply Sequencing and Supervision" - EDN Magazine
- "Watchdog Timers in Embedded Systems" - Embedded Systems Design

---

*This documentation compiled from technical knowledge of TL7702A/TL7702ACP power supply supervisor ICs. For official specifications, consult Texas Instruments datasheet SLVS056 or latest revision.*
