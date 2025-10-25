# TMS44C256/TMS44C257 Documentation

## Overview

The **TMS44C256** and **TMS44C257** are high-performance 1,048,576-bit (262,144-word × 4-bit) Dynamic Random-Access Memories manufactured using Texas Instruments' EPIC™ (Enhanced Process Implanted CMOS) technology. These DRAMs offer enhanced page mode operation (TMS44C256) and static column decode mode (TMS44C257) for high-speed memory access with low power consumption.

### Key Features

- **Memory Organization**: 262,144 words × 4 bits (1 Mbit)
- **Process Technology**: EPIC™ CMOS for high performance and low power
- **Single +5V Supply**: 10% tolerance (4.5V to 5.5V)
- **Multiple Speed Grades**: -10, -12, and -15 (100ns, 120ns, 150ns access times)
- **Enhanced Page Mode** (TMS44C256): CAS-Before-RAS refresh capability
- **Static Column Decode Mode** (TMS44C257): High-speed random column access
- **Long Refresh Period**: 512-cycle refresh in 8ms maximum
- **3-State Unlatched Output**: Direct TTL compatibility, no pull-up resistor required
- **Low Power Consumption**: Standby current typically 3mA
- **Temperature Range**: 0°C to 70°C operating free-air temperature

### Part Numbers

- **TMS44C256-10**: 100ns RAS access time, 25ns CAS access time, 190ns cycle time
- **TMS44C256-12**: 120ns RAS access time, 30ns CAS access time, 220ns cycle time
- **TMS44C256-15**: 150ns RAS access time, 40ns CAS access time, 260ns cycle time

### Package Options

- **N Package**: 20-pin 300-mil-wide DIP (Dual In-line Package)
- **DJ Package**: 20-pin surface mount package (75% length of N package)
- **SO/J Package**: 20/26-lead surface mount package

---

## Pin Configuration

### 20-Pin DIP Package (N Package)

```
           TMS44C256/TMS44C257
               (TOP VIEW)
        
    DQ1  1 ├──────┤ 20  Vss
    DQ2  2 │      │ 19  DQ4
     W   3 │      │ 18  DQ3
    RAS  4 │      │ 17  CAS
     A0  5 │      │ 16  G
     A2  6 │      │ 15  A8
     A1  7 │      │ 14  A7
    Vcc  8 │      │ 13  A6
     A3  9 │      │ 12  A5
     TF 10 └──────┘ 11  A4
```

### Pin Descriptions

| Pin | Symbol | Type | Description |
|-----|--------|------|-------------|
| 1 | DQ1 | I/O | Data In/Data Out bit 1 |
| 2 | DQ2 | I/O | Data In/Data Out bit 2 |
| 3 | W | Input | Write Enable (active low) |
| 4 | RAS | Input | Row-Address Strobe (active low) |
| 5, 6, 7 | A0-A2 | Input | Address inputs (multiplexed row/column) |
| 8 | Vcc | Power | +5V Supply |
| 9 | A3 | Input | Address input (multiplexed row/column) |
| 10 | TF | Input | Test Function (leave open or ≤Vcc during normal operation) |
| 11, 12, 13 | A4-A6 | Input | Address inputs (multiplexed row/column) |
| 14, 15 | A7-A8 | Input | Address inputs (multiplexed row/column) |
| 16 | G | Input | Data-Output Enable (active low) |
| 17 | CAS | Input | Column-Address Strobe (active low) |
| 18, 19 | DQ3-DQ4 | I/O | Data In/Data Out bits 3 and 4 |
| 20 | Vss | Ground | Ground (0V) |

---

## Pin Functions

### Address Inputs (A0-A8)

- **9-bit multiplexed address inputs**
- **Row Address**: Latched by falling edge of RAS
- **Column Address**: Latched by falling edge of CAS (or CAS/W on TMS44C257)
- **Total addressing**: 9 row bits + 9 column bits = 262,144 locations
- Must be stable on or before falling edges of RAS and CAS

### Row-Address Strobe (RAS)

- **Chip enable function**: Activates sense amplifiers and row decoder
- **Active low signal**
- **Row address latching**: Falling edge of RAS latches row address (A0-A8)
- **Timing critical**: Controls precharge, refresh, and cycle timing
- Must return high for minimum precharge time (80ns/-10, 100ns/-12, 120ns/-15)

### Column-Address Strobe (CAS)

- **Column select function**: Activates output buffer and column decoder
- **Active low signal**
- **TMS44C256**: Column addresses latched on falling edge of CAS
- **TMS44C257**: Column addresses latched on write cycles only (with later of CAS or W)
- **Page mode**: CAS can cycle multiple times while RAS remains low

