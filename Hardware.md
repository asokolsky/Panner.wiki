## Controller
Should be:
* relatively powerful
* modern 3.3V vs 5V logic level
* Breadboard friendly
* Low power draw desired but not mandatory

Thus [Teensy](https://www.pjrc.com/teensy/) 3.2 was chosen.  Another alternative - Arduino MKR1000.

## Display
List the options for display hardware:

|Brand	|Controller	|Display	|Colors	|Diagonal |Xres	|Yres |Interface |Input	|Paid |
| ----- |:------------- |:------------- | ----- | ------- | --- | --- | -------- | ---- | --- |
|Nextion |NX2432T024 	|TFT	|65K	|2.4	|320	|240	|Serial	|Resistive touch |$13 |
|	 |ST7565R	|       |Mono	|       |128 	|64	|SPI	|n/a	         |$10 |
|	 |ILI9341	|TFT	|65K?	|2.2	|320	|240	|SPI	|n/a	         |$7 |
|	 |ILI9341	|TFT	|262K/65K|2.4	|320	|240	|SPI	|n/a	         |$9|
|	 |OLED	        |Mono	|       |1.3	|128	|64	|I2C	|n/a	         |$5|
|        |ST7735S	|TFT	|65K	|1.8	|160	|128	|SPI	|n/a	|$4|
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

ILI9341 seems to be the best choice given an optimized teensy library.

## Motors and Motor Controllers
DC Motors - cheap, low voltage, but noisy.  My favorite driver is [TB6612FNG](https://www.pololu.com/product/713) for low cost and efficiency.

Steppers - fine control, quiet, but require high voltage, may not be battery friendly.  I will try to use [TMC2100](http://www.trinamic.com/products/integrated-circuits/stepper-power-driver/tmc2100) for its stealthChop mode.


## Power Supply
External brick power supply.
Option to power from 18650s

## Pan Head
Examples
* ServoCity [Gear Drive Pan Kit](https://www.servocity.com/gear-drive-pan-kit)
* [Minimalist Panner](http://blog.m2-photo.com/2015/03/diy-emotimo-turntable.html)
