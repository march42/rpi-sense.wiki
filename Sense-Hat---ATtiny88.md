##	Sense Hat ATtiny88 I2C slave

Embedded ATtiny88 controlling LED2472G shift register, joystick and ID EEPROM write protection, I2C slave address 0x46.

* Micro Controller ATtiny88 [manufacturer data sheet](ATtiny88__doc8008.pdf)
* LED shift register LED2472G [manufacturer data sheet](LED2472G__en.DM00084263.pdf)
* Serial ID EEPROM CAT24C32 [manufacturer data sheet](CAT24C32-D.PDF)
* nxp [I&sup2;C bus specification](nxp--UM10204.pdf)

### Registers of I2C slave

| register **adress** | register **name** | **read/write** | **description** and return |
|:---:|:--- |:---:|:--- |
| 0xF0 | I2C_WAI Who-Am-I | read only | I2C_ID 's', 0x73 |
| 0xF1 | I2C_VER Version | read only | firmware version |
| 0xF2 | I2C_KEYS Joystick | read only | joystick status (0,0,0,C,CTR,A,B,D) |
| 0xF3 | I2C_EE_WP ID EEPROM write protect | read/write | disable EEPROM write protection |
| 0xF4 | WDTCSR Watchdog Control Register | read/_write_ | watchdog timer control register wdt_reg |
| 0xF5 | SMCR Sleep Mode Control Register | read/_write_ | sleep mode control register |
| 0xF6 | I2C_WDC | read only | watchdog interrupt counter |
| 0xF7 | TOV0C | read only | TOV0 interrupt counter tTOV0=32768&micro;s |
| 0x00-0x07 | red 1-8 | read/write | line1 col1-8 red |
| 0x08-0x0F | green 1-8 | read/write | line1 col1-8 green |
| 0x10-0x17 | blue 1-8 | read/write | line1 col1-8 blue |
| 0x18-0x1F | red 9-16 | read/write | line2 col1-8 red |
| 0x20-0x27 | green 9-16 | read/write | line2 col1-8 green |
| 0x28-0x2F | blue 9-16 | read/write | line2 col1-8 blue |
| 0x30-0x37 | red 17-24 | read/write | line3 col1-8 red |
| 0x38-0x3F | green 17-24 | read/write | line3 col1-8 green |
| 0x40-0x47 | blue 17-24 | read/write | line3 col1-8 blue |
| 0x48-0x4F | red 25-32 | read/write | line4 col1-8 red |
| 0x50-0x57 | green 25-32 | read/write | line4 col1-8 green |
| 0x58-0x5F | blue 25-32 | read/write | line4 col1-8 blue |
| 0x60-0x67 | red 33-40 | read/write | line5 col1-8 red |
| 0x68-0x6F | green 33-40 | read/write | line5 col1-8 green |
| 0x70-0x77 | blue 33-40 | read/write | line5 col1-8 blue |
| 0x78-0x7F | red 41-48 | read/write | line6 col1-8 red |
| 0x80-0x87 | green 41-48 | read/write | line6 col1-8 green |
| 0x88-0x8F | blue 41-48 | read/write | line6 col1-8 blue |
| 0x90-0x97 | red 49-56 | read/write | line7 col1-8 red |
| 0x98-0x9F | green 49-56 | read/write | line7 col1-8 green |
| 0xA0-0xA7 | blue 49-56 | read/write | line7 col1-8 blue |
| 0xA8-0xAF | red 57-63 | read/write | line8 col1-8 red |
| 0xB0-0xB7 | green 57-63 | read/write | line8 col1-8 green |
| 0xB8-0xBF | blue 57-63 | read/write | line8 col1-8 blue |
| 0xC0-0xC3 | LED2472G CONFIG | read/write | CFG 7-0, 15-8, 23-16, (write indicator 31-24) |
| 0xC4-0xC7 | LED2472G GAIN | read/write | GAIN 7-0, 15-8, 23-16, (write indicator 31-24) |
| 0xC8-0xCB | LED2472G ERROR | read | ERROR 7-0, 15-8, 23-16, (unavailable 31-24) |
| 0xCC-0xCF | LED2472G THERMAL | read | THERMAL 7-0, 15-8, 23-16, (unavailable 31-24) |
| 0xE0 | PINA | _read_/_write_ | PORTA input |
| 0xE1 | DDRA | _read_/_write_ | PORTA data direction |
| 0xE2 | PORTA | _read_/_write_ | PORTA pin data |
| 0xE3 | PINB | _read_/_write_ | PORTB input |
| 0xE4 | DDRB | _read_/_write_ | PORTB data direction |
| 0xE5 | PORTB | _read_/_write_ | PORTB pin data |
| 0xE6 | PINC | _read_/_write_ | PORTC input |
| 0xE7 | DDRC | _read_/_write_ | PORTC data direction |
| 0xE8 | PORTC | _read_/_write_ | PORTC pin data |
| 0xE9 | PIND | _read_/_write_ | PORTD input |
| 0xEA | DDRD | _read_/_write_ | PORTD data direction |
| 0xEB | PORTD | _read_/_write_ | PORTD pin data |
| 0xEC | MCUSR | _read_/_write_ | MCUSR register |
| 0xED | MCUCR | _read_/_write_ | MCUCR register |
| 0xEE | PORTCR | _read_/_write_ | PORTCR register |
| 0xEF | PRR | _read_/_write_ | PRR register |

