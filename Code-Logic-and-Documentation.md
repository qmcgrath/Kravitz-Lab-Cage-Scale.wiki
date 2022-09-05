# Code Documentation 
## Overall main code summary: 
Readying a device requires flashing of two codes: 'set up' code and main functionality code. 
Both sketches are available on Github. The setup code will allow easy assignment of a unique scale letter id and selected of a calibration factor - the most important variable to scale performance. The setup code will write a settings file to the SD card, which should be unique to each scale. The main functionality code allows for continuous monitoring of relative mouse location and grams recordings, while preserving battery life. All weight readings, timestamp, proximity readings, zero floors, and other important information are written to the SD card.

### Calibration logic / Setup Code: 
Selecting the calibration factor for the scale is the key to accurate readings. The overall methodology includes performing linear regression on 4 known weight measurements, and then a fine tune cycle to 20 g (approx mouse weight). This is a intensive process that will be improved with further iterations. 
As stated, the calibration method is a two step process. First, a linear regression will be performed on the average recorded output values for 4 known weights. For each weight, 20 raw output averages will be collected over a period of 5 seconds and averaged to a single point. The slope of this curve will result in the ‘ballpark’ calibration factor. This will be used as the starting point for fine tuning the calibration factor to the 10s place. 
After flashing the calibration code, the serial output will walk the user through placement of weights. Next, the scale will be fine tuned to a 20 gram weight using manual input from the user. During fine tuning, the calibration factor will jump by +-10 when the respective character is typed in the Serial monitor. The loop will be automatically terminated if the average across 20 readings is 20.00 +- .1. The new calibration value will be stored in an internal SD file (must do this).
After flashing the calibration code, the serial output will walk the user through placement of weights. Next, the scale will be fine tuned to a 20 gram weight using manual input from the user. During fine tuning, the calibration factor will jump by +-10, depedent on the average of 10 values. The loop will be automatically terminated if the average across 20 readings is 20.00 +- .05. This calibration value will be stored in an internal SD file. 
 
### Taring logic: 
As low cost load cells are prone to drift, scale taring logic is essential for long term accuracy. The scale is manually tared only once, after it is initially placed in the cage. After this, a ‘zero’ floor variable is periodically updateded. The value is calculated by obtaining 20 scale readings at 5 Hz. These readings are then averaged. If no individual reading is greater than .1 g from the mean, the average is set as the new taring value. This further ensures the scale taring value is only selected when the mouse is not near the scale, or momentarily stepping on. This value is then subtracted from the raw output of the scale from then until a new value is calculated. This taring method allows for long term accuracy due to its resilience to drift and mouse interference. Any mistake, such as the scale assigning a zero when the mouse is standing on the scale out of sight, will only affect the data for a minimal amount of time. 


## Main Functionality 
After main functionality code is flashed, the scale toggles between three states: there is a mouse in the cage, there is not a mouse in the cage, and obtaining a new zero value. State switching is primarily controlled by proximity sensor readings. When the proximity sensor indicates a mouse has entered the tube, weight readings are collected at 5 Hz until the mouse leaves, for maximum weight data collection. The range limit (<60) was determined emphatically, and would change if the length of the physical scale house changed. If the mouse leaves, it enters a waiting buffer. Here data is saved less frequently, at a rate that determines how often the scale might get zeroed at. Currently, the delay is 500 ms. This time may be increased, to optimize battery life against data resolution. After 20 seconds in the wait buffer, the scale will starting calculating a new zero weight. Next steps include adding sleep state to preserve battery.
After main functionality code is flashed, the scale toggles between three states: there is a mouse in the cage, there is not a mouse in the cage, and obtaining a new zero value. State switching is primarily controlled by proximity sensor readings. When the proximity sensor indicates a mouse has entered the tube, weight readings are collected at 5 Hz until the mouse leaves, for maximum weight data collection. The range limit (<60) was determined emphatically, and would change if the length of the physical scale house changed. If the mouse leaves, it enters a waiting buffer. Here data is saved less frequently, at a rate that determines how often the scale might get zeroed at. Currently, the delay is 500 ms. This time may be increased, to optimize battery life against data resolution. After 20 seconds in the wait buffer, the scale will starting calculating a new zero weight. Next steps include adding sleep state to preserve battery. 
### Functions 
Basic scale functionality 
Void startUp(); 
Called often. Initializes the pins, serial port, sd card, load cells, prox sensor, and rtc. It also generates the file name and opens the file on the sd card to which data will be saved. It checks to see if settings exist on the sd card to use accordingly. Various other variables are set, such as start timers. 
void Sense();
Sense is called often. It receives the current grams, lux, and range readings from the device. 
 void Tare();
Called the load cell tare function. 
 void start_up_menu();
The initial menu seen by the user. It will prompt the user to place their finger in front of the prox sensor if they want it to be tared. If prompted, the code will then go to newTare. Otherwise, it will pass to start_up_screenTwo. 
 void newTare(); 
A new calibration value is calculated, via the calibrate function. The old settings file is deleted and the new one written, accordingly. It then pases to start up screen two. 
Void calibrate();
Will inform the user for 5 seconds that they should places  20 g weight on the scale. The calibration factor will then be turned up or down until the average of ten readings is 19.95<20.05. One value must hit in this range three times in a row, or it will keep searching. It will either begin at 3500 or the previous calibration value (if one exists). There is probably a more accurate way to find this, such as having the user place multiple weights on, repeat the process, and find the slope of the curve. I also have code for that, this is just more user friendly. The value is printed on the screen. 

Void start_up_ScreenTwo(); 
Second start up menu that will always run. Opens settings and sets them accordingly, and then performs the only manual tare of the scale when it is placed in the cage. Will tell the user to keep their hands off. 

void calcZeroAvg();
In replace of literally taring the scale, the scale calculates the value that is read when the mouse is off the scale for a period of time, known as the load cell drift. This is done periodically when a scale reading is sent to the function. If it is <15 (mouse is off scale), then it is added to a buffer array. If the array is filed with 10 values, the average is calculated. If none of the individual readings are more than .2 away from the average (the scale is stable), the new average is then written to the sd card and used to calculated cgrams (corrected, zerod grams) from the raw grams from the scale. 
void calcMovingAvg(float currentGram);
Uses a buffer of 10 values to calculate the moving average of the scale readings 

void updateDisplay();
Updates the main values of the display which are grams (raw, inaccurate most of the time), range, the current average zero value, and cgrams (corrected grams: grams - current average zero)

Functions for writing to the data file
- void CreateDataFile();
Uses getFileName to safety create and open a unique csv file to store data for each scale run. 
- void writeHeader();
Writes the column names to the sd card. Currently we keep track of a lot of variables: 
MM: DD: YYYY hh: mm: ss, Seconds, filename, calibration factor, output_value, lux, range, grams, tareCount, weightAvg, zeroAvg, cgrams, currentMaxHist, batteryLevel")
void WriteToSD();
Writes the current variables values to the sd card. Called often. 
void error(uint8_t errno);
Returned if there is an issue opening the sd card. 
void getFilename(char *filename);
Creates a data file name based on the scale Id, the date, and the existing files in the sd card (incrementing up if multiple files are created in the same day) 


### Properties

