## Controller
I use [Teensy](https://www.pjrc.com/teensy/) 3.2 because it is:
* relatively powerful
* uses modern 3.3V not 5V logic level
* is breadboard friendly
* Low power draw was desired but not mandatory - teensy draws about 50mA when idling - pretty high.

I [cut the jumper between VIN](https://learn.adafruit.com/animated-electronic-eyes-using-teensy-3-1/wiring#power) [VUSB on the Teensy 3.2 board](https://github.com/TomWhitwell/RadioMusic/wiki/Preparing-the-Teensy-3.1#cut-the-usb-power-trace).

to make it programmable while external power is connected.

Another alternative controller - Arduino MKR1000 - not tested.

## Display

I use ILI9341 2.2" TFT SPI display because is has an optimized teensy library.  I power it from a 3.3V produced by teensy, so jumper J1 should be closed.

I do miss hardware supported scroll (absent in landscape mode).  But I think I can live without it.  I prefer hardware buttons as opposed to touch-screen.  As to the library I went for performance.  [ILI9341_t3 is optimized for teensy](https://www.pjrc.com/store/display_ili9341.html) and supports nice fonts.  Furthermore, its [fork by blackketter](https://github.com/blackketter/ILI9341_t3), has improved text rendering behavior and APIs which I found indispensable.  So that's what I use!

I considered other options:

|Brand	|Controller	|Display	|Colors	|Diagonal |Xres	|Yres |Interface |Input	|$ |
| ----- |:------------- |:------------- | ----- | ------- | --- | --- | -------- | ---- | --- |
|        |RA8875        |TFT    |?      |5      |800    |480    |SPI    |Resistive touch |$35 |
|Nextion |NX2432T024 	|TFT	|65K	|2.4	|320	|240	|Serial	|Resistive touch |$13 |
|	 |ST7565R	|       |Mono	|       |128 	|64	|SPI	|n/a	         |$10 |
|	 |ILI9341	|TFT	|65K?	|2.2	|320	|240	|SPI	|n/a	         |$7 |
|	 |ILI9341	|TFT	|262K/65K|2.4	|320	|240	|SPI	|n/a	         |$9|
|        |ST7735S	|TFT	|65K	|1.8	|160	|128	|SPI	|n/a	|$4|
|	 |SSD1306  |Mono OLED|       |0.96"	|128	|64	|I2C	|n/a	         |$5|
|Nokia 5110 |PCD8544    |LCD	|Mono   |	|84	|48	|SPI	|n/a	|$2|

List of options for display libraries:

|Library |Display |Hardware support|
| ------ |:------ |:-------------- |
|[LCD5110_Graph](http://www.rinkydinkelectronics.com/library.php?id=47)|Mono  |Singular |
|[UTFT](http://www.rinkydinkelectronics.com/library.php?id=51)|Color |Very wide|
|[URTouch](http://www.rinkydinkelectronics.com/library.php?id=92)|n/a   |Narrow |
|[u8glib](https://github.com/olikraus/u8glib) |Mono  |Very wide|
|[ucglib](https://github.com/olikraus/ucglib) |Color |Wide|
|[Adafruit-GFX](https://github.com/adafruit/Adafruit-GFX-Library) |Color, Mono|Very Wide|
|[ILI9341_t3](https://github.com/PaulStoffregen/ILI9341_t3)|Color|Singular|


## Motors and Motor Controllers
I use NEMA17 stepper motors with [TMC2100](http://www.trinamic.com/products/integrated-circuits/stepper-power-driver/tmc2100) stepper driver because it offers silent operation in its [stealthChop](http://www.trinamic.com/technologies/stealthchop) mode.  Steppers offer fine control, are quiet, but require high voltage and may not be battery friendly.

Alternative to consider: [LV8729V](http://www.onsemi.com/PowerSolutions/product.do?id=LV8729V)

Tested NEMA17 motor with 1.8 degree step in stealthChop mode.  At low speed (below 20) I observe vibration.  I will try 0.9 degree motor and will try to lower the voltage in an attempt to avoid vibration.

DC Motors - cheap, low voltage, but noisy.  My favorite driver is [TB6612FNG](https://www.pololu.com/product/713) for low cost and efficiency.

## PCB

Schematics and PCB files are available [here](https://easyeda.com/asokolsky/Panner-OohztL3lD).

## Power Supply
External brick power supply.
Option to power from 18650s

## Pan Head
Examples
* ServoCity [Gear Drive Pan Kit](https://www.servocity.com/gear-drive-pan-kit)
* [Minimalist Panner](http://blog.m2-photo.com/2015/03/diy-emotimo-turntable.html)
