

1. Construct PCB using Eagle files as your guide. This is a helpful link for reflow instructions. https://www.build-electronic-circuits.com/reflow-soldering/

<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/topFinishedBoard.jpg " width="200">

<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/bottomBoard.jpg" width="200">

2. The recommended order for stacking is Feather on bottom, then custom PCB, then screen. (Feather and PCB can be interchanged, though.) If following this order, now solder female stacker headers unto the feather. 
3. Solder short female stacker headers in PCB. Make sure the coin cell is on the bottom. 
4. Solder short female headers in the OLED board. 
5. Now we will create the connection for the load cell. The four load cell wires must be spliced unto a 4 pin connector. Take care that the they are splice such that the r/w/b/g wires correspond to the holes in PCB. For me, the connections were: 
Load Cell Red = stemma yellow
Load Cell White = stemma red
Load Cell Black = stemma white
Load Cell Green = stemma black
<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/hx711Connections.jpeg" width="200">
<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/4pin.png" width="200">

Splice by stripping a 4 mm portion of each wire. Slide the appropriately heat shrink over one end. Twist wires together. Solder. Cover with heat shrink. 

6. Connect the circuitry as shown, but with the feather plugged into the bottom. The proximity sensor connects to the stemma. The load cell connects to the 4 pin header, as described. Line up and plug in SLA/SLC of the oLED and PCB.
<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/allGuts.jpg" width="200">
<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/testGuts.jpeg "width="200">
<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/screenStacked.jpg "width="200">

7Fl. ash start up code unto unhouse circuitry, to ensure performance. The first ten seconds of the start up screen will display the load cell and proximity sensor values. Simply ensure gently bending the load cell changes the tare value, the screen works, and placing your finger near the proximity sensor lowers the value. If issues arise, check the serial monitor for helpful print outs. After this screen changes, you can move on with assembly. Obtaining a correct tare value before the load cell is screwed in is not possible. 

Take note of the hx711 orientation in which pressing down produces a screen print value, treating the wired end as permanently mounted. The screen will only print values if the load cell is being pressed in the correct direction (resulting in non negative readings). Aka, you want it to print values when you are pressing down. 
See attached video for follow along instructions. 

7. If working, print all stl files, located in file repository. 
8. Carefully remove all stl file support. Take care to remove the supports underneath the load cell nest in the base. it can be tricky. 
9. Disconnect circuitry for assembly. 
10. Sand sliding bottom lid if need be, for easy removal. 
11. Screw in Hx711 to the base with 2 m3 screws. Pull very snug, but not with excessive force because will damage the load cell. It is recommended to partially screw in each screw, and then alternating until snug. Put the wired end toward the back, to keep them out of the way of the mouse. For my load cells, the green arrow always pointed down up. 

<img src="https://github.com/qmcgrath/Kravitz-Lab-Cage-Scale/blob/main/Images/hx711Direction.jpg" width="200">

12. Screw in the proximity sensor to the tube with the m1 screw and the washer (for now). 
13. Screw in the proximity sensor cover to the tube, taking care to cover the wires (for now). Secure with washes.  
14. Screw the tube to the Hx711. 
15. Connect the hx711 four pin to the two stacked boards. The Feather M0 will be on the bottom. 
16. Connect the stemma wire. 
17. Snap OLED screen into position (assuming this happened, or screw). 
18. Plug in the battery and slide in base lid. 
19. Rerun the start up code, following all instructions this time. 