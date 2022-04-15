* Every other time you select `Game Cartridge` (_option '0' in the main menu_), there will be a message saying `Clock generator not found...`. Just ignore the message if you see it and select the option again and it will go through. This seems to be a bug in the source code.

* If you use the `Write ControllerPak` option in the `Controller` menu (_option '1' in the main menu_), the system will write and then verify the new MPK file. It's often the case that it takes several attempts before the file is verified. I changed the code to loop the write attempts until the verification is OK so you don't have to try manually over and over. Sometimes an MPK write might seem "stuck", but just let it run and it will eventually verify. Look for the `Verifying.... OK` message.
![mpk](https://user-images.githubusercontent.com/89006649/163607342-d75ddb66-4a1a-47b2-88ca-d33c5f754307.png)

* Just like a real N64, sometimes you need to clean the contacts of your game cartridge with isopropyl alcohol and a q-tip for a good read. There is also the infamous "blow" method of blowing air on the contacts, which sometimes seems to work but probably doesn't. If the game title text is all garbled up and/or there is a `Gamepak Error`, the cartridge is not reading properly and needs adjusting. It is also likely the cartridge is not seated correctly if a ROM dump checksum does not match. See below for examples of bad reads.<br>
![THPS](https://user-images.githubusercontent.com/89006649/163607454-d823e7a7-48d4-445f-a9a2-1c160c8e53b5.jpg)<br>
_Should say 'TONYHAWKPROSKAT'_<br><br>
![THPS2](https://user-images.githubusercontent.com/89006649/163607464-08403f65-06f5-4dbb-9478-fdd95e7d8c5f.jpg)<br>
_There is no Gamepak Error but the text for "TONYHAWKPROSKAT" is not displaying correctly. The cartridge needed adjusting._<br><br>
![ZELDA](https://user-images.githubusercontent.com/89006649/163607468-94402aef-8222-4e58-b3ff-09fa96d1769e.jpg)<br>
_Should say 'THELEGENDOFZELD'_<br><br>
![ZELDA2](https://user-images.githubusercontent.com/89006649/163607473-ce7c4c03-c6d3-44eb-82ee-897146baf1b7.jpg)<br>
_Should say 'THELEGENDOFZELD'_<br><br>

More known issues on the sanni Cart Reader github page. This is a custom build so not everything is applicable to this N64 only reader. [https://github.com/sanni/cartreader/wiki/Known-issues](https://github.com/sanni/cartreader/wiki/Known-issues)