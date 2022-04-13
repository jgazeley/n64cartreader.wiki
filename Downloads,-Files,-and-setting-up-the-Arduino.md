[Flashing the Arduino (MEGA PRO 2560)](https://github.com/sanni/cartreader/wiki/How-to-flash-the-Arduino) - Portable install download with Arduino IDE and necessary sanni Cart Reader code included

[PCB KiCAD file](https://github.com/jgazeley/n64cartreader/blob/main/main_pcb.kicad_pcb) - From the sanni Cart Reader wiki, [here](https://github.com/sanni/cartreader/wiki/How-to-order-a-PCB) are the details on ordering a custom PCB board. Alternatively, I have boards printed and ready to go that I can provide for anyone interested. PM for details.

Flash the Arduino (MEGA PRO 2560) using the Arduino IDE. [This page](https://github.com/sanni/cartreader/wiki/How-to-flash-the-Arduino) on the sanni Cart Reader wiki has the details for downloading the Arduino IDE program and setting up the drivers for the MEGA PRO 2560 if necessary. Before uploading the code, make the following changes to the options.h file:

_Some code needs to be "uncommented". Remove the '//' before the following lines. You can also highlight the line and press "CTRL + /" to uncomment or comment a line._

Under Hardware configuration, remove the double slashes '//' from before the line '#define SERIAL_MONITOR'

Under the Global Options section, change '#define startMenu mainMenu' to '#define startMenu n64Menu'

Under N64 Options, remove the double slashes '//' from before '#define clockgen_installed'

Under the Disable Modules section, comment out all game systems except N64. Select the lines and press 'CTRL + /' or add two slashes '//' before each line. See images below for the relevant sections of the options.h file.

![](https://preview.redd.it/v6rsmf2op5t81.jpg?width=1915&format=pjpg&auto=webp&s=e921129d4ee4d26eae15958ce0b5e9143465a3db)
Remove the double slashes '//' from the '#define SERIAL_MONITOR' line.

![](https://preview.redd.it/q33cyv9pp5t81.jpg?width=1920&format=pjpg&auto=webp&s=a02ea00418a49812e5b488f1b6ce22201f379227)
Change '#define startMenu' to 'n64Menu' | Remove the double slashes '//' from '#define clockgen_installed' | Add double slashes '//' to "Disable Modules" section for all except N64.

_Step 6_: Prepare your SD card by formatting it to FAT32 and copying the n64.txt file to the root directory of the SD card.

_Step 7_: Connect to the device to ensure everything is working**.** The device is completely powered through USB, and must be controlled with either a computer or an Android phone or tablet.

You can use the Arduino IDE serial monitor to control the device and test that it is working correctly. In the Arduino IDE go to Tools/Serial Monitor. In the bottom right, make sure "No line ending" and "9600 baud" are selected from the drop down menus.

![](https://preview.redd.it/qck8owzgu5t81.jpg?width=1139&format=pjpg&auto=webp&s=9d4825ccb6c36a43417481a3134202c0d016a78d)
Make sure 'No line ending' and 9600 baud are selected.