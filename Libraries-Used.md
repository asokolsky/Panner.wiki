
The following libraries are used.  Kudos and my gratitude to the authors of these libraries.<br>
If unclear on how to install a library in your Arduino environment - [consult this document](https://www.arduino.cc/en/Guide/Libraries).

## STL
I use [STL](https://en.wikipedia.org/wiki/Standard_Template_Library) only for containers and iterators.  No IO streams.<br>
The good news is, STL is already a part of Arduino toolchain and there is no need to download anything.  There is however a couple of steps you need to make in order to start using it.  More information is provided [here](https://forum.pjrc.com/threads/23467-Using-std-vector).  Specifically:
 * add `-lstdc++` to property `teensy31.build.flags.libs` in `C:\Program Files (x86)\Arduino\hardware\teensy\avr\boards.txt`
 * add this to your sources to resolve the linker error
`extern "C"{
  int _getpid(){ return -1;}
  int _kill(int pid, int sig){ return -1; }
}
`

## AccelStepper
[AccelStepper](http://www.airspayce.com/mikem/arduino/AccelStepper/) is used for intelligent control of the stepper motor and already comes with [Teensyduino](https://www.pjrc.com/teensy/teensyduino.html), so there is no additional downloads required.

## ILI9341_t3 and ILI9341_fonts
This library is used for (fast) communication with the display and is bundled with Teensyduino.  However for better performance and APIs I use [blackketter's fork](https://github.com/blackketter/ILI9341_t3) of this library.  You will need to download and install it.<br>
You will also need to download and install [ILI9341_fonts](https://github.com/PaulStoffregen/ILI9341_fonts).