### Write Enable (W)

- **Read/Write mode control**
  - **High**: Read mode (data input disabled)
  - **Low**: Write mode (data output disabled or high-Z if early write)
- **TTL compatible**: Can be driven directly without pull-up resistor
- **Early write**: W low before CAS (output remains high-Z)
- **Delayed write**: CAS low before W (read-modify-write possible)
- **TMS44C257**: Latches column address on write cycles

### Output Enable (G)

- **3-state output control**
  - **High**: Output buffers in high-impedance state
  - **Low**: Output buffers active (if RAS and CAS also low)
- **Fast output disable**: Can disable outputs independent of CAS
- **Read-modify-write**: Bring G high before applying write data
- **Output remains active**: Until G or CAS goes high

### Data In/Out (DQ1-DQ4)

- **Bidirectional 4-bit data bus**
- **Read operation**: Data valid after access time, while CAS and G are low
- **Write operation**: Data strobed by CAS (early write) or W (delayed write)
- **3-state outputs**: Direct TTL compatibility, fanout of 2 Series 74 TTL loads
- **Data polarity**: Data out same polarity as data in

### Test Function (TF)

- **Reserved for test purposes**
- **Normal operation**: Leave disconnected or bias at Vcc or below
- **Do not exceed Vcc voltage**

---

## Memory Organization

### Address Multiplexing

```
Bit Position:  17 16 15 14 13 12 11 10  9  8  7  6  5  4  3  2  1  0
              ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
Row Address:  │  │  │  │  │  │  │  │  │ A8│ A7│ A6│ A5│ A4│ A3│ A2│ A1│ A0│
              └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘
Column Address│  │  │  │  │  │  │  │  │ A8│ A7│ A6│ A5│ A4│ A3│ A2│ A1│ A0│
              └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘
                                        512 rows × 512 columns
```

- **Total memory cells**: 262,144 × 4 bits = 1,048,576 bits
- **Row addressing**: 512 rows (A0-A8 = 9 bits)
- **Column addressing**: 512 columns (A0-A8 = 9 bits)
- **Data width**: 4 bits (DQ1-DQ4)

---

## Functional Block Diagram

```
                  ┌─────────────────────────────────────────┐
   A0-A8 ────────►│  ROW ADDRESS BUFFERS (9)                │
        (Row)     └──────────┬──────────────────────────────┘
                             │
                             ▼
        ┌────────────────────────────────────────────────────┐
        │                                                    │
        │  256K ARRAY  ◄──► ROW DECODE ◄──► 256K ARRAY     │
        │             SENSE AMPLIFIERS                       │
        └────────────────┬───────────────────────────────────┘
                         │
                         ▼ (512 sense amps)
        ┌────────────────────────────────────────────────────┐
   A0-A8 ────────►│  COLUMN ADDRESS BUFFERS (9)              │
       (Column)   └──────────┬───────────────────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  COLUMN DECODE  │
                    │   (1 of 512)    │
                    └────────┬─────────┘
                             │
                             ▼
        ┌────────────────────────────────────────────────────┐
        │  I/O GATING AND SENSE AMPLIFIERS (4 of 512)       │
        └────────┬───────────────────────────┬───────────────┘
                 │                           │
                 ▼                           ▼
         ┌──────────────┐           ┌──────────────┐
         │  DATA IN     │           │  DATA OUT    │
         │  BUFFERS (4) │           │  BUFFERS (4) │
         └──────┬───────┘           └──────┬───────┘
                │                           │
             DQ1-DQ4                     DQ1-DQ4
                (Write)                    (Read)

     ┌──────────────────────────────────────────────┐
     │  TIMING AND CONTROL                          │
     │  - RAS/CAS Control Logic                     │
     │  - Refresh Counter                           │
     │  - Write Enable Logic                        │
     │  - Output Enable Logic                       │
     └──────────────────────────────────────────────┘
        ▲    ▲    ▲    ▲
        │    │    │    │
       RAS  CAS   W    G
```

---

## Operating Modes

### 1. Enhanced Page Mode (TMS44C256)

**Description**: Allows faster memory access by keeping the same row address while selecting random column addresses. The time for row-address setup/hold and address multiplex is eliminated.

**Operation**:
- RAS remains low while CAS cycles multiple times
- Column address buffers activated on falling edge of RAS
- Buffers act as transparent latches while CAS is high
- Column addresses latched on falling edge of CAS
- Data retrieval begins as soon as column address is valid
- Can access all 512 columns without intervening RAS cycles

