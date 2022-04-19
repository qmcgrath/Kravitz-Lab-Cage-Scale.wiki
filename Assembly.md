(make video soon)

* Create pcb as Eagle files direct. Helpful links. 

* Solder short male headers into the Feather M0 Express. 
*Solder female stacker headers in PCB. 
*Solder short female headers in the OLED board. 
*The four load cell wires must be spliced unto a 4 pin connector. Take care that the they are splice such that the r/w/b/g wires coorespond to the holes in the pcb. If using these two parts, the connections with be: 
Load Cell Red = 
Load Cell White = 
Load Cell Black = 
Load Cell Green = 

Splice by stripping a 4 mm portion of each wire. Slide the appropriate heat shrink over one end. Twist wires together. Solder. Cover with heat shrink. 

* Connect the circuitry as demonstrated. (make circuit daigram). The proximity sensor connects to the stemma. The load cell connects to the 4 pin header, as described. The OLED can be plugged in the left corner of the PCB.
*Flash example test code unto unhouse circuitry, to ensure performance. (must make)

* If working, print all stl files, located in file repository. 
* Carefully remove all stl file support. Take care to remove the supports underneath the load cell nest in the base. 
* Sand sliding bottom lid if need be, for easy removal. 
* Screw in Hx711. Pull very snug, but not with excessive force will damage the load cell. 