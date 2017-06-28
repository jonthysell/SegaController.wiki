Sega Genesis / Mega Drive controllers use a standard DB9 serial port.

## Pin Layout ##

Host = the game/system/computer that the controller is connected to.

1. DB9 Pin 1 - Input pin, set by the controller.
2. DB9 Pin 2 - Input pin, set by the controller.
3. DB9 Pin 3 - Input pin, set by the controller.
4. DB9 Pin 4 - Input pin, set by the controller.
5. DB9 Pin 5 - +5V.
6. DB9 Pin 6 - Input pin, set by the controller.
7. DB9 Pin 7 - Output pin, set HIGH / LOW by the host.
8. DB9 Pin 8 - Ground.
9. DB9 Pin 9 - Input pin, set by the controller.

## High-Level Algorithm (3-Button GamePad) ##

1. Output HIGH/LOW to the select (DB9 Pin 7) pin.
2. Read the six input pins according to the table - if the button is being pressed, the pin will be pulled LOW.

| Select (Pin 7) | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Pin 6 | Pin 9 |
|----------------|-------|-------|-------|-------|-------|-------|
| LOW            | Up    | Down  |       |       | A     | Start |
| HIGH           | Up    | Down  | Left  | Right | B     | C     |

## Resources ##

* [Charles Rosenberg’s Sega Six Button Controller Hardware Info](http://www.cs.cmu.edu/~chuck/infopg/segasix.txt)
* [Six Button Control Pad (Mega Drive) on SegaRetro](http://www.segaretro.org/Six_Button_Control_Pad_(Mega_Drive))