**Advantages**:
- Higher data bandwidth than conventional page mode
- Access time determined by ta(C) or ta(CA), whichever is later
- If column address valid when CAS goes high, next access time determined by ta(C) or ta(CP)

**Timing**:
```
RAS  ────┐                                              ┌────
         └──────────────────────────────────────────────┘
         
CAS  ─────────┐     ┌────┐     ┌────┐     ┌────┐     ┌─────
              └─────┘    └─────┘    └─────┘    └─────┘
              
Addr ═══╤ROW╪═╤COL1╪═╤COL2╪═╤COL3╪═╤COL4╪═════════════
        └────┘  └────┘  └────┘  └────┘  └────┘
        
Data ═══════════╪OUT1╪═╪OUT2╪═╪OUT3╪═╪OUT4╪═════════════
```

### 2. Static Column Decode Mode (TMS44C257)

**Description**: Allows high-speed read, write, or read-modify-write by reducing the number of required signal transitions. After first access, maintain CAS low and change only the column address.

**Operation**:
- First bit accessed in normal manner (RAS and CAS cycling)
- After first access, keep CAS low
- Subsequent column address changes produce valid data at ta(CA)
- Addresses are latched during write operation
- At completion of write, addresses become unlatched
- Column addresses latched only on write cycles (with later of CAS or W)

**Advantages**:
- Reduced signal setup/hold/transition timings
- Fast random column access within same row
- Efficient for read-modify-write operations

**Timing**:
```
RAS  ────┐                                              ┌────
         └──────────────────────────────────────────────┘
         
CAS  ─────────┐                                         ┌────
              └─────────────────────────────────────────┘
              
Addr ═══╤ROW╪═╤COL1╪╤COL2╪╤COL3╪╤COL4╪═════════════════
        └────┘  └────┘└────┘└────┘└────┘
        
Data ═══════════╪D1╪══╪D2╪══╪D3╪══╪D4╪═══════════════════
```

### 3. Read Cycle

**Standard Read Operation**:
1. Apply row address (A0-A8)
2. Assert RAS low (latches row address)
3. Apply column address (A0-A8)
4. Assert CAS low (latches column address)
5. Assert G low (enables output buffers)
6. Data becomes valid after access time
7. Data remains valid while CAS and G are low

**Access Time Options**:
- ta(R): Access time from RAS low = 100/120/150ns
- ta(C): Access time from CAS low = 25/30/40ns
- ta(CA): Access time from column address = 45/55/70ns
- ta(G): Access time from G low = 25/30/40ns

**Read Cycle Timing**:
```
RAS  ────┐                       ┌────
         └───────────────────────┘
         
CAS  ──────────┐           ┌──────────
               └───────────┘
               
G    ──────────┐           ┌──────────
               └───────────┘
               
Addr ═══╤ ROW ╪═╤ COL ╪═══════════════
        └──────┘ └─────┘
        
Data ═════════════╪VALID╪══════════════
                  └─────┘
```

### 4. Write Cycle

**Early Write** (W low before CAS):
1. Apply row address and assert RAS low
2. Assert W low (selects write mode)
3. Apply column address
4. Assert CAS low (latches column address and data)
5. Output buffer remains in high-Z state throughout cycle
6. G can remain low during entire cycle

**Delayed Write** (CAS low before W):
1. Apply row address and assert RAS low
2. Apply column address and assert CAS low
3. Assert G high (disables output, satisfies tq(GHD))
4. Assert W low (latches write data)
5. Allows read-modify-write operation

**Read-Modify-Write**:
1. Start with read cycle (CAS and G low)
2. Read data becomes valid
3. Bring G high to disable output
4. Apply new data to DQ pins
5. Assert W low to write new data
6. Same row and column address maintained

### 5. Refresh Cycles

**RAS-Only Refresh**:
- Hold CAS high (inactive)
- Apply row address (A0-A8)
- Cycle RAS low-high
- Refreshes all bits in selected row
- Output buffers remain in high-Z state (power saving)
- Must refresh all 512 rows every 8ms

**CAS-Before-RAS Refresh**:
- Assert CAS low before RAS
- Timing requirement: td(CLRL)R
- Hold CAS low after RAS falls: td(RLCH)R
- Internal refresh counter generates row address
- External address inputs ignored
- CAS can remain low while cycling RAS for successive refreshes
- Automatic refresh address incrementing

