This page describes the implementation of the duty limiter in this software and does not contain any info about using the stick.

The dutylimiter in the MidiStick is based on integration of the output signal. If the integrated value exceeds a set threshold (half of the continuous on time limit) the on time is scaled back linearly until (once the maximum c.OT is reached) the output is off completely. The way we control the limiting duty cycle is by controlling the ratio by which the value will decrease when the output is off. If this happens at the same rate as the value increases we get 50% DC but if we do this at only a fifth of that rate we get 10% and so on.

Because of the gradual decrease as the integrated value rises with a too high DC, the actual DC will converge to the set limit after a few cycles. This does indeed mean that for the first 2 or three cycles after the output is turned on the duty cycle is higher that the set maximum, but that should not harm the coil as it is only for such a short time.

The integration itself is done by calculating the time a note has been on for after it turned off and adding that to the integration value register, calculating the time a note as been off for when one turns on again and subtracting that value divided by the duty cycle scaler from the integration value.

This is how the the waveforms behave in an edge case. Ignore the y-axis scale, I have moved the waveforms so a normal integration works the way the "scaled" one works in the MidiStick. The blue is the output signal and orange the integral. You can see that with the scaled rate of decrease the accumulated on time (integral) reaches zero just as the next pulse starts.

![graph](https://tmax-electronics.de/wp-content/uploads/2020/09/graffff.jpg)