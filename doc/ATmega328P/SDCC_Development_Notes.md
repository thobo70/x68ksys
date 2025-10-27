# ATmega328P Development with SDCC
## Bare-Metal Programming Guide

---

## SDCC Toolchain for AVR

### SDCC Overview

**SDCC** (Small Device C Compiler) is an open-source, retargetable C compiler supporting multiple 8-bit architectures including AVR.

**⚠️ Important Note**: SDCC's AVR support is **experimental** and not as mature as avr-gcc. For production AVR development, **avr-gcc** is the industry standard and recommended toolchain.

**Better Alternative**: **avr-gcc** + **avr-libc** (GNU toolchain)
- Fully mature and tested
- Extensive AVR optimization
- Complete avr-libc library
- Better code generation for AVR
- Industry standard for AVR development

---

## Recommended AVR Toolchain (avr-gcc)

### Installation

**Debian/Ubuntu:**
```bash
sudo apt-get install gcc-avr avr-libc binutils-avr avrdude
```

**Fedora/RHEL:**
```bash
sudo dnf install avr-gcc avr-libc avr-binutils avrdude
```

**Arch Linux:**
```bash
sudo pacman -S avr-gcc avr-libc avr-binutils avrdude
```

**macOS (Homebrew):**
```bash
brew tap osx-cross/avr
brew install avr-gcc avr-libc avrdude
```

**Windows:**
- Download and install **WinAVR** or **Atmel Studio**
- Or use **MSYS2** with avr-gcc packages

### Toolchain Components

| Tool | Purpose |
|------|---------|
| **avr-gcc** | C/C++ compiler optimized for AVR |
| **avr-libc** | Standard C library for AVR with hardware access |
| **avr-binutils** | Assembler, linker, objcopy, objdump |
| **avrdude** | Programmer/uploader for AVR chips |
| **avr-gdb** | Debugger (optional) |

---

## Memory Map (ATmega328P)

**✅ Source: ATmega328P Datasheet, Figure 8-3**

### Data Memory Layout

```
Address Range     | Size      | Description
------------------|-----------|--------------------------------
0x0000 - 0x001F   | 32 bytes  | CPU General Purpose Registers (R0-R31)
0x0020 - 0x005F   | 64 bytes  | I/O Registers (mapped to memory)
0x0060 - 0x00FF   | 160 bytes | Extended I/O Registers
0x0100 - 0x08FF   | 2048 bytes| Internal SRAM (ATmega328P)
```

**Total SRAM**: 2048 bytes (2 KB)

### Program Memory (Flash)

```
Address Range     | Size      | Description
------------------|-----------|--------------------------------
0x0000 - 0x7FFF   | 32 KB     | Program Flash Memory (16K words)
```

**Flash Organization**: 
- Word-addressable (16-bit wide)
- Byte-addressable in some contexts
- Boot section configurable (256-4096 bytes)

### EEPROM

```
Address Range     | Size      | Description
------------------|-----------|--------------------------------
0x000 - 0x3FF     | 1 KB      | Non-volatile data storage
```

---

## Register Access in C

### Direct Register Access

AVR registers are memory-mapped and can be accessed directly:

```c
#include <avr/io.h>

// Set PB5 as output (Built-in LED on Arduino Uno)
DDRB |= (1 << PB5);

// Turn LED on
PORTB |= (1 << PB5);

// Turn LED off
PORTB &= ~(1 << PB5);

// Toggle LED
PORTB ^= (1 << PB5);

// Read input from PD2
if (PIND & (1 << PD2)) {
    // PD2 is high
}
```

### Register Definitions

**Port Configuration Registers:**

| Register | Address | Purpose |
|----------|---------|---------|
| **DDRB**  | 0x24 | Data Direction Register Port B (0=input, 1=output) |
| **PORTB** | 0x25 | Port B Data Register (write to output pins) |
| **PINB**  | 0x23 | Port B Input Pins (read input pins) |
| **DDRC**  | 0x27 | Data Direction Register Port C |
| **PORTC** | 0x28 | Port C Data Register |
| **PINC**  | 0x26 | Port C Input Pins |
| **DDRD**  | 0x2A | Data Direction Register Port D |
| **PORTD** | 0x2B | Port D Data Register |
| **PIND**  | 0x29 | Port D Input Pins |

