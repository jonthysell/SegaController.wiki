Sega Genesis / Mega Drive controllers use a standard DB9 serial port.

## Pin Layout ##

Host = the game/system/computer that the controller is connected to.

1. DB9 Pin 1 - Input pin, set LOW by the controller when a button is pressed.
2. DB9 Pin 2 - Input pin, set LOW by the controller when a button is pressed.
3. DB9 Pin 3 - Input pin, set LOW by the controller when a button is pressed.
4. DB9 Pin 4 - Input pin, set LOW by the controller when a button is pressed.
5. DB9 Pin 5 - +5V.
6. DB9 Pin 6 - The host outputs either a HIGH or LOW signal to DB9 pin 7 (the select pin).
7. DB9 Pin 7 - Output pin, set HIGH / LOW by the host.
8. DB9 Pin 8 - Ground.
9. DB9 Pin 9 - Input pin, set LOW by the controller when a button is pressed.

## High-Level Algorithm (3-Button GamePad) ##

1. Output HIGH/LOW to the select pin.
2. Read the input pins according to the table - if they're pulled LOW, then the button is being pressed.

## Resources ##

* [Charles Rosenberg’s Sega Six Button Controller Hardware Info](http://www.cs.cmu.edu/~chuck/infopg/segasix.txt)
* [Six Button Control Pad (Mega Drive) on SegaRetro](http://www.segaretro.org/Six_Button_Control_Pad_(Mega_Drive))