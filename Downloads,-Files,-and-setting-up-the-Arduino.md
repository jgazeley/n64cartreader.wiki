[Flashing the Arduino (MEGA PRO 2560)](https://github.com/sanni/cartreader/wiki/How-to-flash-the-Arduino) - Portable install download with Arduino IDE and necessary sanni Cart Reader code included

[PCB KiCAD file](https://github.com/jgazeley/n64cartreader/blob/main/main_pcb.kicad_pcb) - From the sanni Cart Reader wiki, [here](https://github.com/sanni/cartreader/wiki/How-to-order-a-PCB) are the details on ordering a custom PCB board. Alternatively, I have boards printed and ready to go that I can provide for anyone interested. PM for details.

Flash the Arduino (MEGA PRO 2560) using the Arduino IDE. [This page](https://github.com/sanni/cartreader/wiki/How-to-flash-the-Arduino) on the sanni Cart Reader wiki has the details for downloading the Arduino IDE program and setting up the drivers for the MEGA PRO 2560 if necessary. Before uploading the code, copy the following files and replace the originals:

[Cart_Reader.ino](https://github.com/jgazeley/n64cartreader/blob/main/code/Cart_Reader.ino)<br>
[N64.ino](https://github.com/jgazeley/n64cartreader/blob/main/code/N64.ino)<br>
[options.h](https://github.com/jgazeley/n64cartreader/blob/main/code/options.h)

Prepare your SD card by formatting it to FAT32 and copying the [n64.txt](https://github.com/sanni/cartreader/blob/master/sd/n64.txt) file to the root directory of the SD card.

Connect to the device to ensure everything is working. The device is completely powered through USB, and must be controlled with either a computer or an Android phone or tablet.

You can use the Arduino IDE serial monitor to control the device and test that it is working correctly. In the Arduino IDE go to Tools/Serial Monitor. In the bottom right, make sure "No line ending" and "9600 baud" are selected from the drop down menus.

![](https://preview.redd.it/qck8owzgu5t81.jpg?width=1139&format=pjpg&auto=webp&s=9d4825ccb6c36a43417481a3134202c0d016a78d)
_Make sure 'No line ending' and 9600 baud are selected._