---

## Basic Bare-Metal Example

### Blinky LED (No Arduino, Pure AVR)

**File: `main.c`**
```c
#include <avr/io.h>
#include <util/delay.h>

#define LED_PIN PB5  // Pin 13 on Arduino Uno (PB5 on ATmega328P)

int main(void) {
    // Set PB5 as output
    DDRB |= (1 << LED_PIN);
    
    while (1) {
        // Toggle LED
        PORTB ^= (1 << LED_PIN);
        
        // Delay 500ms
        _delay_ms(500);
    }
    
    return 0;
}
```

### Makefile for avr-gcc

```makefile
MCU = atmega328p
F_CPU = 16000000UL
PROGRAMMER = arduino
PORT = /dev/ttyACM0
BAUD = 115200

CC = avr-gcc
OBJCOPY = avr-objcopy
OBJDUMP = avr-objdump
SIZE = avr-size
AVRDUDE = avrdude

CFLAGS = -mmcu=$(MCU) -DF_CPU=$(F_CPU) -Os -Wall -Wextra
LDFLAGS = -mmcu=$(MCU)

TARGET = main
SRC = main.c

all: $(TARGET).hex

$(TARGET).elf: $(SRC)
	$(CC) $(CFLAGS) -o $@ $^ $(LDFLAGS)

$(TARGET).hex: $(TARGET).elf
	$(OBJCOPY) -O ihex -R .eeprom $< $@

size: $(TARGET).elf
	$(SIZE) --format=avr --mcu=$(MCU) $<

flash: $(TARGET).hex
	$(AVRDUDE) -c $(PROGRAMMER) -p $(MCU) -P $(PORT) -b $(BAUD) -U flash:w:$<:i

clean:
	rm -f $(TARGET).elf $(TARGET).hex

.PHONY: all size flash clean
```

### Build and Flash

```bash
# Compile
make

# Check size
make size

# Flash to MCU
make flash

# Clean
make clean
```

---

## GPIO Programming

### Pin Configuration

**Three registers per port:**
1. **DDRx** - Data Direction Register (0=input, 1=output)
2. **PORTx** - Port Data Register (write to outputs, enable pull-ups on inputs)
3. **PINx** - Port Input Pins Register (read inputs)

### GPIO Modes

#### Output Mode

```c
// Set PB0 as output
DDRB |= (1 << PB0);

// Set output high
PORTB |= (1 << PB0);

// Set output low
PORTB &= ~(1 << PB0);

// Toggle output
PORTB ^= (1 << PB0);
```

#### Input Mode (Without Pull-up)

```c
// Set PD2 as input (DDR bit = 0)
DDRD &= ~(1 << PD2);

// Disable pull-up (PORT bit = 0)
PORTD &= ~(1 << PD2);

// Read input
uint8_t state = (PIND & (1 << PD2));
if (state) {
    // Pin is high
}
```

#### Input Mode (With Pull-up)

```c
// Set PD2 as input
DDRD &= ~(1 << PD2);

// Enable internal pull-up resistor (~20-50kΩ)
PORTD |= (1 << PD2);

// Read input (button pressed = LOW due to pull-up)
if (!(PIND & (1 << PD2))) {
    // Button pressed (pin pulled to GND)
}
```

### Multi-Pin Operations

```c
// Set multiple pins as output (PB0, PB1, PB5)
DDRB |= (1 << PB0) | (1 << PB1) | (1 << PB5);

// Set multiple pins high
PORTB |= (1 << PB0) | (1 << PB1);

// Clear multiple pins
PORTB &= ~((1 << PB0) | (1 << PB1));

// Read multiple pins
uint8_t inputs = PIND & ((1 << PD2) | (1 << PD3));
```

---

## Timer Programming

### Timer0 (8-bit)

**Basic Delay Timer:**

