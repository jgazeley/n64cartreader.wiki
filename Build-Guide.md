See the [Parts List](https://github.com/jgazeley/n64cartreader/wiki/Parts-List) and [Tools Required](https://github.com/jgazeley/n64cartreader/wiki/Tools-Required) before getting started.

**Step 1**:<br> Solder the pin headers for the MEGA 2560 PRO, SD card module, and Clock generator. _This is not a soldering tutorial but there are plenty of great resources on YouTube and elsewhere online for soldering tips._

I typically place the pin headers facing down for all of these parts. See the parts list for the "top" of each module.

The MEGA 2560 PRO has a spare 2x3 pin header that should not be soldered to the board. Only solder the 2x16, 2x21, and the 2x6 header for pins D48-D53. See red boxes below for the required pins.

![](https://preview.redd.it/w5mz2jj8e5t81.png?width=505&format=png&auto=webp&s=e2e1ee9610861873a7c9a2bdc7639d27dfccd181)<br>
_Solder only the pin headers in the red boxes. Do not solder the ICSP pins._<br><br>

**Step 2**:<br> Solder the MEGA 2560 PRO, SD card module, Clock generator, N64 Cartridge Slot, and 1K resistor to the circuit board. Then, cut the N64 controller extension cable to size, and solder the red, white, and black wires within the cable sleeve to the circuit board. Make sure to cut the correct side of the controller cable. Test it with your controller to make sure it is the correct plug.

![](https://preview.redd.it/1pcxrmyos5t81.jpg?width=4032&format=pjpg&auto=webp&s=1a5734eec4357344d3cb2a9d16499cf1fae0a6aa)
_With my PCB, the cartridge slot should be inserted as pictured._<br><br>

**Controller wiring:**

Red -> 3.3 volts<br>
White -> D7 on MEGA 2560 PRO<br>
Black -> Ground<br>
The 1K resistor goes between 3.3V and the D7 data line (pin 21 on N64 cartridge)<br>

![](https://preview.redd.it/er70nb3fh5t81.png?width=1761&format=png&auto=webp&s=4e94741113ee7965d6a86781b564b26328ba7f6b)
_Red - 3.3 V; White - D7 (Arduino data); Black - GND_<br><br>

**Step 3**: (Optional)<br>  Add hot glue to the solder joints of the controller cable, and to the controller port to secure it to the PCB. As long as the three connections are made to 3V3, D7 and GND, the port should function. Some people might prefer to cut the cable longer and let it hang away from the board. Do what you think looks best and whatever keeps the cable and connections secure. If you use my circuit board there are some holes to zip tie the port to for additional support. Make sure the zip tie "fastener" end is opposite the cartridge slot or it will block the cartridge from inserting.

![](https://preview.redd.it/uxqutl21m5t81.jpg?width=6040&format=pjpg&auto=webp&s=a600b251aae2293782acbf4ed28628226f9d8eaf)
_Controller port soldered to the board; glued and zip tied for stability_<br><br>

**Full Wiring Schematic:**

Shouldn't be necessary with one of my custom PCBs but here is the schematic for the N64 cartridge connections. The 50-pin N64 pinout is inside the rectangle, and the Arduino connections are shown on the left and right side. VCC is 3.3 volts.

![](https://preview.redd.it/mzwpu3ugi5t81.png?width=1580&format=png&auto=webp&s=ca24d4ed7d4ba1901b0f6e29f71bac215804d437)
_This is for reference if doing a custom build. My PCB takes care of all of these connections._<br><br>

**Step 4**: (Optional but highly recommended)<br>
Refer to the wiring schematic above and use a multimeter to double check all of the connections. For instance AD13 on the N64 (cartridge pin #5) should be connected to A13 on the Arduino, and EEPROM_CLK (cartridge pin #19) should be connected to CLK1 on the clock generator module. Use the continuity feature on the multimeter to check all these connections which will beep and/or display something when there is continuity. _This is not a tutorial on using a multimeter, but there are plenty of great YouTube videos and other resources to learn the basics._<br><br>

**Spot Check:** This is what everything looks like attached to the board.

![](https://preview.redd.it/9ufgm38ds5t81.jpg?width=4032&format=pjpg&auto=webp&s=2e3d2e976ca8fd3faef4e8d7b975a4773e7084fb)
_At this point it should look something like this._