Begin by following steps on assembly page. 

# Quick Trouble Shooting: 
If the screen doesnt get past the snow pixels, you most likely forget the sd card. Otherwise, flash the device while connected via USB and watch the serial monitor for a helpful printout.

# Quick Start Instructions
The screen will tell you to place your finger in front of the prox sensor if you want to recalibrate the device. If this is a first run or you wish to recalibrate the device, you should do so. You will have five seconds to do so. 

Next, the device will ask you to not touch the scale as it is performing its one and only actual load tare. 

If you are performing a first time set up or recalibration, you will have 5 seconds to place a 20 g weight on the scale so it can calibrate.
If you are beginning in cage data acquisition, the device should be in the mouse cage already. It is not recommended to get a new calibration value at the same time you plan to place it in a scale, as mouse interference may impact calibration value selection.

Next the device will show you the filename It will shortly begin data acquisition. The scale filename wile be of the format 
" 'S' + Scale ID + Month + Day + Occurance + .CSV". For example, 'SB030802.CSV'. 
The values written to the SD card are as follows: 
MM: DD: YYYY hh: mm: ss, Seconds, filename, calibration factor, output_value, lux, range, grams, tareCount, weightAvg, zeroAvg, cgrams, currentMaxHist, batteryLevel

The scale will begin recording data and updating the display with the raw gram reading (often incorrect as they are not zerod), the corrected grams (zeroed), the proximity senor range, and the current zeroing value. Monitor to make sure they seem logical. It may take awhile for the zero value to update (on the couple minutes time scale). 


Additional Notes: 
For the first time using ScaleUpdatedInterface with a new SD card, the correct scale ID must be manually edited in the cpp file at the line indicated by 
"char scaleID = 'X' // For the first run MANUALLY SET TO CHOOSEN LETTER ID"
After the first time running this code, the scale ID will be saved in the settings file of the SD card. The SD Card value will overwrite this line value in the code. 
It is advised to let the scale warm up. If possible, let the scale run for ~10 mins, restart, and then place it in the cage. 


