# Getting Started With the Panner.  For End User.

Once you power up the system you end up at the _Direct Control Screen._  

## Direct Control Screen

Pan left and right using a central joystick.  Observe how the speed is increased by a factor of 3 once you hold the joystick for more than a 2 secs.  Observe how quite the motors are.  This is partially due to the motor drivers - TMC2100 operated in stealthChop mode.

While on this screen, press a central joystick button.  A way-point definition dialog pops up.  You can define a new way-point or you can redefine an existing one.  Way-points are important and will be later used to program panner movements.

While you are here, check out the _Settings Screen_.  Go there to increase the speed, max speed and acceleration of the panner.  Then come back and press the right soft button to get to the _Way-point Screen_.

## Settings Screen

Observe how you can use joystick up/down to increase/decrease the numeric value of the settings.<br>
Observe how auto-repeat works.<br>
Jump to the next value by pressing the joystick.<br>
Long press on the joystick will allow you to reset the settings to factory defaults.<br>
Settings are stored in the non-volatile storage, so that the values are preserved between shutdowns.

## Way-point Screen

On this screen you have the display of the current panner position as well as the list of way-points defined before.  You totally need way-points in order to proceed, so if you never bothered to define those, you'd better get back to the _Direct Control Screen_ and define the way-points there.

Select a way-point by pressing joystick up/down.<br>
Press on the joystick to move the panner to the position associated with the selected way-point.<br>
Long press on the joystick to delete the way-point.

Once you happy with the way-points, press on the soft button marked Program.

## Program Editor

Here you have a rudimentary GUI for editing program steps or commands.  Commands are by default non-blocking, meaning that by they are executed immediately and the program proceeds to the next step.  Read more about command interpreter [here](Command Interpreter).

To jump between the steps just press the joystick.<br>
To increase/decrease value of the step argument press joystick up/down.

A typical program would be a loop of moves between two way-points.

Once the program is developed you press right soft button to execute it - and you get to a _Run Screen_

## Run Screen

Here you can see main attributes of the interpreter.<br>
You can also _Pause_ the program or just _Stop_ it and get back to editing the program.

## Pause Screen

From here you can resume the program or just stop it and get back to editing i.



