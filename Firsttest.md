### **Initial Tests**

You should first do a visual check to make sure you have no shorts or dry joints on your PCB. Check the orientation of capacitors / led / diode etc.

Refer to the Circuit/pcb layout in the files section for component numbering etc.

Assuming it all looks good. Check the power is correct BEFORE you put the PIC chip in the board.

Check:

Voltage across C3 (47-100uf) it should be the same as your PSU (between 7v-14v).

Voltage across C4 (another 47-100uf) if should be 5.0 volts.

Voltage from pin 32 /31 and pin 12/13, again it should be 5.0 volts

Voltage on pins 2/3 on the header ICSP, again 5.0 volts.

You can also check other 5v pins (sensor connectors and display connector). Just to be sure.

Time to power off and insert the PIC chip. Be carful 40 pin devices can be tricky to get into sockets.

Power on and check a few voltages again. If it's the same as above(C3 may drop a little) if the readings are wrong power off and double check the PIC is in correctly

