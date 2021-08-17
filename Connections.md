
**### Connections**

You can use ready made cables for these or you can make your own using dupont headers and female connectors. Unless you need to detach the cables from the sensor end it's just as easy to solder the wires directly on the board, use some heat shrink tubing to give the wires more strength and prevents shorts.

You can do the same on the PCB end, especially if you are going to mount it "under your layout" and not in a box.

I used 10 way ribbon cable, split down into 3way+3way+4way (2 sensors and 1 LED display). Try to keep the lengths as short as possible, it should be fine up to 3 metres (mine is using 1.5M + 2.5M + 0.5M for the first, second sensors and then the display).

When you have positioned the sensors, you can use any them you like. They have to be close to the track (prox 2 CM) and in a position that the train will be the only thing to reflect the light. For example one inside the scenery at the exit to a tunnel or at the start/end of a platform etc. You can even drill up under the track and position them so they are active through the gaps in the track.

If you are not going to leave the speedo permanently on the layout or you are using it to check different parts of the layout, then mount the sensors on a strip of wood at 30cm apart. You can then put this on the layout temporarily to measure the speed at different locations.

Refer to the picture bellow for a general idea of what cables go where. The sensors are identical and you can connect them to either input.
![PCB](https://github.com/coopzone-dc/PIC-Model-Train-Speedometer/blob/main/wiki/pcb-layout.png)

RED – power connector

YELLOW – Sensors, the sensors only use 3 of the pins on the PCB, connected like this:

	Pin	PCB	Sensor
	1	S	Out
	2	GND	GND
	3	+V	Vcc

BLUE – Display connector, refer to this addition picture showing the pins at the back of the display board. The cable has 4 separate plugs at one end for the display board and a 4pin plug for the PCB header.

![Display](https://github.com/coopzone-dc/PIC-Model-Train-Speedometer/blob/main/wiki/display_board.png)
Pin connections:

	Pin 	Display 	PCB
	1	GND		GND
	2	CLK		CLK
	3	VCC		+V
	4	DATA		DIO

Be carful and double check these connections before you power up.


Power is from any general purpose DC adapter (Voltage 6.5v – 15v, supplying at least 200ma or more, centre pin/hole is +v, 6mm).