**Hidden Refresh** (TMS44C256):
- Maintain valid data at output during refresh
- Hold CAS at VIL after read operation
- Cycle RAS after precharge period
- Similar to RAS-only refresh but output remains valid
- Useful for maintaining data output during refresh operations

**Refresh Requirements**:
- **512 rows** must be refreshed
- **Maximum refresh interval**: 8ms
- **Refresh period**: Each row every 8ms max
- **Minimum time between refreshes**: tc(rd) = 190/220/260ns

---

## Electrical Characteristics

### Absolute Maximum Ratings

| Parameter | Rating | Unit |
|-----------|--------|------|
| Voltage on any pin relative to Vss | -1.0 to +7.0 | V |
| Operating free-air temperature | 0 to 70 | °C |
| Storage temperature | -55 to 150 | °C |

### DC Electrical Characteristics

**Over Recommended Operating Conditions (Vcc = 5V ±10%, TA = 0°C to 70°C)**

| Parameter | Symbol | Min | Typ | Max | Unit | Conditions |
|-----------|--------|-----|-----|-----|------|------------|
| High-level input voltage | VIH | 2.4 | - | - | V | All inputs |
| Low-level input voltage | VIL | - | - | 0.4 | V | All inputs |
| High-level output voltage | VOH | 2.4 | - | - | V | IOH = -2mA |
| Low-level output voltage | VOL | - | - | 0.4 | V | IOL = 4mA |
| Input leakage current | ILI | - | - | ±10 | µA | 0V ≤ VIN ≤ Vcc |
| Output leakage current | ILO | - | - | ±10 | µA | 0V ≤ VOUT ≤ Vcc |

### Power Supply Current

| Parameter | Symbol | TMS44C25_-10 | TMS44C25_-12 | TMS44C25_-15 | Unit | Conditions |
|-----------|--------|--------------|--------------|--------------|------|------------|
| Operating current (read/write) | ICC(rdW) | 70 | 60 | 55 | mA | tc(rdW) = Min, RAS/CAS cycling |
| Standby current | ICC3 | - | - | 3 (typ) | mA | RAS/CAS high, VIH = 2.4V |
| Page mode current | ICC4 | 45 | 35 | 30 | mA | RAS low, CAS cycling |
| Static column current | ICC5 | 45 | 35 | 30 | mA | RAS low, CAS cycling |
| Average refresh current | ICC2 | 65 | 55 | 50 | mA | tc(rdW) = Min, CAS high |

### Capacitance

**At f = 1MHz, Vcc = 5.0V, TA = 25°C**

| Parameter | Symbol | Max | Unit |
|-----------|--------|-----|------|
| Input capacitance, address | CI(A) | 6 | pF |
| Input capacitance, strobe | CI(RAS,CAS) | 7 | pF |
| Input capacitance, write enable | CI(W) | 7 | pF |
| Output capacitance | CO | 7 | pF |

---

## AC Characteristics and Timing

### Access Time Specifications

| Parameter | Symbol | TMS44C25_-10 | TMS44C25_-12 | TMS44C25_-15 | Unit |
|-----------|--------|--------------|--------------|--------------|------|
| Access time from RAS low | ta(R) / tRAC | 100 | 120 | 150 | ns |
| Access time from CAS low | ta(C) / tCAC | 25 | 30 | 40 | ns |
| Access time from column address | ta(CA) / tCAA | 45 | 55 | 70 | ns |
| Access time from G low | ta(G) / tGAC | 25 | 30 | 40 | ns |
| Access time from column precharge | ta(CP) | 50 | 60 | 78 | ns |
| Access time from W high (static column) | ta(WHQ) | 30 | 35 | 40 | ns |
| Output disable time after CAS high | tdis(CH) / tOFF | 0-25 | 0-30 | 0-35 | ns |
| Output disable time after G high | tdis(G) / tGOFF | 0-25 | 0-30 | 0-35 | ns |

### Cycle Time Specifications

| Parameter | Symbol | TMS44C25_-10 | TMS44C25_-12 | TMS44C25_-15 | Unit |
|-----------|--------|--------------|--------------|--------------|------|
| Read cycle time | tc(rd) / tRC | 190 | 220 | 260 | ns |
| Write cycle time | tc(wr) / tWC | 190 | 220 | 260 | ns |
| Read-write/read-modify-write cycle time | tc(rdW) / tRWC | 220 | 255 | 305 | ns |
| Page-mode read or write cycle time | tc(P) / tPC | 55 | 65 | 80 | ns |
| Page-mode read-modify-write cycle time | - | 90 | 100 | 125 | ns |

