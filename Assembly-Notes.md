## Preparation

Start by giving the board a quick clean with IPA

## Assembly

_Important note - the silk screen shows the FPGA module connectors (J2,3,10,14) on the component side of the adaptor board. This is correct for the way the that eepizza board is normally supplied (with its connectors on the same side as the FPGA). However, if you have ordered the board in the other configuration (with its connectors on the opposite side to the FPGA), then you need to fit the FPGA modules connectors on the solder side of the adaptor board. Otherwise, it won't fit!_

if your FPGA board has it's connectors soldered to the opposite side than the FPGA, the y

It's recommended to assemble in the following order

- The surface mount 512KX8 SRAM (U4)
- 100R resistors (R8,9)
- 330R resistors (R5,6)
- 1K resistors (R1,2,3,4,10,11)
- 10K resistor (R7)
- 0.1uF axial decouplig capacitors (C1,2,3 on the reverse of the board)
- 0.1uF axial decouplig capacitors (C4)
- 0.1uF axial decouplig capacitors (C5,6). One side of these is above the SRAM chip and mus be soldered from the top. Bend the lead and cut it just long enough to go about half way through the board. Solder from the top side, using the minimal amount of solder to get a good joint.
- SIL socket strips (for the resistor networks)
- IC Sockets (for U1,2,3,5)
- LEDs - the cathode (short leg) goes in the square pad connected to ground. I use green for the user LED and red for the power LED.
- 2x6 pin right angle connectors (J3,4,12) - make sure these fit tight against the PCB.
- 2x20 pin straight connectors (J2,3)
- 2x6 pin straight connector (J10)
- 1x2 pin straight connector (J14)
- 1x2, 1x3 and 2x2 pin headers (J8,9,11, 13)
- 2x17 way IDC connector (J1)
- 2N3904 transistors (Q1,2)
- 1uF capacitors (C7,C8)
- 10uF capacitor (long lead (+) to the square pad)
- phono connectors (J6,7)

At this point, before fitting the switches, clean as much flux off the board using IPA. I find that if IPA/flux gets inside the switches it can make them unreliable.

Finally, fit the two tactile switches.
