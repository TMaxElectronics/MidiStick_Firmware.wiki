__IMPORTANT__ only do this if the stick is not detected by the software anymore. This process will __erase ALL settings__ on the stick. If you just want to update the firmware you can do so like this (link TBD).

To recover a midi-stick that was bricked you'll need something that can bridge to contacts (I recommend some tweezers), a USB-UART bridge (you can even use an arduino for this) and the connection cable for the aux input.

# Preparing everything
First connect the UART bridge to the stick as detailed [here](https://github.com/TMaxElectronics/MidiStick_Firmware/wiki/The-AUX-connector).
Then bridge the GND and REC pin on the programming header like you see in the picture at the end of the page (I still don't know how to down-size images here...) and plug the device in. You should see the red LED flash quickly now, as the stick erases the flash. Wait until it is lit continuously and then proceed to the next step.

# Running the recovery
Open the recovery utility by going to "Help -> Bricked device Firmware recovery" in the configuration software and load a firmware (I recommend using the latest from GitHub).
Then make sure that the correct serial port is selected in the dropdown menu next to the "GO!" button. When everything is ready hit go and the new firmware will be programmed. During the process the green LED will turn on while data is received and the stick should boot as soon as the process is complete.
If the blue LED starts flashing, there was an error and you should check the connections and start over.

# After recovering a stick
Because the communication is only one way there is no was for the PC to verify what has been written into the flash and you should run a normal firmware update as soon as possible to make sure the software is valid.

![connection](https://tmax-electronics.de/wp-content/uploads/2020/09/Recovery-Connection-scaled.jpg)