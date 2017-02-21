Bumped today into [Dynamic Perception](http://dynamicperception.com) products.  Very interesting combination of hardware and software.  They are also on GitHub [here](https://github.com/DynamicPerception).  Below are my notes.

## Hardware - nanoMoCo

My sources: [User Guide](http://www.elysiavisuals.com/content/user-guide-nanomoco-mocobus-and-new-motion-engine), [Repository](https://github.com/DynamicPerception/nanoMoCo).  Seems to be designed for installation on the [back of NEMA17 stepper](http://www.elysiavisuals.com/content/dynamic-perception-nanomoco-hardware-and-software-first-impression).

Looks to me like a combination of Arduino Pro Mini + single stepper driver (A4983) + RS485 driver (SN75176A) + circuitry with opto-isolators to trigger camera shutter/focus.  Neat!

I am excited to learn about RS485! Very neat standard!

## Hardware - Digital NMX Motion Controller

[Buy here](http://www.dynamicperception.com/Digital-NMX-timelapse-and-video-motion-controller-p/dp-nmx1.htm) and  [fully speced here](https://github.com/DynamicPerception/NMX_3-Axis_Hardware).

Now supports up to 3 steppers (A4983 drivers), 2 [MocoBus](http://support.dynamicperception.com/hc/en-us/articles/201810630-What-is-the-MocoBus-) connectors, 2 camera connectors for shutter/focus - its 3/32" not 2.5mm!, BLE112 Bluetooth Module.  Based on AT90USB1287 CPU (8-bit AVR Microcontroller, 128KB Flash, 64-pin, USB Controller)!

## Software - Graffik 2.0
[Main Page](http://learn.dynamicperception.com/graffik2#graffik-20-1)

Seems that the main usage scenario is for DP to set the equipment, connect laptop and program the whole enchilada.  Does this work in the field?  For high end maybe, but for a fast-paced event?


## Impressions

MoCoBus uses cheap CAT5/6 RJ45 cables!  Very good read on [Interconnects](http://support.dynamicperception.com/hc/en-us/articles/201506435-MocoBus-Interconnects). Hardware level is a combination of RS485 (on pins 1 and 2), some serial +5V TTL and 12V power supply (max 600mA).  [Protocol](http://legacy.dynamicperception.com/sites/default/files/libdox/OMAVR/mocobus.html) resembles LANC!

Simple stepper drivers must be enough for silent operation!

[Libraries](https://github.com/DynamicPerception/OMLibraries/) are GPLed!

I found no reference to remote control.  I am not even clear how Bluetooth is being used.

# More
[Great source of information - need to read](http://forum.timescapes.org/phpBB3/viewforum.php?f=37&sid=a7d29003472e36c64330382f3c9bd8b6)

[Jay Burlage, Founder, CEO at Dynamic Perception LLC.](https://www.linkedin.com/in/jay-burlage/)

