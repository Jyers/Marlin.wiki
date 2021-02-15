### What is Extensible UI?
Extensible UI is one of Marlin's primary structures for implementing displays like that of the Ender 3 V2, allowing for the use of base Marlin UI functions and calls.

![](https://github.com/Jyers/Marlin/blob/Ender_3_V2_Extensible_UI/Images/ExtUI.JPG)

### What is the Benefit of Extensible UI?

#### Code:

A lot of the benefits ExtUI are to do with how it is coded. The original code for the E3V2 display required many, many additions to the marlin base code specifically for that display. As you can imagine this is a very inefficient way of coding a display. ExtUI allows for display functions to run off the same UI calls and functions that any other display would use, making it not only more efficient to program, but much better connected to the Marlin UI system.

#### Features:

Due to the fact that ExtUI allows much better implementation of Marlin functions into the display, the new firmware behaves much more like other popular LCDs. This includes status updates in the status area for Marlin events and M117 messages as well as a more robust popup system, especially for user confirm actions such as M0 and M600 commands.