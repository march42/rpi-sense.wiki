[Sense Hat add-on board](https://www.raspberrypi.org/products/sense-hat/) has an
9DOF IMU [LSM9DS1](Sense-Hat---LSM9DS1) with Gyroscope, Accelerometer and Magnetometer
, an environmental sensor [LPS25H](Sense-Hat---LPS25H) with pressure and temperature
, an environmental sensor [HTS221](Sense-Hat---HTS221) with humidity and temperature
, a LED2472G driven 8x8 RGB565 LED matrix
and a five button joystick.

The current [raspbian release](https://www.raspberrypi.org/downloads/raspbian/)
has kernel modules included to support the Sense Hat.

* [LSM9DS1 inertial measurement sensor](Sense-Hat---LSM9DS1), i2c address 0x1c and 0x6a
* [LPS25H environmental sensor](Sense-Hat---LPS25H), i2c address 0x5c
* [HTS221 environmental sensor](Sense-Hat---HTS221), i2c address 0x5f
* [ATTINY88 controlling LED2472G shift register and joystick](Sense-Hat---ATtiny88), i2c address 0x46

# CAUTION

The information on these pages are only for my personal reference.
If you find the given infos helpful, You're welcome.
But don't consider the infos to be accurate or even right.
If you don't know exactly what you're doing - don't use the provided infos and commands.
You could damage the equipment and at least produce expensive door holders or paper weight.

As always in life you should **Think before acting**
and **understand what you are going to do before you're doing it**.

**By using any part of the info you are accepting that
I am not responsible for any damage done by provided commands.**

# RECYCLING

If you bricked your equipment
, by using unapproved tools and commands,
always be sure to hand it over to professional electronic waste recycling.
Defective electronic equipment is a precious resource for the industries.