### RAS Timing

| Parameter | Symbol | TMS44C25_-10 | TMS44C25_-12 | TMS44C25_-15 | Unit |
|-----------|--------|--------------|--------------|--------------|------|
| RAS precharge time | tw(RH) / tRP | 80 | 100 | 120 | ns |
| RAS pulse width (non-page mode) | tw(RL) / tRAS | 100-10,000 | 120-10,000 | 150-10,000 | ns |
| RAS pulse width (page mode) | tw(RL)P / tRASP | 100-100,000 | 120-100,000 | 150-100,000 | µs |

### CAS Timing

| Parameter | Symbol | TMS44C25_-10 | TMS44C25_-12 | TMS44C25_-15 | Unit |
|-----------|--------|--------------|--------------|--------------|------|
| CAS precharge time | tw(CH) / tCP | 25 | 30 | 40 | ns |
| CAS pulse width | tw(CL) / tCAS | 25 | 25 | 25 | ns |

### Address Timing

| Parameter | Symbol | TMS44C25_-10 | TMS44C25_-12 | TMS44C25_-15 | Unit |
|-----------|--------|--------------|--------------|--------------|------|
| Row-address setup time before RAS | tsu(RA) / tASR | 0 | 0 | 0 | ns |
| Row-address hold time from RAS | th(RA) / tRAH | 15 | 20 | 25 | ns |
| Column-address setup before CAS | tsu(CA) / tASC | 0 | 0 | 0 | ns |
| Column-address hold from CAS | th(CA) / tCAH | 15 | 16 | 20 | ns |

### Write Timing

| Parameter | Symbol | TMS44C25_-10 | TMS44C25_-12 | TMS44C25_-15 | Unit |
|-----------|--------|--------------|--------------|--------------|------|
| Write pulse duration | tw(WL) / tWP | 40 | 45 | 55 | ns |
| Data setup before W low | tsu(D) / tDS | 0 | 0 | 0 | ns |
| Data hold from W high | th(DW) / tDH | 40 | 45 | 55 | ns |
| W-low setup before CAS low (early write) | tsu(WCL) / tCWL | 25 | 30 | 40 | ns |
| W-low setup before RAS high | tsu(WRH) / tRWL | 40 | 50 | 60 | ns |

---

## Timing Diagrams

### Read Cycle Timing

```
         |<------------ tc(rd) ------------>|
         |                                   |
RAS  ────┐     |<-tw(RL)->|                 ┌────
         └───────────────────────────────────┘
         |←tsu(RA)→|     |←th(RA)→|
Addr ════╪═══ ROW ═╪═════╪═ COL ══╪═══════════════
         |         |     |←tsu(CA)→|←th(CA)→|
         |         |     |         |        |
CAS  ────────────────────┐   |<-tw(CL)->|  ┌────────
                         └───────────────────┘
         |              |←ta(C)→|         |
         |              |       ↓         |
G    ────────────────────┐      |         ┌─────────
                         └──────────────────┘
         |              |←ta(G)→|         |
         |←────ta(R)────→|       ↓         |
         |               |      ↓         |
Data ════════════════════╪═══ VALID ══════╪══════════
                         |←────────────────→|
                         |                 |←tdis(CH)→|
```

### Early Write Cycle Timing

```
         |<------------ tc(wr) ------------>|
         |                                   |
RAS  ────┐                                   ┌────
         └───────────────────────────────────┘
         
Addr ════╪═══ ROW ═╪═════╪═ COL ══╪═══════════════
         
W    ────────┐                              ┌────
             └──────────────────────────────┘
             |←tsu(WCL)→|    |<-tw(WL)->|   |
CAS  ────────────────────┐                  ┌────
                         └──────────────────┘
                         |←tsu(D)→|←th(DW)→|
                         |        ↓         |
Data ════════════════════╪═══ INPUT ════════╪═══════
```

### Page Mode Read Timing (Enhanced Page Mode - TMS44C256)

```
RAS  ────┐                                              ┌────
         └──────────────────────────────────────────────┘
         |<----------------- tw(RL)P ------------------>|

Addr ════╪ ROW ╪═╪ C0 ╪═╪ C1 ╪═╪ C2 ╪═╪ C3 ╪════════════

CAS  ─────────────┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──────────
                  └──┘  └──┘  └──┘  └──┘  └──┘
         |<-tc(P)->|<-tc(P)->|<-tc(P)->|<-tc(P)->|

Data ═════════════╪D0╪═╪D1╪═╪D2╪═╪D3╪═══════════════════
                  |←ta(C)→|←ta(CP)→|
```