```c
#include <avr/io.h>
#include <avr/interrupt.h>

volatile uint32_t timer0_millis = 0;

// Timer0 overflow interrupt (every 1ms at 16MHz with prescaler 64)
ISR(TIMER0_OVF_vect) {
    timer0_millis++;
}

void timer0_init(void) {
    // Set prescaler to 64 (CS01=1, CS00=1)
    TCCR0B |= (1 << CS01) | (1 << CS00);
    
    // Enable Timer0 overflow interrupt
    TIMSK0 |= (1 << TOIE0);
    
    // Enable global interrupts
    sei();
}

uint32_t millis(void) {
    uint32_t ms;
    cli();  // Disable interrupts
    ms = timer0_millis;
    sei();  // Re-enable interrupts
    return ms;
}
```

### Timer1 (16-bit) - PWM

```c
void timer1_pwm_init(void) {
    // Set PB1 (OC1A) as output
    DDRB |= (1 << PB1);
    
    // Fast PWM mode, 10-bit (WGM13:0 = 0111)
    TCCR1A |= (1 << WGM11) | (1 << WGM10);
    TCCR1B |= (1 << WGM12);
    
    // Clear OC1A on compare match (non-inverting mode)
    TCCR1A |= (1 << COM1A1);
    
    // Prescaler 8 (CS11=1)
    TCCR1B |= (1 << CS11);
    
    // Set duty cycle (0-1023)
    OCR1A = 512;  // 50% duty cycle
}

void set_pwm_duty(uint16_t duty) {
    OCR1A = duty;  // 0-1023 for 10-bit PWM
}
```

---

## USART Programming

### USART Initialization

```c
#include <avr/io.h>

#define BAUD 9600
#define MYUBRR ((F_CPU / (16UL * BAUD)) - 1)

void usart_init(void) {
    // Set baud rate
    UBRR0H = (uint8_t)(MYUBRR >> 8);
    UBRR0L = (uint8_t)MYUBRR;
    
    // Enable receiver and transmitter
    UCSR0B = (1 << RXEN0) | (1 << TXEN0);
    
    // Set frame format: 8 data bits, 1 stop bit, no parity
    UCSR0C = (1 << UCSZ01) | (1 << UCSZ00);
}

void usart_transmit(uint8_t data) {
    // Wait for empty transmit buffer
    while (!(UCSR0A & (1 << UDRE0)));
    
    // Put data into buffer, sends the data
    UDR0 = data;
}

uint8_t usart_receive(void) {
    // Wait for data to be received
    while (!(UCSR0A & (1 << RXC0)));
    
    // Get and return received data from buffer
    return UDR0;
}

void usart_print(const char* str) {
    while (*str) {
        usart_transmit(*str++);
    }
}
```

### Usage Example

```c
int main(void) {
    usart_init();
    usart_print("ATmega328P USART Test\r\n");
    
    while (1) {
        uint8_t received = usart_receive();
        usart_transmit(received);  // Echo back
    }
    
    return 0;
}
```

---

## ADC Programming

### ADC Initialization and Read

```c
void adc_init(void) {
    // Set reference voltage to AVCC with external cap at AREF
    ADMUX = (1 << REFS0);
    
    // Enable ADC and set prescaler to 128 (16MHz/128 = 125kHz)
    ADCSRA = (1 << ADEN) | (1 << ADPS2) | (1 << ADPS1) | (1 << ADPS0);
}

uint16_t adc_read(uint8_t channel) {
    // Select ADC channel (0-7)
    ADMUX = (ADMUX & 0xF0) | (channel & 0x0F);
    
    // Start conversion
    ADCSRA |= (1 << ADSC);
    
    // Wait for conversion to complete
    while (ADCSRA & (1 << ADSC));
    
    // Return 10-bit result
    return ADC;
}

// Example usage
int main(void) {
    adc_init();
    
    while (1) {
        uint16_t value = adc_read(0);  // Read from ADC0 (PC0)
        // value is 0-1023
    }
    
    return 0;
}
```

---

## SPI Programming

### SPI Master Mode

```c
void spi_master_init(void) {
    // Set MOSI, SCK, and SS as output
    DDRB |= (1 << PB3) | (1 << PB5) | (1 << PB2);
    
    // Set MISO as input
    DDRB &= ~(1 << PB4);
    
    // Enable SPI, Master mode, clock = F_CPU/16
    SPCR = (1 << SPE) | (1 << MSTR) | (1 << SPR0);
}

uint8_t spi_transfer(uint8_t data) {
    // Start transmission
    SPDR = data;
    
    // Wait for transmission complete
    while (!(SPSR & (1 << SPIF)));
    
    // Return received data
    return SPDR;
}
```

