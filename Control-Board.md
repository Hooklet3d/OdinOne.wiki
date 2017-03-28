# Control Board 

The Odin One uses the SainSmart 2in1 Printer control board, this board can be purchased directly from SainSmart.  This is a very capable board and combines the circuitry of the [Arduino Mega 2560 R3]( https://www.arduino.cc/en/Main/arduinoBoardMega2560) with that of the [RAMPS 1.4](http://reprap.org/wiki/RAMPS_1.4).  The 2in1 board solves several critical issues present in the RAMPS 1.4, in general the RAMPS is prone to heating issues and since it's produced by a wide range of manufacturers commonly contains substandard components.  

SainSmart solved this issue by using high quality components while also consolidating the combo onto a single board.  The board is large enough to disburse heat well while minimizing its overall footprint.  

## Key Improvements 

* Natively supports full 1/32 Micro-stepping 
* 12/24v Compatible 
* Current to heat bed MOSFET reduced to solve failure issue found on RAMPS 1.4
* High quality fabrication and components
* High quality wire terminals 

## Board Configuration 

The control board is well labeled so the connection of components can be done with relative ease.  **Always verify polarity when working with the controller to avoid damage** (the extruder heater and thermistors are polarity neutral).

  


## Some Notes

Although this board is very capable and well built, the SainSmart customer service is notoriously poor.  Keep this in mind while working with the board, and while dealing with SainSmart.  This board can be purchased from Amazon with a 2 year replacement warranty if this is a concern. 

## References 

More information on the board can be found here:

* http://rigidtalk.com/wiki/index.php?title=SainSmart_2in1
* http://wiki.sainsmart.com/index.php/SainSmart_2-in-1_3D_Printer_Controller_Board_for_RepRap_Arduino_Betterthan_RAMPS#Marlin_Configuration.h