### Static Column Mode Timing (TMS44C257)

```
RAS  ────┐                                              ┌────
         └──────────────────────────────────────────────┘

Addr ════╪ ROW ╪═╪ C0 ╪╪ C1 ╪╪ C2 ╪╪ C3 ╪════════════════
                  ↓    ↓     ↓     ↓
CAS  ─────────────┐                                     ┌────
                  └─────────────────────────────────────┘
                  
Data ═════════════╪D0╪══╪D1╪══╪D2╪══╪D3╪══════════════════
                  |←ta(C)→|←ta(CA)→|←ta(CA)→|
```

### CAS-Before-RAS Refresh Timing

```
         |<------- tc(refresh) ------->|
         |                              |
CAS  ────┐                              ┌────
         └──────────────────────────────┘
         |←td(CLRL)R→|                  |
         |           ↓                  |
RAS  ───────────────┐                   ┌────
                    └───────────────────┘
         |          |←tw(RL)→|          |
         |          |         |←td(RLCH)R→|
         |          |         |          |
Addr ════════════════ DON'T CARE ════════════
         (Internal refresh counter used)
```

### Read-Modify-Write Cycle Timing

```
         |<----------- tc(rdW) ----------->|
         |                                  |
RAS  ────┐                                  ┐────
         └──────────────────────────────────┘

CAS  ─────────┐                            ┌────
              └────────────────────────────┘
                |<------- read ----->|<-write->|
G    ──────────┐           ┌────────────────────
               └───────────┘         
               |←ta(G)→|   |←tq(GHD)→|
               |       ↓   |         |
W    ──────────────────────┐         ┌─────────
                           └─────────┘
                           |←tw(WL)→|
Data ══════════╪═ READ ═══╪═╪ WRITE ╪══════════
               (Output)     (Input)
```

---

## Application Information

### Power-Up Sequence

**Requirements for proper device operation:**

1. **Initial pause**: 200µs after power reaches full Vcc level
2. **Initialization cycles**: Minimum of 8 initialization cycles (any cycle type)
3. **Purpose**: Allows internal circuitry to stabilize and refresh counter to initialize

**Power-Up Procedure**:
```
1. Apply Vcc and wait 200µs minimum
2. Perform 8 RAS cycles (can be dummy cycles)
3. Begin normal operation
```

### Refresh Strategy

**Refresh Requirements**:
- **512 rows** total (A0-A8 = 0 to 511)
- **Maximum period**: 8ms (each row must be refreshed within 8ms)
- **Minimum cycle time**: 190ns/220ns/260ns between refreshes

**Refresh Methods**:

1. **RAS-Only Refresh**:
   - Lowest power consumption
   - External address counter required
   - CAS remains high
   - Example: Refresh during vertical blanking or idle periods

2. **CAS-Before-RAS Refresh**:
   - Internal address counter (no external counter needed)
   - Automatic address incrementing
   - CAS can remain low for successive refreshes
   - Simplest implementation

3. **Hidden Refresh**:
   - Maintains valid output during refresh
   - Useful for video memory applications
   - Slightly higher power consumption
   - Requires precise timing control

**Refresh Controller Options**:
- Texas Instruments SN74ALS6301 DRAM Controller
- Texas Instruments SN74ALS6302 DRAM Controller
- Custom logic with timer/counter

### Memory System Design

**Single Chip (262,144 × 4 bits)**:
```
Address Bus       Data Bus
A0-A8 (Row)       DQ1-DQ4
A0-A8 (Col)       (4 bits)
    ↓                ↓
┌───────────────────────┐
│    TMS44C256/-257     │
│                       │
│  262,144 × 4 DRAM    │
└───────────────────────┘
    ↑    ↑    ↑    ↑
   RAS  CAS   W    G
```

**Byte-Wide Memory (262,144 × 8 bits)**:
```
        A0-A8              DQ1-DQ4      DQ1-DQ4
          ↓                   ↓            ↓
    ┌──────────────┐     ┌──────┐    ┌──────┐
    │  Address     │────►│ DRAM │    │ DRAM │
    │  Multiplexer │     │  #0  │    │  #1  │
    └──────────────┘     └───┬──┘    └───┬──┘
         ↑                   │            │
     A0-A17                  └─────┬──────┘
                                   ↓
                              D0-D7 (8-bit data)
                              
    RAS, CAS, W, G shared between both chips
```

**Word-Wide Memory (262,144 × 16 bits)**:
```
Four TMS44C256/-257 chips for 16-bit data width
Common RAS, CAS, W, G control signals
```

