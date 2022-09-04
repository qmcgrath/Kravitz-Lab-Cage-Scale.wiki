Begin by following steps on assembly page. 

# Quick Trouble Shooting: 
If the screen doesnt get past the snow pixels, you most likely forget the sd card. Otherwise, flash the device will connected via USB and watch the serial monitor for a helpful printout.

# Quick Start Instructions
The screen will tell you to place your finger in front of the prox sensor if you want to recalibrate the device, or get a new calibration factor for the scale. You have five seconds to do so. 

If you do, the scale will tare, so dont touch it for 5 seconds. Then, you will have 5 seconds to place a 20 g weight on the scale so it can calibrate. 

Next, the device will ask you to not touch the scale as it is performing its one and only actual load tare. Remove the weight if need be. At this point, the device should be in the mouse cage if you are planning to start a run. (I normally wiggle it in the cage bits to the bottom, for stability). Since it moves quickly, I recommend not getting a new calibration value at the same time you plan to place it in a scale, because things move quickly. So just start up twice. 

Next the device will show you the filename, and that it is about to begin. 

The scale will begin recording data and updating the display with the grams (often incorrect as they are not zerod), the corrected grams (zeroed), the range, and the current zeroing value. Monitor to make sure they seem logical. Depending on the delay times in the code, it may take awhile for the zero value to update (on the couple minutes time scale). This is ok, we are trying to figure out how often we have to update for accuracy. 

Additional Notes: 
For the first time using ScaleUpdatedInterface with a new SD card, the correct scale ID must be manually edited in the cpp file at the line indicated by 
char scaleID = 'X' // For the first run MANUALLY SET TO CHOOSEN LETTER ID 
After the first time running this code, the scale ID will be saved in the settings file of the SD card. The SD Card value will overwrite this line value in the code. 
It is advised to let the scale warm up. If I have time, I let the scale run for ~10 mins and then restart and place it in the cage. If there isn't time, that's fine. 


