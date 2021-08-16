### **Connecting the PIC**

**At this stage only power the PCB using the arduino, do not connect any other power source to it. During the initial wiring leave the Arduino unplugged.**

![Arduino PIC programmer](https://github.com/coopzone-dc/PIC-Model-Train-Speedometer/blob/main/wiki/arduino-pic.jpg) ![linux pic programming](https://github.com/coopzone-dc/PIC-Model-Train-Speedometer/blob/main/wiki/Untitled.png)

The above pictures show my "home-made" Arduino connected to the board, as described bellow. Any Arduino uno etc can be used. See the documents of Github mentioned above.

The other picture is a screen shot of my linux machine running the commands below, it works on windows just the same, but with different comm port names.

Wiring connections

Using some DUPONT male-female cables connect the Arduino to the PCB 6 pin header H2 ICSP like this:

Arduino  	PCB
GND		3
5V		2
A3		1
A1		4
A0		5
		6 not connected.

Double check the wires above, it's a bit of a rats nest so be careful! Plug the Arduinio USB cable into your PC. The Arduino should start as normal. Open a command prompt and change directory to the directory containing the PPP.EXE program (if you used c:\prog, it will be cd c:\prog\sw)

### **Running the pp3 program**

You can now test the connection to the PIC, with:

pp3.exe  -c COM30 -s 1700 -p -n -t 18f47q10
Note the COM30 port is the one you found for your Arduino board, probably not COM30.

You should see something indicating the comm port is being opened the the device ID of the PIC chip 70E0

If you get an error for the com port check you have the right one! If the device id is returned as 0000 then you need to check your wiring is ok.

### **The sensors**

These are pre-made infra-red sensors made for Arduino experiments, very common on the likes of Ebay etc.

They have three pins on them:

1 VCC
2 GND
3 OUT
These connect to the PCB, one sensor on each of H3 and H4, like this:

Sensor	PCB
GND	3 GND
VCC	2 +V
OUT	1 S
