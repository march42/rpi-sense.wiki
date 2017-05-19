##	Sense Hat serial ID EEPROM I2C slave

Serial 32kBit EEPROM
CAT24C32 [manufacturer data sheet](CAT24C32-D.PDF)
on I2C-0 bus, slave address 0x50.

###	further informations

* Hats tools [GitHub Page](https://github.com/raspberrypi/hats) has specific design guide lines
* Modified [eeprom_settings.txt](https://github.com/march42/rpi-sense/raw/master/eeprom/eeprom_settings.txt) for custom EEPROM building
* Informations on device tree [](https://www.raspberrypi.org/documentation/configuration/device-tree.md)

###	required software

####	downloading and build hat eepromutils

```shell
git clone https://github.com/raspberrypi/hats.git
cd hats/eepromutils
make
```

####	reading current EEPROM to file

```shell
./eepflash.sh -f=sense_read.eep -t=24c32 -r
```

####	download EEPROM settings file and build EEPROM

```shell
wget https://github.com/march42/rpi-sense/raw/master/eeprom/eeprom_settings.txt -O rpi-sense-eeprom_settings.txt
./eepmake rpi-sense-eeprom_settings.txt rpi-sense.eep /boot/overlays/rpi-sense.dtbo
```

###	programming the ID EEPROM

The I2C-0 bus is reserved for the Video Core and must be activated manually to access the ID EEPROM with user space tools.
This is achieved by adding `dtparam=i2c_vc=on` to `/boot/config.txt` and reboot the Pi.
Activating the Video Core I2C for user access can stop some modules e.g. Pi-Camera from working.
Furthermore the EEPROM write protection needs to be disabled for write access to the ID EEPROM.
**Best Practice** is to activate the I2C-0 bus and disable EEPROM write protection
only for reprogramming the ID EEPROM and disabling it straight after programming.

```shell
echo dtparam=i2c_vc=on >> /boot/config.txt
shutdown -r now

i2cset -y -f 1 0x46 0xf3 1
./eepflash.sh -f=rpi-sense.eep -t=24c32 -w
i2cset -y -f 1 0x46 0xf3 0
grep -iv i2c_vc /boot/config.txt > /boot/config.txt
shutdown -r now
```

* Add line to activate i2c_vc on reboot to config.txt `echo dtparam=i2c_vc=on >> /boot/config.txt`
* Reboot Pi `shutdown -r now`
* Disable EEPROM write protection with `i2cset -y -f 1 0x46 0xf3 1`.
* Write custom EEPROM `./eepflash.sh -f=rpi-sense.eep -t=24c32 -w`
* Enable EEPROM write protection with `i2cset -y -f 1 0x46 0xf3 0`.
* Remove config.txt all lines with i2c_vc from config.txt `grep -iv i2c_vc /boot/config.txt > /boot/config.txt`
* Reboot Pi `shutdown -r now`
