# Welcome to the PIC-Model-Train-Speedometer wiki!

Using the menu system on a built device.

[https://github.com/coopzone-dc/PIC-Model-Train-Speedometer/wiki/Configuration-using-the-menu](Menu Config)

### **Supplies, if you decide to build it yourself.**

A PCB for the project or strip board to suite. A Gerber file can be found in the files section.

A PIC 18F47Q10 (you can also use any of the variants for this device such as 18F27Q10 etc). Make sure it's pin compatible with the PCB design if you use a PCB. There is also a version for PIC 16F18444 or PIC 16F18344. It should also work with something like PIC 16F847 but I have not yet tried it.

Some method of programming the PIC chip. I used two methods both work ok.

1 was the official SNAP debugger from microchip,

2 was an Arduino project, https://github.com/jaromir-sukuba/a-p-prog See notes about the definition for the 18F47Q10, it's got a mistake in the projects config file.

2x Infrared sensor boards (sold mainly as Arduino collision detectors on Ebay etc).

LED display, either a re-cycled TM1651 display from a Gotek Drive, many on Ebay - where people have upgraded these devices and have left over displays. Or you can use the 4 digit TM1637 normally sold as 4digit Arduino Display. Only the first 3 digits are used in this project, the 4th remains blank.

SPDP pcb mounted switch (only required if you want to change the GUAGE used to calculate the speed)

Resistor 680 1/4 watt OPTIONAL, not used yet but for future expansion.

LED 3mm any colour OPTIONAL, not used yet but for future expansion.

2.54mm headers, to enable the use of Dupont connectors, you can just solder the wires in place if you prefer.

PCB 2.5mm Power Socket, again not essential.

LM1117 5.0v regulator

2x 10 - 47uf 25v electrolytic capacitors, exact value not critical.

3x 100nf 50v ceramic capacitors.


### **Board Assembly**

1, Starting with Voltage regulator, this is the only SMD (surface mount device), the good news is it's quite a large device and is a very easy SMD part to solder. As with most SMD parts the trick is having three hands, one to hold the part in place, one for the solder and the last for the soldering iron. What you don't have three hands? No problem! I suggest you use either a clothes peg to hold it or just some sticky tape to hold it in place.

![SMD Voltage Reg](https://github.com/coopzone-dc/PIC-Model-Train-Speedometer/blob/main/wiki/board-v-reg.jpg)

2, Next the resistor R1, it's a normal through hole device, like all the others. Solder in place and trim the leads.

3, I suggest the LED next. Make sure you get it the right way round. The Short lead (K) goes in the hole furthest away from the resistor.

4, Now the capacitors, the 100nf (104) can go either way round. But the electrolytic ones have a negative and positive side, marked on the PCB as + for positive side.

5, Next the push button switch, make sure it's flush with the PCB before you solder the leads. You may need to wiggle t a bit to achieve this.

6, Next the headers for the sensors, display and ICSP. I recommend a touch of solder on one pin to hold the header in place, not enough to be a complete joint it only needs to stop the header falling out of place . then re-heat this solder and adjust the position slightly to make sure the pins are vertical. It's a bit fiddly once you get the pins vertical solder the remaining pins and finally add a very small amount of solder the the pin you used to align the header with - this prevents it being a dry joint where it was re-heated.

As at alternative you can use the trusty clothes peg (if you use tape, be carful, it melts!) to hold the pins in place.

7, Now it's the Power connector, again a straight forward through-hole device. Or if you decide it's not needed you can use the holes for soldering wires it place.

8, Finally the 40-pin socket. Either use the "hold in place with a little solder of two pins" or the "clothes peg" to keep it in place while you solder it.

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

**### Program the PIC**

Download the correct .hex file for your PIC chip from the files section.

Or you can download a zipped up project for the Microchip X ide (version 4.45 and above) from the files section.

If you decide to compile the project yourself (the exact workings of microchip's X ide is beyond this article) export the .HEX file to a known location on your computer.

If you download the .HEX file ready compiled, save it to a known location on your computer.

I'm only going to describe the Arduino method of programming the PIC chip here, if your using SNAP or PICKIT I assume you already know what to do.

### **Using a-p-prog**

Step 1
Download the software from https://github.com/jaromir-sukuba/a-p-prog. On the project page click the Green "Code" icon, choose to download as a zip file. Save the file on your computer.

Step 2
Unzip the downloaded file to an easy to find directory (I normally suggest something like c:\prog, this makes it easy to use the command prompt later). It's probably a good idea to put the HEX file in the same directory as the a-p-prog

Step 3

Assuming you have already got a working Arduino setup on your computer, you can now compile the sketch found in the "fw/pp" directory called pp.ino. Upload this to your Arduino board ready for use.

Step 4

Find out what serial port your Arduino connects to on your computer, it's shown in the Arduino-IDE or from Hardware settings. In the example shown on the authors Github site it's COM30

Step 5

You should read through the Github site and get familiar with the process used.

Changing the 18f47q10 settings file

Correct the definition in the file called pp3_devices.dat (found in the sw directory) using something like notepad.exe or your favourite text editor. Look for a line:

**18f47q10  131072  128 7100 FFFF CF_P18F_Q**

Change the 4th field from 7100 to 70E0

This corrects an error in the original file for the device ID of the 18F47Q10 pic chip. Save the new file.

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

**### Modify the sensors**

I strongly recommend you fit a small piece of stiff card between the LED and IR sensor, as shown above. Use some heat shrink tubing to reduce the effect of ambient light on the sensor. By doing this you can increase the reliability and range of the sensor. I also (optionally) bent the IR/LED over at 90 degrees, for me this made positioning them easier. See pictures above.

**### Connections**

You can use ready made cables for these or you can make your own using dupont headers and female connectors. Unless you need to detach the cables from the sensor end it's just as easy to solder the wires directly on the board, use some heat shrink tubing to give the wires more strength and prevents shorts.

You can do the same on the PCB end, especially if you are going to mount it "under your layout" and not in a box.

I used 10 way ribbon cable, split down into 3way+3way+4way (2 sensors and 1 LED display). Try to keep the lengths as short as possible, it should be fine up to 3 metres (mine is using 1.5M + 2.5M + 0.5M for the first, second sensors and then the display).

When you have positioned the sensors, you can use any them you like. They have to be close to the track (prox 2 CM) and in a position that the train will be the only thing to reflect the light. For example one inside the scenery at the exit to a tunnel or at the start/end of a platform etc. You can even drill up under the track and position them so they are active through the gaps in the track.

If you are not going to leave the speedo permanently on the layout or you are using it to check different parts of the layout, then mount the sensors on a strip of wood at 30cm apart. You can then put this on the layout temporarily to measure the speed at different locations.

### **Adjust the sensors**

To get reliable sensing of the train you need to adjust the sensitivity of each sensor. This is a simple task. Using a small screwdriver turn the preset resistor on the sensor until the "OUT" Led on it turns on, then back of the preset until it goes out. By careful adjustment you should be able to get the sensor to trigger OK at a distance of up to 5cm or so. HOWEVER be aware that ambient light will effect this and can cause false triggering, it's better to go for the minimum required setting for your layout - most likely around 2-3CM.
If all is well you can program the chip with this command (don't forget the HEX file has to be in the same directory and you need to use the correct com port)

pp3.exe -c COM30 -s 1700 -t 18f47q10 hexfile.HEX

It should complete without error. You’re done! Further information can be found on the Github website.