### Design Considerations

**Power Supply**:
- **Voltage**: 5V ±10% (4.5V to 5.5V)
- **Decoupling**: 0.1µF ceramic capacitor at each device
- **Bulk capacitance**: 10µF-100µF per 8-16 devices
- **Placement**: Decoupling capacitors as close as possible to Vcc/Vss pins

**Signal Integrity**:
- **Address lines**: Minimize capacitive loading, use buffers for >8 chips
- **RAS/CAS timing**: Critical for proper operation, use low-skew drivers
- **Trace length matching**: Especially important for page-mode operation
- **Ground plane**: Continuous ground plane recommended for noise immunity

**Thermal Considerations**:
- **Operating current**: 55-70mA maximum during read/write
- **Standby current**: 3mA typical when inactive
- **Power dissipation**: ~275mW maximum (55mA × 5V) per chip
- **Package thermal resistance**: θJA ~80°C/W (DIP), ~100°C/W (SO)

**Timing Margins**:
- **Address setup/hold**: Ensure minimum times are met
- **RAS/CAS skew**: Minimize to avoid timing violations
- **Temperature effects**: Specifications guaranteed over 0-70°C range
- **Voltage effects**: Performance varies with Vcc, worst case at 4.5V

### Enhanced Page Mode vs. Static Column Mode

| Feature | TMS44C256 (Enhanced Page) | TMS44C257 (Static Column) |
|---------|---------------------------|---------------------------|
| **Mode** | CAS cycles while RAS low | CAS remains low, address changes |
| **Column latch** | On falling edge of CAS | On write cycles only |
| **Access time** | ta(C) or ta(CP) | ta(CA) after address change |
| **Best for** | Sequential/burst access | Random column access |
| **Complexity** | Requires CAS toggling | Simpler control logic |
| **Read-modify-write** | Requires CAS/W coordination | Simplified W toggling |
| **Typical application** | Video frame buffers | Cache memory, random I/O |

### Compatibility

**Pin Compatible With**:
- Industry-standard 256K×4 DRAMs
- Similar organization JEDEC standard parts

**Controller Compatible**:
- TI SN74ALS6301 DRAM Controller
- TI SN74ALS6302 DRAM Controller
- Standard DRAM controllers with page mode support

**System Compatibility**:
- TTL logic levels (no pull-up resistors required)
- Direct connection to most microprocessors
- Standard DRAM timing compatible

---

## Logic Symbol (IEEE Std 91-1984)

```
                    256K × 4 RAM
                  ┌─────────────┐
        A0-A8 ───►│20[ROW]      │
   (Row Addr)     │             │
                  │23[REFRESH   │
        A0-A8 ───►│21[COL]  ROW]│
   (Col Addr)     │             │
                  │24[PWR DWN]  │
          RAS ───►│23[          │
                  │22           │
          CAS ───►│24           │
                  │25[EN        │
            W ───►│20,21[       │
                  │             │
            G ───►│17[          │
                  │21[          │
                  │             │
      DQ1-DQ4 ◄──►│2-19         │
                  │0-262,143    │
                  └─────────────┘
```

---

## Specifications Summary

### Speed Grade Comparison Table

| Parameter | TMS44C25_-10 | TMS44C25_-12 | TMS44C25_-15 | Unit | Notes |
|-----------|--------------|--------------|--------------|------|-------|
| **Access Times** | | | | | |
| ta(R) - RAS access | 100 | 120 | 150 | ns | Row-to-data |
| ta(C) - CAS access | 25 | 30 | 40 | ns | Column-to-data |
| ta(CA) - Address access | 45 | 55 | 70 | ns | Col addr-to-data |
| ta(G) - Output enable | 25 | 30 | 40 | ns | G-to-data |
| **Cycle Times** | | | | | |
| tc(rd) - Read cycle | 190 | 220 | 260 | ns | Min RAS cycle |
| tc(wr) - Write cycle | 190 | 220 | 260 | ns | Min RAS cycle |
| tc(rdW) - RMW cycle | 220 | 255 | 305 | ns | Read-modify-write |
| tc(P) - Page cycle | 55 | 65 | 80 | ns | CAS-to-CAS |
| **Precharge/Hold** | | | | | |
| tw(RH) - RAS precharge | 80 | 100 | 120 | ns | RAS high time |
| tw(CH) - CAS precharge | 25 | 30 | 40 | ns | CAS high time |
| **Power** | | | | | |
| ICC(rdW) - Operating | 70 | 60 | 55 | mA | Active cycles |
| ICC3 - Standby | 3 (typ) | 3 (typ) | 3 (typ) | mA | RAS/CAS high |
| ICC4 - Page mode | 45 | 35 | 30 | mA | Page cycling |