---

## I²C/TWI Programming

### TWI Initialization

```c
#define F_SCL 100000UL  // 100kHz I2C clock
#define TWI_BITRATE ((F_CPU / F_SCL) - 16) / 2

void twi_init(void) {
    // Set bit rate
    TWBR = (uint8_t)TWI_BITRATE;
    
    // Enable TWI
    TWCR = (1 << TWEN);
}

void twi_start(void) {
    TWCR = (1 << TWINT) | (1 << TWSTA) | (1 << TWEN);
    while (!(TWCR & (1 << TWINT)));
}

void twi_stop(void) {
    TWCR = (1 << TWINT) | (1 << TWSTO) | (1 << TWEN);
}

void twi_write(uint8_t data) {
    TWDR = data;
    TWCR = (1 << TWINT) | (1 << TWEN);
    while (!(TWCR & (1 << TWINT)));
}

uint8_t twi_read_ack(void) {
    TWCR = (1 << TWINT) | (1 << TWEN) | (1 << TWEA);
    while (!(TWCR & (1 << TWINT)));
    return TWDR;
}

uint8_t twi_read_nack(void) {
    TWCR = (1 << TWINT) | (1 << TWEN);
    while (!(TWCR & (1 << TWINT)));
    return TWDR;
}
```

---

## Interrupt Programming

### External Interrupts

```c
#include <avr/interrupt.h>

void int0_init(void) {
    // Enable pull-up on PD2 (INT0)
    PORTD |= (1 << PD2);
    
    // Trigger INT0 on falling edge
    EICRA |= (1 << ISC01);
    
    // Enable INT0
    EIMSK |= (1 << INT0);
    
    // Enable global interrupts
    sei();
}

ISR(INT0_vect) {
    // Interrupt handler for INT0
    // Do something when button pressed
}
```

### Pin Change Interrupts

```c
void pcint0_init(void) {
    // Enable PCINT0 (for PORTB)
    PCICR |= (1 << PCIE0);
    
    // Enable PCINT5 (PB5)
    PCMSK0 |= (1 << PCINT5);
    
    // Enable global interrupts
    sei();
}

ISR(PCINT0_vect) {
    // Handler for any pin change on PORTB
    if (PINB & (1 << PB5)) {
        // PB5 is high
    }
}
```

---

## Power Management

### Sleep Modes

```c
#include <avr/sleep.h>
#include <avr/power.h>

void enter_sleep_mode(void) {
    // Set sleep mode (SLEEP_MODE_PWR_DOWN for lowest power)
    set_sleep_mode(SLEEP_MODE_PWR_DOWN);
    
    // Disable unused peripherals
    power_adc_disable();
    power_spi_disable();
    power_twi_disable();
    power_timer0_disable();
    power_timer1_disable();
    power_timer2_disable();
    power_usart0_disable();
    
    // Enable sleep mode
    sleep_enable();
    
    // Enter sleep mode
    sleep_cpu();
    
    // MCU wakes up here after interrupt
    
    // Disable sleep mode
    sleep_disable();
    
    // Re-enable peripherals
    power_all_enable();
}
```

---

## EEPROM Access

### Read/Write EEPROM

```c
#include <avr/eeprom.h>

// Write byte to EEPROM
void eeprom_write_byte_safe(uint8_t* addr, uint8_t value) {
    eeprom_write_byte(addr, value);
}

// Read byte from EEPROM
uint8_t eeprom_read_byte_safe(uint8_t* addr) {
    return eeprom_read_byte(addr);
}

// Example: Store and retrieve calibration data
EEMEM uint8_t calibration_data[16];  // EEPROM variable

void save_calibration(uint8_t* data, uint8_t len) {
    eeprom_write_block(data, calibration_data, len);
}

void load_calibration(uint8_t* data, uint8_t len) {
    eeprom_read_block(data, calibration_data, len);
}
```

---

## Programming Hardware

### ISP Connections

**Standard 6-pin ISP Header:**

