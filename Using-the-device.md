**Set up the microSD card**:<br>
Before using, be sure you have a FAT32/exFAT formatted microSD card that is 4 GB or larger. You will get an `SD Error` if you try to operate the device without a microSD card.<br><br>Download the [n64.txt](https://raw.githubusercontent.com/sanni/cartreader/master/sd/n64.txt) file ( **Windows users**: Right-click and `Save as` -> `n64.txt` ) and place in the root directory of the microSD card.<br> 


***

The device can be controlled multiple ways:<br>

**Windows users**:<br> I recommend downloading [PuTTY](https://www.putty.org/) to control the device. In Windows, go to `Device Manager`, select `Ports` and the device should show up as COM# (# will vary). In PuTTY, select `Connection Type: Serial` and enter COM# (# being the # you see in Device Manager, see images for an example). Make sure `Speed is set to 9600`. You can save your configuration by entering a name and using the `Save` button. Then you can load the configuration using `Load`.<br><br>
See image for example of my saved `N64 Cart Reader` configuration.
![putty](https://user-images.githubusercontent.com/89006649/163255730-a5c36813-b4a7-441c-adde-c2492dd997ba.jpg)
![Annotation 2022-04-14 183507](https://user-images.githubusercontent.com/89006649/163604658-b2aab430-033e-42ee-a7ea-eb7b9bac352f.png)


***
<br>

**Linux/Mac users**:<br> I recommend using `screen`. Determine the USB device name (example: /dev/ttyUSB0 or /dev/ACM0) and then enter `sudo screen /dev/tty<device name>` where `<device name>` is USB0, ACM0, or whatever the device is called on your system. 

To determine device name:

Make sure the N64 cart reader is not connected, and then enter the following:<br>
`ls /dev/tty* > temp1`<br>

Now you can connect the N64 cart reader to the USB port, and then enter the following:<br>
`ls /dev/tty* > temp2`<br>

The device name can then be determined by typing:<br>
`diff temp1 temp2`<br>

This should display the device name. In my case it is **/dev/ttyACM0**.

You can then remove the temp files:<br>
`rm temp1 temp2`

Use the device name to connect to the device with `screen`:<br>
`sudo screen /dev/ttyACM0`

![linuxscreen](https://user-images.githubusercontent.com/89006649/163265971-f920e5ec-869a-4713-bbe3-6912077eefaa.png)
![linuxscreen2](https://user-images.githubusercontent.com/89006649/163267268-a647b314-ba43-4a40-8c08-f821a90bd8b0.png)

***
<br>

**Android users**:<br> Download the app [Serial USB Terminal](https://play.google.com/store/apps/details?id=de.kai_morich.serial_usb_terminal&hl=en_US&gl=US) and import [this](https://raw.githubusercontent.com/jgazeley/n64cartreader/main/n64cartreader.txt) configuration file for easy setup. A [USB OTG adapter](https://www.google.com/search?q=usb+otg+adapter&rlz=1C1ONGR_enUS996US996&oq=USB+OTG+adapter&aqs=chrome.0.35i39j0i512l9.1758j0j7&sourceid=chrome&ie=UTF-8) is also required.<br><br>

![android](https://user-images.githubusercontent.com/89006649/171938872-d692c80f-fe8c-4ee9-9113-56fd095a9bde.png)
