This is a state diagram for the GUI.
![GUI Map](https://github.com/asokolsky/Panner/blob/master/doc/GUImap.png)

## Screen elements
For consistency sake every screen has:
* Title bar - with title and common icons, e.g. for wireless connection and battery status
* Screen-specific "client area"
* At the bottom - labels for soft buttons
* Left button (most likely) does not change the screen.  Prev button?
* Right button changes the screen.  Next button?

## User Input Gathering Controls
Seems that we will need [push buttons](https://www.adafruit.com/products/1119) on left and right and a [5-way switch](https://www.adafruit.com/product/504) or a joystick in the middle.

## Direct Control Screen
Offers operator a direct control over camera position and allows to drop way-points.

```
Direct Control      
  Pos:    -123       
  Speed:   123       
Drop wpoints by middle click.
[i] [←◆→] [WPoints]
```
[i] displays About screen.<br>
[← →] adjusts pan.<br>
[◆] Drops a way-point.<br>
[WPoints] moves into a way-points screen.<br>

## Way-Points Screen
Lists the way-points. Allows user to select the way-point, move the camera to a corresponding position.  Allows user to remove a way-point.
```
WayPoints      
  A:   -123       
 >B:   123       
  C:   123       

[Del/Ctrl] [↑◆↓] [Edit]
```
[Del] Deletes currently selected way-point.<br>
[Ctrl] Long click moves into direct control screen.<br>
[↑↓] Selects a way-pont.<br>
[◆] Moves camera into the position associated with a current waypoint.<br>
[Edit] Moves into the edit program screen.

There are a total of 12 way-points.  Upon startup they are initialized with values corresponding to 12 equidistant positions from 0° to 180°.

## Edit Program Screen
Shows the list of program steps and offers opportunity to edit those.  Later such a program can be downloaded from SD card or from a remote terminal.  Name of the program can be displayed in a title bar.

```
Edit - Foobar
  Rest:   5       
  Pan:   -247       
  ˅
[Sel/WPoints] [⇵] [▶]
```
[Sel] click jumps between the editable step arguments.<br>
[WPoints] long click jumps to way-points screen.<br>
[⇵] adjusts the value for the step argument.<br>
[Run] Moves into the execute program state. Also saves the program.<br>
˅ and ˄ (0709 and 0708 from http://www.scrollseek.com/wd/html_symbols_complete.html) indicate list continuation.  

Thus after few [Sel] the screen will look like:

```
Edit
  ˄
  Rest:   9
  ˅
[Sel] [⇵] [▶]
```


## Program Run Screen

### Program Run Screen - Running
Is displayed while a program is being executed.

```
Running - Foobar
  Pos:    -123       
  Speed:   123       

[II] [] [◼]
```
[II] pauses program execution.  Moves into Paused screen.
[◼] moves into Edit screen.

### Program Run Screen - Paused
```
Paused - Foobar
  Pos:    -123       
  Speed:   123       

[▶] [] [◼]
```
[▶] resumes paused program execution.  Moves into Running screen.
[◼] moves into Edit screen.

Symbols: ←↑↓→ are 8592, 8593, 8595, 8594. ↔ 8596, ↕ 8597, ⇆ 8646, ⇵ 8693, ▶ 9654, ◼ 9724, ▐▐	2x9616 
from http://www.scrollseek.com/wd/html_symbols_complete.html
