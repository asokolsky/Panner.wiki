## Architecture
At the core is a command _interpreter_.  _Commands_ come from RAM today.  Later they will be serialized from file or serial port or from a remote location.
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

## Dependencies
The following libraries are used:
 * (very limited use of) STL.  To make it work you need to jump through hoops as described [here](https://forum.pjrc.com/threads/23467-Using-std-vector).  Specifically
 ** you need to add `-lstdc++`
 * AccelStepper for intelligent control of the stepper motor
 * ILI9341_t3 to communicate with the display - for better performance and APIs I use [blackketter's fork](https://github.com/blackketter/ILI9341_t3) of this library.
 * ILI9341_fonts for fonts

Kudos and my gratitude to the authors of the above libraries.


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



