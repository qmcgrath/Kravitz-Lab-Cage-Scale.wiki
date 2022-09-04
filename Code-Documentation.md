# Code Documentation 
## Overall main code summary: 
After startup and taring, there are three states: mouse in, waiting, get zero. When the range value is low, and it is known the mouse is in, the scale will update and write to the sd card more frequently because this is valuable data. The delay is (100). The range limit (<60) was determined emphatically, and would change if the length of the physical scale house changed. If he leaves, it enters the weight buffer. Here data is loaded less frequently, at a rate that determines how often the scale might get zeroed at. Currently, the dealy is 500 ms but we were attempting to increase it to save battery. After 20 seconds in the weight buffer, if the mouse hasnt reentered, it starting calculating a new zero weight. We want to add a sleep state as well to save battery. 

### Taring logic: 
Calling an official 'tare' on the load cell could cause long term accuracy effects if mistakenly called during mouse interference. Instead, there was higher long term accuracy with keeping a running zero value that updates when the mouse gets off the scale. Thus, mouse interference during a zero value selection only effects those data points collected between zero events. Grams is the raw gram value, which will drift upward. Cgrams is the raw gram value with the zero value selected out, which is used for data analysis.

### Calibration logic: 
Uses the raw values delivered by the scale divided by calibration factor. Because you set a known weight of 20 g on scale, it will take the average of ten readings and +- the calibration value respectfully.  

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
void CreateDataFile();
Uses getFileName to safety create and open a unique csv file to store data for each scale run. 
void writeHeader();
Writes the column names to the sd card. Currently we keep track of a lot of variables: 
MM: DD: YYYY hh: mm: ss, Seconds, filename, calibration factor, output_value, lux, range, grams, tareCount, weightAvg, zeroAvg, cgrams, currentMaxHist, batteryLevel")
void WriteToSD();
Writes the current variables values to the sd card. Called often. 
void error(uint8_t errno);
Returned if there is an issue opening the sd card. 
void getFilename(char *filename);
Creates a data file name based on the scale Id, the date, and the existing files in the sd card (incrementing up if multiple files are created in the same day) 


### Properties

