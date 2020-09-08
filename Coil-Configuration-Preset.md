The coil configs contain settings that are different from coil to coil. These are maximum on-time, maximum combined on-time minimum on-time, maximum duty cycle and note holdoff. They can be written to the device and have to be selected again after a reboot, to prevent accidental over-driving of a coil.

# Creating a new coil config
In the PC software expand the synthesizer that the coil shall be added to, select and then right click on "coil configs" and select "add new coil". Then select the added coil config in the list, adjust the settings and hit save. Now you can right click on the config and select "set as active config" to enable it.

# Maximum on time
This parameter controls the notes on-time. Any effects (like adsr, midi volume, stereo, etc.) will scale down this parameter and the pulses will never be longer than the value set here.

# Maximum combined on-time
This is a parameter used by the duty-limiter and will set the limiting value for the integrated pulse length. There is a better explanation on the duty limiter page [link TBD]. This value has been fixed to 4x the maximum on time for software versions V0.93 and up and will be removed from the UI in V0.94, as the adjustment of it is not necessary and will only cause confusion.

# Minimum on time
This parameter sets the lowest pulse on time that the device will output. This is useful as tesla coils won't start making arcs until a certain length is reached. To allows volume effects to scale just in the range of on-times the tesla coil would actually play instead of having a dead zone on the bottom of the effect. Adjust this parameter by experimenting around until the lowest volume adjustment just barely makes a noise.

# Maximum duty cycle
This is the adjustment for the duty cycle limiter. All tones will play at a constant on-time until the combined duty cycle exceeds the set value, at which point the on time of pulses decreases to keep the duty cycle under the set limit. If you are interested in how I have implemented this there is a wiki page on it [link TBD]

# Note Holdoff
This sets the minimum time between the end of one note pulse and the beginning of another one. This is needed to allow for the primary current to ring down of the driver uses a fixed-frequency start oscillator, as a pulse occurring while there is still current flowing would cause hard switching and high risk of death. This needs to be set by using a scope to measure ring down time and putting that value in here. Keep in mind that if your controller does not use a fixed frequency start like mine (and soon the UD3 😋) you can leave this value set close to zero as the duty limiter will limit the maximum pulse duration for pulses close to one another itself.