| Pin | Signal | ATmega328P Pin |
|-----|--------|----------------|
| 1   | MISO   | PB4 (Pin 18) |
| 2   | VCC    | Pin 7 |
| 3   | SCK    | PB5 (Pin 19) |
| 4   | MOSI   | PB3 (Pin 17) |
| 5   | RESET  | PC6 (Pin 1) |
| 6   | GND    | Pin 8 |

### AVRDUDE Usage

```bash
# Check connection
avrdude -c usbasp -p m328p

# Write fuses (16MHz external crystal, no bootloader)
avrdude -c usbasp -p m328p -U lfuse:w:0xFF:m -U hfuse:w:0xD9:m -U efuse:w:0xFF:m

# Flash program
avrdude -c usbasp -p m328p -U flash:w:main.hex:i

# Read Flash
avrdude -c usbasp -p m328p -U flash:r:backup.hex:i

# Erase chip
avrdude -c usbasp -p m328p -e
```

**Common Programmers:**
- `-c usbasp` - USBasp USB programmer
- `-c arduino` - Arduino as ISP (bootloader upload)
- `-c avrisp2` - AVRISP mkII
- `-c atmelice_isp` - Atmel-ICE

---

## Project Template Structure

```
project/
├── src/
│   ├── main.c
│   ├── uart.c
│   ├── spi.c
│   └── timer.c
├── include/
│   ├── uart.h
│   ├── spi.h
│   └── timer.h
├── Makefile
└── README.md
```

---

## Debugging Techniques

### LED Debug Output

```c
#define DEBUG_LED PB5

void debug_init(void) {
    DDRB |= (1 << DEBUG_LED);
}

void debug_blink(uint8_t count) {
    for (uint8_t i = 0; i < count; i++) {
        PORTB |= (1 << DEBUG_LED);
        _delay_ms(100);
        PORTB &= ~(1 << DEBUG_LED);
        _delay_ms(100);
    }
}
```

### USART Debug Output

```c
void debug_print_hex(uint8_t value) {
    const char hex[] = "0123456789ABCDEF";
    usart_transmit(hex[value >> 4]);
    usart_transmit(hex[value & 0x0F]);
}

void debug_print_uint16(uint16_t value) {
    char buffer[6];
    utoa(value, buffer, 10);
    usart_print(buffer);
}
```

---

## Common Pitfalls

1. **Forgetting to set DDR**: All pins are inputs by default
2. **Not enabling global interrupts**: Call `sei()` after setting up interrupts
3. **Wrong F_CPU**: Must match actual clock frequency
4. **Floating inputs**: Enable internal pull-ups or use external resistors
5. **Overflow in delays**: `_delay_ms()` has maximum ~262ms at 16MHz
6. **Reading PORT instead of PIN**: Use PINx to read inputs, not PORTx
7. **Forgetting prescaler**: Timers and ADC need appropriate prescaler settings

---

## Useful Resources

**Official Documentation:**
- ATmega328P Datasheet (DS40002061B)
- AVR Instruction Set Manual
- AVR-GCC Documentation
- AVR-Libc User Manual

**Tools:**
- avrdude - https://github.com/avrdudes/avrdude
- Microchip Studio - https://www.microchip.com/mplab/microchip-studio
- VSCode + PlatformIO (AVR support)

**Community:**
- AVRFreaks Forum - https://www.avrfreaks.net/
- /r/AVR on Reddit
- AVR-GCC Mailing List

**Tutorials:**
- "AVR Programming" by Elliot Williams
- Sparkfun AVR Tutorials
- Newbiehack AVR Tutorial Series

---

## Summary

For bare-metal ATmega328P development:

**✅ Recommended Toolchain**: avr-gcc + avr-libc
- Industry standard
- Excellent optimization
- Complete hardware support
- Extensive documentation

**Key Development Steps**:
1. Install avr-gcc toolchain
2. Write C code with direct register access
3. Compile with appropriate MCU and F_CPU flags
4. Flash using avrdude and ISP programmer
5. Debug with LED/USART output

**No Arduino Dependency**:
- Direct hardware register access
- Full control over peripherals
- Optimal code size and performance
- Professional embedded development

