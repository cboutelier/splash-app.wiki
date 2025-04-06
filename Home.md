Splash-app wiki!

First uses have provided very decent results! Unfortunately, it seems to be more related to a good fortune than a good algorithm...

First of all, once detection and trigger achieved given a constant time, I added the bluetooth capabilities and introduced a major bug: the notification could not work on the cell phone but worked using the chromebook... I added a 'small' delay in the loop method to notifiy every second. What a big mistake! I pause the main loop when connected!