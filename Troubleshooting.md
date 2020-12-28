# What to check if the stick doesn't play notes

1. <details>
       <summary>Is it being recognised by your PC? You should see you sticks audio channel in the device manager and hear the USB connect sound.</summary>
       <p>If this does not happen the software might have crashed, or failed completely.</p>
       <p>First you should just try to unplug it and plug it back in, if this does not help you will have to perform a <a href="https://github.com/TMaxElectronics/MidiStick_Firmware/wiki/Un-bricking-a-MidiStick"> firmware recovery </a>
   </details>
2. <details>
       <summary>Is a valid coil configuration selected? The Stickfigurator should show at least one in green.</summary>
       <p>Select a configuration, or create a new one as shown on the <a href="https://github.com/TMaxElectronics/MidiStick_Firmware/wiki/Getting-started"> getting started page </a></p>
   </details>
3. <details>
       <summary>Are there valid VMS presets saved in the stick (updates delete these!)? You should see entries in the midi programms section in the Stickfigurator, and they must not be orange.</summary>
       <p>If there are none there, you should load the example preset by selecting the synth and going to [top bar] File > "import config to {Synth name}"</p>
       <p>If they are colored orange it means that they have unsaved data, or might not be in the stick at all. You should click on "Save changes to  device" to write them into the stick.</p>
   </details>
3. <details>
       <summary>Is the midi-data getting to the stick? You should see the data LED flash when music is playing.</summary>
       <p>Make sure that the stick is selected as the output device in your midi player.</p>
       <p>If the stick was re-connected or re-started you might have to re-select it (and potentially re-start the player)</p>
   </details>
3. <details>
       <summary>Is the stereo position and midi volume set correctly?</summary>
       <p>If the midi volume is turned down the stick won't do anything.</p>
       <p>It will also not do anything if the stereo position is outside the range, in which the volume is >0. You can either increase the stereo width in the Synth settings (wiki-page for that is still TBD ☹️), or change the midi pan in your player until you hear something again</p>
   </details>
