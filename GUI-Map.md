This is a state diagram for the GUI.
![GUI Map](https://github.com/asokolsky/Panner/blob/master/doc/GUImap.png)

## Screen elements
For consistency sake we have:
* Screen title bar - has title and common icons, e.g. for wireless connection and battery
* Screen-specific "client area"
* At the bottom - labels for soft buttons
* Left button does not change the screen
* Right button changes the screen

Seems that we will need push buttons on left and right and a 5-way switch or a joystick in the middle.  Middle button push is equivalent to Left button(?)

## Direct Control Screen
Offers operator a direct control over camera position.

```
Direct Control      
  Pos:    -123       
  Speed:   123       

[] [⇆] [Edit]
```
[⇆] adjusts pan.<br>
[Edit] moves into edit screen


## Edit Program Screen
Shows the list of program steps and offers opportunity to edit those.  Later such a program can be downloaded from SD card or from a remote terminal.  Name of the program can be displayed in a title bar.

```
Edit - Foobar
  Rest:   5       
  Pan:   -247       
  ˅
[Sel] [⇵] [Run]
```
[Sel] jumps between the editable step arguments.<br>
[⇵] adjusts the value for the step argument.<br>
[Run] Moves into the execute program state. Also saves the program.<br>
˅ and ˄ (0709 and 0708 from http://www.scrollseek.com/wd/html_symbols_complete.html) indicate list continuation.  

Thus after few [Sel] the screen will look like:

```
Edit
  ˄
  Rest:   9
  ˅
[Sel] [⇵] [Run]
```


## Program Run Screen

### Program Run Screen - Running
Is displayed while a program is being executed.

```
Running - Foobar
  Pos:    -123       
  Speed:   123       

[Pause] [] [Stop]
```
[Pause] pauses program execution.  Moves into Paused screen.
[Stop] moves into Edit screen.

### Program Run Screen - Paused
```
Paused - Foobar
  Pos:    -123       
  Speed:   123       

[Run] [] [Stop]
```
[Run] resumes paused program execution.  Moves into Running screen.
[Stop] moves into Edit screen.

Symbols: ←↑↓→ are 8592, 8593, 8595, 8594. ↔ 8596, ↕ 8597, ⇆ 8646, ⇵ 8693, ▶ 9654, ◼ 9724 from http://www.scrollseek.com/wd/html_symbols_complete.html




