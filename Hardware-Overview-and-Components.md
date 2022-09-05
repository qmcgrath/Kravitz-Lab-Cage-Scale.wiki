## Overview of functionality: 
The scale has a X*X*X footprint and can fit in a standard mouse housing cage without modification, allowing it to be used with mice kept in traditional colony racks. The electronic housing is entirely 3d printed and consists of a base and a non-contact floating rectangular tube. The rectangular base houses the majority of the electronics. A custom PCB board and a microcontroller (Feather M0) control the system logic and data storage. The PCB contains a Real Time Clock, a load cell amplifier, and two stemma connections. The utilization of a condensed custom board allows for an optimally small device for use in an individual cage. Snap windows into the base allow for removal of the SD card and code flashing with minimal interference to the load cell and internal wiring. 
The tube is supported by a 100 g .01 accuracy load cell  that is grounded in the base. The connection is recessed into the base, allowing no exposure of wires or components to the mouse. The tube rests about 3 mm above the base floor, permitting little room for the mouse to shove bedding around the load cell. A proximity and lux sensor (Adafruit V80) is wired via stemma and is attached to the back of the tube. This sensor is utilized to detect the presence of the mouse in the tube and track light cycles. The sensor wires are protected from the mice with a snap cover. Three scales were constructed and used to perform validation experiments. The total cost for one scale is about X USD. A full parts list can be found below. Construction instructions can be found in assembly. 


### Boards
* Custom force PCB, files provided
* Monochrome 128x32 I2C OLED graphic display
https://www.adafruit.com/product/931
* Feather M0 Express
https://www.adafruit.com/product/3403?gclid=CjwKCAjwu_mSBhAYEiwA5BBmf85mL3pEAFZKUIF8Ptju5fDiWEOZbTTE3o5lYlAlP1Sr-jnZAmwfphoCbG8QAvD_BwE
* Adafruit VL6180X Time of Flight Distance Ranging Sensor (VL6180) - STEMMA QT (includes stemma) https://www.adafruit.com/product/3316 

### PCB components 
* get from robbie 

### Other Components 
* Load Cell (cant find straight bar 100 g straight bar) 
* short male headers https://www.adafruit.com/product/3002
* stacking female headers x2 https://www.adafruit.com/product/2830
* Heat shrink https://www.amazon.com/560PCS-Heat-Shrink-Tubing-Eventronic/dp/B072PCQ2LW/ref=asc_df_B072PCQ2LW/?tag=hyprod-20&linkCode=df0&hvadid=198097502341&hvpos=&hvnetw=g&hvrand=10094202680869000782&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9022863&hvtargid=pla-385502389148&psc=1
* microSD Card https://www.amazon.com/Micro-Center-Class-Memory-Adapter/dp/B07K81Z6DF/ref=sr_1_6?gclid=CjwKCAiAo4OQBhBBEiwA5KWu_39R_lORCyKPIP3MZq43QqjNEVaILxuu3cZSy_Ndotsc6T5lqW9cPRoCJ5wQAvD_BwE&hvadid=557502341440&hvdev=c&hvlocphy=9022885&hvnetw=g&hvqmt=b&hvrand=4609275298402497740&hvtargid=kwd-295528487740&hydadcr=920_1014953046&keywords=sd%2Bmicrosd%2Bcard&qid=1644252211&sr=8-6&th=1
* Switch https://www.adafruit.com/product/805?gclid=CjwKCAjwu_mSBhAYEiwA5BBmfyCeYsN4WZPzWBDMKuiAGk4jGUBuNNZvdjDmgK-Fe45Tzmm1qDwq1RoCO98QAvD_BwE
* 4 pin connector male https://www.adafruit.com/product/4874?gclid=CjwKCAjwu_mSBhAYEiwA5BBmfxk8DVSqUwqvnXdBcyi8cR4uKPGB4FbzUxqO4leTiRFDLczQLBHyIRoCt8kQAvD_BwE
* right angle 4 pin 
* Calibration weights https://www.amazon.com/Neewer-Stainless-Calibration-Jewellery-Educational/dp/B01EKSOCWE/ref=asc_df_B01EKSOCWE/?tag=hyprod-20&linkCode=df0&hvadid=344004268544&hvpos=&hvnetw=g&hvrand=16422157560610492438&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9022863&hvtargid=pla-720795258634&psc=1&tag=&ref=&adgrpid=66044533621&hvpone=&hvptwo=&hvadid=344004268544&hvpos=&hvnetw=g&hvrand=16422157560610492438&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9022863&hvtargid=pla-720795258634
### Hardware
* M1 x 10 mm (x6)
* M3 x 20 mm (x4)

### Batteries 
* Lithium Ion Battery Pack - 3.7V 4400mAh (two pack, not yet)
https://www.adafruit.com/product/354
* Lithium Ion Cylindrical Battery - 3.7v 2200mAh (current)
https://www.adafruit.com/product/1781
* CR1220 12mm Diameter - 3V Lithium Coin Cell Battery - CR1220
https://www.adafruit.com/product/380


  