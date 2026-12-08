This is a Kicad 10 project and was only used to create an ibom to assist in the debugging of faulty boards. Use at your own risk.

A Timex Harlequin 2048 Issue 1B PCB dated Apr 2022 was used to create this project.

The created schematic was based on the physical layout of that PCB along with the schematic available from PCBWay.

No attempt was made to match the track widths or via sizes to those that are on the pcb manufactured by PCBWay. All that was wanted was the track route, not it's width. Also, the VCC (5V) and Gnd planes are not as per the original. On the original the Gnd was MOSTLY on the bottom side of the PCB and the VCC plane was MOSTLY on the top side.

The mounting holes were not added they are not required for debugging.

No BOM was included as the BOM from PCBWay should be used.

J5 & J7 are NOT pin numbered as per the available PDF for an SJ-3525N audio socket. They are numbered and wired as below, the same as the original schematic.

Pin 1 - Gnd

Pin 2 - Ring		Spkr on J6	Audio L on J5

Pin 3 - Ring Switched

Pin 4 - Tip Switched

Pin 5 - Tip		Mic on J6	Audio R on J5

J5A is NOT pin numbered as per the available PDF for a PJ-322 audio socket. It is numbered and wired as below, the same as the original schematic.

Pin 1 - Gnd

Pin 2 - Audio R 

Pin 3 - Comp

Pin 4 - Audio L

Pin 5 - Added as although it is connected to Pin 3 on the component it is NOT connected on PCB so needed it's own pin number.

Schematic Issues.

Net S6 goes to R70, Not R69

Net S5 goes to R69, not R70

KiCAD has numerous issues with this layout, not limited to track spacing, widths, via sizes, keepout, footprint overlaps.

I would not use this project to create gerbers to manufacture a PCB. I would use the project gerbers on PCBWay.

Have fun.