_LED registers 0xC0-0xCF are accessible if firmware compiled with -D**USE_LEDREAD** or -D**USE_LEDWRITE**._
_Writing is possible if firmware compiled with -D**USE_LEDWRITE**._

_CPU registers 0xE0-0xEF are accessible if firmware compiled without -D**NDEBUG** or with -D**USE_REGWRITE**._
_Writing is possible if firmware compiled with -D**USE_REGWRITE**. This will additionally enable writing to registers 0xF4 and 0xF5._

_Writing **0x42** to **Who-Am-I** register 0xF0 `i2cset -y 1 0x46 0xF0 0x42` will perform a watchdog reset of the ATtiny88 CPU._

### Raspberry Pi GPIO connection

Reading and writing with wiringPi is possible.

#### Reseting ATtiny88 with wiringPi

Following will RESET the ATtiny88 using the pin GPIO25 connected to PC6_PROG_RST_N.
Writing pin to 0 activates RESET and holds device in reset.
Writing pin to 1 releases RESET and restarts the device.
```
gpio -g mode 25 OUT
gpio -g write 25 0
gpio -g write 25 1
```

#### GPIO23 - KEYS_INT

Set after key input has changed.
Cleared after input has been read through I2C.

#### GPIO24 - FRAME_INT

Cleared, while shifting frame to LED register.
Set, after finishing at lframeend.

#### GPIO8, GPIO9, GPIO10, GPIO11, GPIO25 - in circuit serial proramming

GPIO8 =CS select ATtiny88 serial device.
GPIO9 =MISO, GPIO10 =MOSI and GPIO11 =SCK are SPI serial interface.
GPIO25 =RESET activate ICSP interface. RESET of ATtiny88 is active-low, switch on pull up resistor prevents permanent hold.

ICSP example with avrdude `sudo avrdude -c linuxspi -p t88 -P /dev/spidev0.0 -U flash:w:rpi-sense.hex`

### ATtiny88 Firmware

#### Pin Usage

* EE_WP - PB0
* KEYS_INT - PB6
* FRAME_INT - PB7
* LED_SDO - PC0
* LED_CLKR - PC1
* LED_LE - PC2
* LED_SDI - PC3
* SDA - PC4
* SCL - PC5
* LED_OE_N - PC7
* COLUMN_ENABLE1 - PD7
* COLUMN_ENABLE2 - PD6
* COLUMN_ENABLE3 - PD5
* COLUMN_ENABLE4 - PD4
* COLUMN_ENABLE5 - PD3
* COLUMN_ENABLE6 - PD2
* COLUMN_ENABLE7 - PD1
* COLUMN_ENABLE8 - PD0

#### Register Usage

* r24 - LINE, PARAM
* r25 - PWM
* r26 - I2C_OFF
