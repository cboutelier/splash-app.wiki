Splash-app wiki!

First uses have provided very decent results! Unfortunately, it seems to be more related to a good fortune than a good algorithm...

First of all, once detection and trigger achieved given a constant time, I added the bluetooth capabilities and introduced a major bug: the notification could not work on the cell phone but worked using the chromebook... I added a 'small' delay in the loop method to notifiy every second. What a big mistake! I pause the main loop when connected!

2025-04-06
Full pcb redesign. I removed the 5v indicator, since the micro controller has one built in, having another one in the enclosure does not make much sense.
I added another camera trigger port, just in case, it's just another optocoupler.
I added a I2c port... because you never know.

![ordered pcb](https://github.com/cboutelier/splash-app/blob/main/images/ordered_pcb.png)