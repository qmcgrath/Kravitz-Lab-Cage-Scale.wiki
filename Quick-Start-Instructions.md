Begin by following steps on assembly page. 

# Quick Start Instructions
A) Open the 'ScaleSetup" code. Note: The desired scale ID char must now be set manually. Flash the ScaleSetup code. Instructions will be printed on the screen. After the intial tare, you will be prompted to palce a 20 g weight on the scale. The scale will first run through a 'ballpark' loop to quickly get the general calibration factor value. Next, it will increment slowly to find the correct calibration factor. It will write the final scale ID and calibration factor to "settingsCal.txt" to the SD card.

B) Running a data acquisition
Flash the 'MainScaleFunctionality' code. 
The device will show you the filename. The scale filename wile be of the format 
" 'S' + Scale ID + Month + Day + Occurance + .CSV". For example, 'SB030802.CSV' (indicates the second B file created on March 8). 
The values written to the SD card are as follows: 
MM: DD: YYYY hh: mm: ss, Seconds, filename, calibration factor, output_value, lux, range, grams, tareCount, weightAvg, zeroAvg, cgrams, currentMaxHist, batteryLevel

You will be instructed to place the scale in the cage, and should do so promptly. The scale will perform its one and only manual hardware tare in 10 seconds. If the scale is not placed firmly in its location in the cage, this will cause incorrect readings. 
The scale will begin recording data and updating the display with the raw gram reading (often incorrect as they are not zerod), the corrected grams (zeroed), the proximity senor range, and the current zeroing value. Monitor to make sure they seem logical. It may take awhile for the zero value to update (on the couple minutes time scale). 

Note: It is advised to let the scale warm up. If possible, let the scale run for ~10 mins, restart, and then place it in the cage. 



# Quick Trouble Shooting
In either case, if the screen doesnt get past the snow pixels, you most likely forget the sd card. Otherwise, flash the device while connected via USB and watch the serial monitor for a helpful printout.

