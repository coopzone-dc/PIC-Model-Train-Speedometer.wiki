# Welcome to the PIC-Model-Train-Speedometer wiki!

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

As at alternative you can use the trusty clothes peg (not tape it ,melts!) to hold the pins in place. See photo.

7, Now it's the Power connector, again a straight forward through-hole device.

8, Finally the 40-pin socket. Either use the hold with a little solder or the clothes peg to keep it in place while you solder it.