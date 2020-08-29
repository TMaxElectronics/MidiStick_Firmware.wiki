[TBD]

# I am getting the error "stick is still playing notes", even though there is nothing playing. Why the hell does this happen?
The controller is unable to write data if there are still notes playing, and since a silent part of the song looks the same as the song being stopped, you will have to press the midi panic button to tell the stick, that in deed you don't want to play the song anymore at the moment.

This is to protect your coil. When the controller writes data to flash, there will be glitches in the audio output (where it will remain at the level it was at when the write started) which means, that if the output was on when the write started you might get a 1-2ms on pulse, which the coil would not be happy about.

The reason for this, is the requirement to disable all interrupts during NVM operations. [Look at this line](https://github.com/TMaxElectronics/MidiStick_Firmware/blob/306185936e1f2e57ad992377aa9699b5b65f85f0/ConfigManager.c#L256)
The output off is an interrupt too, so if they are disabled while the output is one, it will not be switched off. 