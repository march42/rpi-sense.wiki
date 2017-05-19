[Raspberry Pi](https://www.raspberrypi.org/)
[Sense Hat](https://www.raspberrypi.org/documentation/hardware/sense-hat/)
originally designed for the [Astro-Pi project](https://astro-pi.org/).

* [Board Schematics](Sense-HAT-V1_0.pdf)
* [Astro-Pi Project](https://www.raspberrypi.org/education/programmes/astro-pi/) at RaspberyPi.org
* [Description of the embedded Sensors](https://astro-pi.org/about/hardware/sense-hat/) at the Astro-Pi.org website
* [ModMyPi](https://www.modmypi.com/raspberry-pi/breakout-boards/raspberry-pi-%28official%29/raspberry-pi-sense-hat)

## Hardware

### ID EEPROM (connected to I2C0 ID_SC+ID_SD)
* CAT24C32WI-GT3 EEPROM
* Write Protection input controlled by embedded ATtiny88
* Holding device identification and information

For specifics on the EEPROM, layout and tools
see [EEPROM utils](https://github.com/raspberrypi/hats)

### [Inertial Measurement Sensor IMU](Sense-Hat---LSM9DS1.md)
* LSM9DS1 inertial measurement sensor
* i2c slave address 0x1c and 0x6a

### Environmental Sensors

#### [pressure and temperature](Sense-Hat---LPS25H.md)
* LPS25H environmental sensor
* i2c slave address 0x5c

#### [humidity and temperature](Sense-Hat---HTS221.md)
* HTS221 environmental sensor
* i2c slave address 0x5f

### [LED matrix and joystick](Sense-Hat---ATtiny88.md)
Connected to ATtiny88 and controlled over I2C bus.
* i2c slave address 0x46
* joystick interrupt output
* LED frameend interrupt output

#### LED Matrix
* LED2472G shift register
* Output enable line to shift register
* Column enable lines for all eight columns
* Interrupt after frame end

#### Joystick
* Five button joystick
* Connected to COLUMN_ENABLE1..5
* Read by ATtiny88, right aligned and inverted
* Interrupt after change
* Returned value is (0,0,0,C,CTR,A,B,D)

## Raspberry Pi GPIO connection

Reading and writing with wiringPi is possible.
Following will RESET the ATtiny88 using the pin GPIO25 connected to PC6_PROG_RST_N.
Writing pin to 0 activates RESET and holds device int reset.
Writing pin to 1 releases RESET and restarts the device.
```
gpio -g mode 25 OUT
gpio -g write 25 0
gpio -g write 25 1
```

### GPIO2, GPIO3 - I2C

GPIO2 =SDA and GPIO3 =SCL connected to I2C slave devices.

* SLA 0x1C - [LSM9DS1 IMU accelerometer and gyroscope](Sense-Hat---LSM9DS1.md)
* SLA 0x46 - [ATtiny88 controlling LED matrix, joystick and EEPROM write protection](Sense-Hat---ATtiny88.md)
* SLA 0x5C - [LPS25H environmental pressure and temperature sensor](Sense-Hat---LPS25H.md)
* SLA 0x5F - [HTS221 environmental humidity and temperature sensor](Sense-Hat---HTS221.md)
* SLA 0x6A - [LSM9DS1 IMU magnetometer](Sense-Hat---LSM9DS1.md)

### GPIO23 - KEYS_INT

Set after key input has changed.
Cleared after input has been read through I2C.

### GPIO24 - FRAME_INT

Cleared, while shifting frame to LED register.
Set, after finishing at lframeend.

### GPIO8, GPIO9, GPIO10, GPIO11, GPIO25 - in circuit serial proramming

GPIO8 =CS select ATtiny88 serial device.
GPIO9 =MISO, GPIO10 =MOSI and GPIO11 =SCK are SPI serial interface.
GPIO25 =RESET activate ICSP interface. RESET of ATtiny88 is active-low, switch on pull up resistor prevents permanent hold.

ICSP example with avrdude `sudo avrdude -c linuxspi -p t88 -P /dev/spidev0.0 -U flash:w:rpi-sense.hex`
