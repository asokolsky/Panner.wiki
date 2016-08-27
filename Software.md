## Architecture
At the core is a command _interpreter_.  A tiny windowing system was created to build GUI.

### Command Interpreter
_Commands_ come from RAM today.  Later they will be serialized from file or serial port or from a remote location.
Interpreter operates on multiple _channels_.  Example of channels:
* Pan
* Tilt
* Zoom
* Focus
* Shutter, etc

Interpreter is non-blocking meaning that it does not wait for the command to be completed before the next command is executed.

Thus there are commands operating on channels and _control_ commands.

Command (optional) arguments include
 * duration
 * speed
 * position

### Nano Window System

Created from scratch to offer rudimentary GUI.  Class hierarchy includes list box widget, screens, modal dialogs.  Relies on STL for collections.

## Dependencies
The following libraries are used.  Kudos and my gratitude to the authors of these libraries.

### STL
I use it just barely - only for containers and iterators.  No IO streams.<br>
To make it work you need to jump through hoops as described [here](https://forum.pjrc.com/threads/23467-Using-std-vector).  Specifically:
 * add `-lstdc++` to property `teensy31.build.flags.libs` in `C:\Program Files (x86)\Arduino\hardware\teensy\avr\boards.txt`
 * add this to your sources to resolve the linker error
`extern "C"{
  int _getpid(){ return -1;}
  int _kill(int pid, int sig){ return -1; }
}
`

### AccelStepper
This library is used for intelligent control of the stepper motor and comes with [Teensyduino](https://www.pjrc.com/teensy/teensyduino.html)

### ILI9341_t3 and ILI9341_fonts
This library is used for (fast) communication with the display - for better performance and APIs I use [blackketter's fork](https://github.com/blackketter/ILI9341_t3) of this library.

## Commands Reference

### Channel Command - Pan

Starts Pan to an absolute (or relative?) position.<br>
Arguments:
* Position
* Speed?


### Control Command - Rest
Arguments:
* duration

Just rest doing nothing for this long.

### Control Command - WaitForCompletion
Arguments:
* duration

Wait for previously issued channel command to complete, then proceed with command interpretation.

### Control Command - BeginLoop
Begin the loop of commands until EndLoop command is encountered.

### Control Command - EndLoop
Complete the loop started with BeginLoop.

## Example of a Program

A fully automated autonomous panner could execute command like this:
~~~~
BeginLoop
  Rest 5s
  PanTo -1000
  WaitForCompletion
  PanTo 1000
  WaitForCompletion
EndLoop
~~~~



