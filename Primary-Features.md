# Primary Features
###  This firmware implements quite a few additional feature that the stock firmware lacks:

#### ~ Manual Leveling Menu ~
* Menu items to move the nozzle to the four corners and the middle in order to level the bed using the leveling knobs

#### ~ Z Offset Menu ~
* Menu for tuning in the Z offset of the printer
* Live adjust mode moves the Z axis as you change the offset for easy testing
* Microstep buttons allow for incrementally moving the z axis just 0.01mm

#### ~ Preheat Menu ~
* Allow utilization up to 5 of marlins default preheat profiles
* Labels and default can all be customized in configuration.h
* Preheat settings can also be adjusted on screen in Control>Temperature>'preheat-label'
* Preheat mode allows you to select regular preheat or bed only, for cleaning/leveling

#### ~ Change Filament ~
* If FILAMENT_LOAD_UNLOAD_GCODES is disabled this item simply runs an M600 filament change command
* If load/unload commands are enabled this will open a dedicated filament change menu
* From the menu you can choose to load, unload, or change filament based on M600/M701/M702 commands