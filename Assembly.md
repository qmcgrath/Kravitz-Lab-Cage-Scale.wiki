(make video soon)

1. Create pcb as Eagle files direct, using solder paste. For adding the coin cell, I just used a normal solder iron and not paste, as the pads are really big. Do the coin cell before adding headers. Add the four pin female connector.

<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/topFinishedBoard.jpg " width="200">

<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/bottomBoard.jpg" width="200">

2. The order for stacking is Feather on bottom, then custom PCB, then screen. (Feather and PCB can be interchanged, though.) If following this order, solder female stacker headers unto the feather. 

3. Solder short female stacker headers in PCB. Make sure the opening is on the top and the coin cell is on the bottom. 
4. Solder short female headers in the OLED board. 
5. Now we will create the connection for the load cell. The four load cell wires must be spliced unto a 4 pin connector. Take care that the they are splice such that the r/w/b/g wires correspond to the holes in PCB. For me, the connections were: 
Load Cell Red = stemma yellow
Load Cell White = stemma red
Load Cell Black = stemma white
Load Cell Green = stemma black
<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/hx711Connections.jpeg" width="200">
<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/4pin.png" width="200">

Splice by stripping a 4 mm portion of each wire. Slide the appropriately heat shrink over one end. Twist wires together. Solder. Cover with heat shrink. 

6. Connect the circuitry as shown, but with the feather plugged into the bottom. The proximity sensor connects to the stemma. The load cell connects to the 4 pin header, as described. The OLED can be plugged into corner of the PCB, make sure the SLA/SCL line up.
Flash code unto unhouse circuitry, to ensure performance. The code will enter taring mode, as it will not be able to find a settings file in the SD card. Simply ensure gently bending the load cell changes the tare value and the screen works. Obtaining a correct tare value before the load cell is screwed in is not possible. 
<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/allGuts.jpg" width="200">
<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/testGuts.jpeg "width="200">
<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/screenStacked.jpg "width="200">

Take note of the hx711 orientation in which pressing down produces a screen print value, if the end with the wires is stationary. The screen will only print values if the load cell is being pressed in the correct direction. So you want it to print values when you are pressing down. Take note of which way the green arrow is pointing when this is true, for when you screw it in.  

7. If working, print all stl files, located in file repository. 
8. Carefully remove all stl file support. Take care to remove the supports underneath the load cell nest in the base. it can be tricky. 
9. Disconnect circuitry for assembly. 
10. Sand sliding bottom lid if need be, for easy removal. 
11. Screw in Hx711 to the base with 2 m3 screws. Pull very snug, but not with excessive force because will damage the load cell. I typically put the wire end in the back, as then there is no way the mouse can get to them. If this is the case, the green arrow will point down up. I normally screw in the m3 screws once so it is easier to screw when managing the hx711. Partially screw in one m3 screw. Once its grabs, I partially screw in the second screw. Then alternate screwing them in until snug. 

<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/hx711Direction.jpg" width="200">


* Screw in the proximity sensor to the tube with the m1 screw and the washer (for now). 
* Screw in the proximity sensor cover to the tube, taking care to cover the wires (for now). The snaps dont work right now, so youll have to drill through the side wings into the tube. Then secure with washes. Make sure its pretty snug, I had a mouse undo them once. 
 
* Screw the tube to the Hx711. 
* Assuming window are now optimized. 
* Connect the hx711 four pin to the two stacked boards. The Feather M0 will be on the bottom. 
* Connect the stemma wire. 
* Snap OLED screen into position (assuming this happened, or screw). 
* Plug in the battery and slide in base lid. 
* Properly follow screen instructions to begin a new calibration. 