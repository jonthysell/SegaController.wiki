Sega Genesis / Mega Drive controllers use a standard DB9 serial port.

## Pin Layout ##

Host = the game/system/computer that the controller is connected to.

1. DB9 Pin 1 - Input pin, set by the controller.
2. DB9 Pin 2 - Input pin, set by the controller.
3. DB9 Pin 3 - Input pin, set by the controller.
4. DB9 Pin 4 - Input pin, set by the controller.
5. DB9 Pin 5 - +5V.
6. DB9 Pin 6 - Input pin, set by the controller.
7. DB9 Pin 7 - Output (select) pin, set HIGH / LOW by the host.
8. DB9 Pin 8 - Ground.
9. DB9 Pin 9 - Input pin, set by the controller.

## The 3-Button Controller ##

The standard 3-button is a simple, passive device that is easy to read. It has 8 total buttons: the Up, Down, Left, and Right directional buttons, and the A, B, C, and Start buttons. The controller maintains two states (whether the select pin is set HIGH or LOW) and reading the buttons requires switching back and forth between those two states and reading the input pins.

### Reading the 3-Button Controller ###

1. Output LOW to the select pin.
2. Read the six input pins according to the table (LOW = the button is being pressed).
3. Output HIGH to the select pin.
4. Read the six input pins according to the table (LOW = the button is being pressed).

| Select (Pin 7) | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Pin 6 | Pin 9 |
|----------------|-------|-------|-------|-------|-------|-------|
| LOW            | Up    | Down  |       |       | A     | Start |
| HIGH           | Up    | Down  | Left  | Right | B     | C     |

## The 6-Button Controller ##

The 6-button controller is more complicated to read, as it has to both report new buttons (X, Y, Z, and MODE) and yet still provide backwards compatibility with games expecting a 3-button controller. To report the extra buttons (and notify the host that the connected controller is in fact a 6-button controller), the controller maintains eight different states and it's up to the host to know how to read the input pins properly.

The rules are as follows:
* The controller's state is maintained by a counter with 8 values (0-7).
* Every time the select pin changes from HIGH to LOW or from LOW to HIGH, the counter increments.
* If more than 1.5 ms elapses with no change in the select pin, then the counter resets to 0.
* Most games run at 60 frames per second, reading the controller once per frame, or every 16.6 ms, giving time for the controller to reset.
* The first 4 states (0-3) report buttons like a 3-button controller, so most games don't even know there's something different connected.

### Reading the 6-Button Controller ###



## Resources ##

* [Charles Rosenberg’s Sega Six Button Controller Hardware Info](http://www.cs.cmu.edu/~chuck/infopg/segasix.txt)
* [Six Button Control Pad (Mega Drive) on SegaRetro](http://www.segaretro.org/Six_Button_Control_Pad_(Mega_Drive))