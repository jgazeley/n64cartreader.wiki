This is a guide on how to make your own N64 Rom/Save dumper. I provided links to the necessary parts so you can source your own if desired. Here is an example of the working device:

![](https://preview.redd.it/cac7620gf5t81.jpg?width=1920&format=pjpg&auto=webp&s=896758fc1f4c4fccb5352e493c40cdd26b6f3a1f)
_Device can be powered and controlled with Android phones and tablets_

***

**Tools required:**

Soldering iron
Wire cutters
Hot glue gun *Optional
Multimeter (not pictured) *_Optional but highly recommended_

![](https://preview.redd.it/iu4y8hu4f5t81.jpg?width=4032&format=pjpg&auto=webp&s=484101c973fe566710b95aae48029905230750f8)


***

**Parts List:**

Printed circuit board (see more below)<br>
[MEGA PRO 2560](https://www.amazon.com/dp/B07TGF9VMQ/?coliid=I2EKJHKCM3EWXH&colid=2D9YZCU5L0Q8Z&psc=1&ref_=lv_ov_lig_dp_it)<br>
[SD Card Module](https://www.amazon.com/dp/B08CMLG4D6/?coliid=I3SOXN6UT9UUSA&colid=2D9YZCU5L0Q8Z&psc=1&ref_=lv_ov_lig_dp_it)<br>
[Clock Generator](https://www.amazon.com/dp/B00SK8LNYG/?coliid=I2V2BTKHZ6KJ7U&colid=2D9YZCU5L0Q8Z&psc=1&ref_=lv_ov_lig_dp_it)<br>
[N64 Controller Extension](https://www.amazon.com/dp/B08TLXZ5B6/?coliid=I2G7QOP29RWDR&colid=2D9YZCU5L0Q8Z&psc=1&ref_=lv_ov_lig_dp_it)<br>
[1K ohm resistor](https://www.amazon.com/dp/B0185FJ6L0/?coliid=I1U7XC9HBRJS1M&colid=2D9YZCU5L0Q8Z&psc=1&ref_=lv_ov_lig_dp_it) (x1)<br>
[N64 Cartridge Slot](https://www.ebay.com/itm/363620883667)<br>
4GB+ SD card (formatted to FAT32)<br>
Zip tie (x1)<br>

![](https://preview.redd.it/ciylewubf5t81.jpg?width=4032&format=pjpg&auto=webp&s=f52b22560592b94f0f0c511febdc4765fc3d2d59)
_Parts required for assembly_

I provided links to all of the parts so you can source them yourself. I also have full build kits available with all of the parts required if anyone is interested. PM for more info.

***

**Downloads and Files Required:**

Arduino IDE (see Flashing the Arduino (MEGA PRO 2560) for portable install download with necessary sanni Cart Reader code included)

Printed circuit board KiCad file. From the sanni Cart Reader wiki, here is details on ordering a custom PCB board. Alternatively, I have boards printed and ready to go that I can provide for anyone interested. PM for details.

***

**Build Guide:**

_Step 1_: Solder the pin headers for the MEGA PRO 2560, SD card module, and Clock generator. This is not a soldering tutorial but there are plenty of great resources on YouTube and elsewhere online for soldering tips.

I typically place the pin headers facing down for all of these parts. See the parts list image above for the "top" of each module.

The MEGA PRO 2560 has a spare 2x3 pin header that should not be soldered to the board. Only solder the 2x16, 2x21, and the 2x6 header for pins D48-D53. See red boxes below for the required pins.

![](https://preview.redd.it/w5mz2jj8e5t81.png?width=505&format=png&auto=webp&s=e2e1ee9610861873a7c9a2bdc7639d27dfccd181)
Solder only the pin headers in the red boxes. Do not solder the ICSP pins.

_Step 2_: Solder the MEGA PRO 2560, SD card module, Clock generator, N64 Cartridge Slot, and 1K resistor to the circuit board. Then, cut the N64 controller extension cable to size, and solder the red, white, and black wires within the cable sleeve to the circuit board. Make sure to cut the correct side of the controller cable. Test it with your controller to make sure it is the correct plug.

![](https://preview.redd.it/1pcxrmyos5t81.jpg?width=4032&format=pjpg&auto=webp&s=1a5734eec4357344d3cb2a9d16499cf1fae0a6aa)
With my PCB, the cartridge slot should be inserted as pictured.

**Controller wiring:**

Red -> 3.3 volts
White -> D7 on MEGA 2560 PRO
Black -> Ground
The 1K resistor goes between 3.3V and the D7 data line (pin 21 on N64 cartridge)

![](https://preview.redd.it/er70nb3fh5t81.png?width=1761&format=png&auto=webp&s=4e94741113ee7965d6a86781b564b26328ba7f6b)
Red - 3.3 V; White - D7 (Arduino data); Black - GND

**Full Wiring Schematic:**

Shouldn't be necessary with one of my custom PCBs but here is the schematic for the N64 cartridge connections. The 50-pin N64 pinout is inside the rectangle, and the Arduino connections are shown on the left and right side. VCC is 3.3 volts.

![](https://preview.redd.it/mzwpu3ugi5t81.png?width=1580&format=png&auto=webp&s=ca24d4ed7d4ba1901b0f6e29f71bac215804d437)
This is for reference if doing a custom build. My PCB takes care of all of these connections.

_Step 3_: (Optional) Add hot glue to the solder joints of the controller cable, and to the controller port to secure it to the PCB. As long as the three connections are made to 3V3, D7 and GND, the port should function. Some people might prefer to cut the cable longer and let it hang away from the board. Do what you think looks best and whatever keeps the cable and connections secure. If you use my circuit board there are some holes to zip tie the port to for additional support. Make sure the zip tie "fastener" end is opposite the cartridge slot or it will block the cartridge from inserting.

![](https://preview.redd.it/uxqutl21m5t81.jpg?width=6040&format=pjpg&auto=webp&s=a600b251aae2293782acbf4ed28628226f9d8eaf)
Controller port soldered to the board; glued and zip tied for stability

_Step 4_: (Optional but highly recommended) Refer to the wiring schematic above and use a multimeter to double check all of the connections. For instance AD13 on the N64 (cartridge pin #5) should be connected to A13 on the Arduino, and EEPROM_CLK (cartridge pin #19) should be connected to CLK1 on the clock generator module. Use the continuity feature on the multimeter to check all these connections which will beep and/or display something when there is continuity. This is not a tutorial on using a multimeter, but there are plenty of great YouTube videos and other resources to learn the basics.

**Spot Check:** This is what everything looks like attached to the board.

![](https://preview.redd.it/9ufgm38ds5t81.jpg?width=4032&format=pjpg&auto=webp&s=2e3d2e976ca8fd3faef4e8d7b975a4773e7084fb)
_At this point it should look something like this._

_Step 5_: Flash the Arduino (MEGA PRO 2560) using the Arduino IDE. This page on the sanni Cart Reader wiki has the details for downloading the Arduino IDE program and setting up the drivers for the MEGA PRO 2560 if necessary. Before uploading the code, make the following changes to the options.h file:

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

Alternatively, the device can be controlled in other ways:

For Windows systems: I recommend downloading PuTTY to control the device. Go to "Device Manager", select "Ports" and the device should show up as COM# (# will vary). In PuTTY, select Connection Type: "Serial" and enter COM# (# being the # you see in Device Manager, see images for an example). Make sure Speed is set to "9600". You can save your configuration by entering a name and using the Save button. Then you can load the configuration using Load. See images for example.

Linux/Mac users: I recommend using screen. Determine the USB device name (example: /dev/ttyUSB0 or /dev/ACM0) and then enter sudo screen /dev/tty<device name> where <device name> is USB0, ACM0, or whatever the device is called on your system.

Android users need the app Serial USB Terminal and a USB OTG adapter.
![Screenshot_20220317-013020](https://user-images.githubusercontent.com/89006649/163248865-da5706ab-1241-4c55-8b6c-3c2b1868ea7b.png)

That should pretty much do it, enjoy! See the sanni github wiki for more details, keeping in mind this is a custom build without many of the features on a regular sanni cart reader. PM me if you have questions.