### Memory Specifications

| Parameter | Value | Unit | Notes |
|-----------|-------|------|-------|
| Organization | 262,144 × 4 | words × bits | 1 Mbit total |
| Address lines | 9 × 2 (multiplexed) | bits | Row + Column |
| Data width | 4 | bits | DQ1-DQ4 |
| Row count | 512 | rows | A0-A8 |
| Column count | 512 | columns | A0-A8 |
| Refresh rows | 512 | rows | All rows |
| Refresh period | 8 | ms | Maximum interval |
| Refresh time per row | ≤15.625 | µs | 8ms / 512 rows |
| Power-up delay | 200 | µs | Before initialization |
| Initialization cycles | 8 | cycles | Minimum required |

---

## Ordering Information

### Part Number Format

```
TMS44C25X-YY
         │   │
         │   └─ Speed grade: 10, 12, 15
         │
         └───── Variant: 6 = Enhanced Page Mode
                         7 = Static Column Decode Mode
```

### Available Part Numbers

| Part Number | Description | Access Time | Package |
|-------------|-------------|-------------|---------|
| TMS44C256-10N | Enhanced page mode, 100ns | ta(R)=100ns, ta(C)=25ns | 20-pin DIP |
| TMS44C256-12N | Enhanced page mode, 120ns | ta(R)=120ns, ta(C)=30ns | 20-pin DIP |
| TMS44C256-15N | Enhanced page mode, 150ns | ta(R)=150ns, ta(C)=40ns | 20-pin DIP |
| TMS44C257-10N | Static column mode, 100ns | ta(R)=100ns, ta(C)=25ns | 20-pin DIP |
| TMS44C257-12N | Static column mode, 120ns | ta(R)=120ns, ta(C)=30ns | 20-pin DIP |
| TMS44C257-15N | Static column mode, 150ns | ta(R)=150ns, ta(C)=40ns | 20-pin DIP |

**Surface mount packages**: Replace "N" suffix with "DJ" for 20-pin surface mount or "J" for SO package

---

## Document Information

- **Component**: TMS44C256, TMS44C257
- **Manufacturer**: Texas Instruments
- **Type**: 262,144-word × 4-bit Dynamic Random-Access Memory
- **Technology**: EPIC™ CMOS
- **Document Source**: TMS44C256.PDF (32 pages, extracted via OCR)
- **Original Publication**: June 1986 (Revised May 1988)

---

## Abbreviations and Definitions

| Term | Definition |
|------|------------|
| DRAM | Dynamic Random-Access Memory |
| EPIC™ | Enhanced Process Implanted CMOS (TI trademark) |
| RAS | Row-Address Strobe |
| CAS | Column-Address Strobe |
| RMW | Read-Modify-Write |
| DIP | Dual In-line Package |
| SO/SOJ | Small Outline (J-lead) Package |
| ta | Access time |
| tc | Cycle time |
| tw | Pulse width time |
| tsu | Setup time |
| th | Hold time |
| tdis | Disable time |
| VIH | High-level input voltage |
| VIL | Low-level input voltage |
| VOH | High-level output voltage |
| VOL | Low-level output voltage |
| ICC | Power supply current |

---

## Notes

1. **EPIC™** is a trademark of Texas Instruments Incorporated
2. All timing specifications assume a load capacitance of 5 pF
3. All cycle times assume tr/tf (rise/fall times) = 5ns
4. Maximum RAS low time in non-page mode = 10,000ns (10µs)
5. Maximum RAS low time in page mode = 100,000ns (100ms)
6. Output may transition from high impedance to an invalid data state prior to specified access time
7. Specifications are guaranteed over full voltage and temperature range (Vcc = 5V ±10%, TA = 0-70°C)
8. CAS-before-RAS refresh requires CAS low before RAS by td(CLRL)R minimum
9. Test Function (TF) pin must remain at or below Vcc during normal operation

---

## References

- TI EPIC™ Process Technology
- IEEE Std 91-1984 (Logic Symbols)
- IEC Publication 617-12 (Logic Symbols)
- TI Application Note: "Designing with CMOS DRAMs"
- TI Data Book: "Memory Products"
- Related Products: SN74ALS6301, SN74ALS6302 DRAM Controllers

---

*This documentation compiled from TMS44C256.PDF datasheet via OCR extraction.*
