Welcome to the DCP-LYD wiki!

Here is the Psudo-code for how lanyard should work.  BT/CK1 this should help with understanding where I am wanting to go:

**On boot-up**
* Set lanyard to Confetti (digital fade)
* Turn on bluetooth listener


**On Bluetooth Connection:**
* Set lanyard to special programming animation (not decided yet)
* Listen for command to:
 * Change Animation: 0301, 0302, 0303, 0304, 0305, etc
 * Change Mode to RGB mode (hopefully implement colorwheel for RGB input)
 * Turn off lanyard: fill_solid(leds,NUM_LEDS, 0x000000);﻿





