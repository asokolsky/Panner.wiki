
The following libraries are used.  Kudos and my gratitude to the authors of these libraries.

## STL
I use [STL](https://en.wikipedia.org/wiki/Standard_Template_Library) only for containers and iterators.  No IO streams.<br>
To make it work you need to jump through hoops as described [here](https://forum.pjrc.com/threads/23467-Using-std-vector).  Specifically:
 * add `-lstdc++` to property `teensy31.build.flags.libs` in `C:\Program Files (x86)\Arduino\hardware\teensy\avr\boards.txt`
 * add this to your sources to resolve the linker error
`extern "C"{
  int _getpid(){ return -1;}
  int _kill(int pid, int sig){ return -1; }
}
`

## AccelStepper
[AccelStepper](http://www.airspayce.com/mikem/arduino/AccelStepper/) is used for intelligent control of the stepper motor and comes with [Teensyduino](https://www.pjrc.com/teensy/teensyduino.html).

## ILI9341_t3 and ILI9341_fonts
This library is used for (fast) communication with the display - for better performance and APIs I use [blackketter's fork](https://github.com/blackketter/ILI9341_t3) of this library.
