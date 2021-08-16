# Welcome to the PIC-Model-Train-Speedometer wiki!

**Supplies, if you decide to build it yourself.**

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



