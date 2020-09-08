The midi programs are used as presets for any sound generation effects (which at the moment is only ADSR) and can be selected with the midi bank select command (selecting an instrument in you midi software). This allows you to make different "instrument" presets and recall them automatically when the software starts playing the song. All effects scale the volume from between the maximum (given by maxOnTime, volume, velocity and stereo) to the minimum on time.

The stick will load the preset with the given index as soon as a bank select command is received, if there is no preset with that index it will load the default one (no ADSR, no note offset, bendrange = 2).
These parameters are best adjusted by playing around. For this there is the "live preview" option which will override any selections made by the midi program command and force the stick to use the ones currently displayed by the software.

# Attac
Yes I know you spell it AttacK but I like the way Attac looks so calm down 😋
This parameter controls how fast the volume reaches the target level after the note on command. More specifically: the time set here is the time it takes for the signal to double in volume.

# Decay
This is the rate at which the sound gets quieter after the key is pressed down (but __NOT__ released yet). As with the Release this time is the time it takes the signal to half in intensity.

# Sustain
This adjusts the volume to which the note will drop with the decay (so again after the key is pressed down (but __NOT__ released yet))
The "Enable sustain" option turns on the Decay and Sustain parts of the envelope, Since this is ambiguous with a Sustain setting of 100% the checkbox will be removed from version V0.94 and up.

# Release
This is the time it takes the signal to half in volume after a note was switched off.

# NoteOffset
This is a numerical offset that is applied to the midi note number of any note on command and can be used to manually transpose the played notes. This is useful if you want a coil to play everything one octave down for example. It counts the number of semitones (One octave = 12 semitones).

# BendRange
This parameter adjust how far the Pitch Bend command can change the note in octaves. This value is overridden if the song uses the MIDI_RPN_BENDRANGE parameter.

# what's ADSR anyway?
__A__ ttac __D__ ecay __S__ ustain __R__ elease describes how notes change in volume after a key is pressed or released. The standard shape (also called envelope) looks like this:
![ADSR envelope](https://www.researchgate.net/profile/Jyri_Pakarinen/publication/228667658/figure/fig25/AS:393697519783959@1470876211519/Typical-ADSR-envelope-curve-for-controlling-the-signal-level-in-sound-synthesis.png)