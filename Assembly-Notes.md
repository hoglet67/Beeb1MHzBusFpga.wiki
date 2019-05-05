## Introduction

This page covers:
- Assembling the Beeb 1MHz Bus FPGA Adaptor
- Initial testing
- Testing with Music 5000 on the Beeb/Master
- Testing with DSP Fractal Renderer on the Beeb/Master

_Important: The silk screen shows the FPGA module connectors (J2,3,10,14) mounted on the component side of the adaptor board. This is correct for how the FPGA module is normally supplied by eepizza (with its connectors on the same side as the FPGA). However, if you have ordered the FPGA module in the other configuration (with its connectors on the opposite side to the FPGA), then you need to fit the FPGA modules connectors on the solder side of the adaptor board. Otherwise, the module will notfit!_

## Assembly

Start by giving the board a quick clean on both sides with IPA

It's then recommended to assemble in the following order
- The surface mount 512Kx8 SRAM IC (U4)
- 100R resistors (R8,9)
- 330R resistors (R5,6)
- 1K0 resistors (R1,2,3,4,10,11)
- 10K resistor (R7)
- 0.1uF axial decoupling capacitors (C1,2,3 mounted on the solder side)
- 0.1uF axial decoupling capacitors (C4)
- 0.1uF axial decoupling capacitors (C5,6). One side of these is above the SRAM chip and must be soldered from the top. Bend the lead and cut it just long enough to go about half way through the board. Solder from the top side, using the minimal amount of solder to get a good joint.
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
- 10uF electrolytic capacitor - long lead (+) goes in the square pad
- phono connectors (J6,7)

At this point, before fitting the switches, clean as much flux off the board using IPA. I find that if IPA/flux gets inside the switches it can make them unreliable.

Fit the two tactile switches.

## Initial Testing

_Important: At this point, no links or ICs should be fitted, and the adapter should not be plugged into the Beeb._

Do the following:
- Separate the FPGA module from the adapter
- Attach the Xilinx programming cable to the JTAG connector on the FPGA module
- Apply power to the FPGA module via the USB connector (the LED on the programming cable should be green)
- Start iMPACT
- Program the [Music5000_lx9core.mcs](https://github.com/hoglet67/Music5000/raw/master/releases/latest/Music5000_lx9core.mcs) file into the W25Q32BV EEPROM
- Remove the USB cable
- Remove the programming cable
- Plug the FPGA module into the adapter
- Apply power to the FPGA module via the USB connector

At this point:
- The red power LED should be on
- The green user LED should be off
- Pressing either SW1 or SW2 should cause the green user LED to come on
- You should be able to measure approx 3.3V between pins 10 and 20 of U1, U2, U3
- Remove the USB cable

The assembly final steps are:
- Insert the 74LVC245 level shifters (U1,2,3)
- Insert the MCP4822 SPI DAC (U5)
- Insert the resistors networks (RN1.6) (pin 1 is marked with a dot, and this should go to end of the socket with the square solder pad). All face the same way.
- Fit jumpers to J8 (IRQ) and J9 (NMI)
- Fit the four M3 nylon standoffs with suitable M3 machine screws
- Apply power to the FPGA module via the USB connector
- Check the LEDs behave as before
- Remove the USB cable

## Powering the board in normal use

The Adapter + FPGA Module can be powered in one of two ways:
1. Using 5V from somewhere on the Beeb to the centre pin of J13 on the adapter
1. Using the USB port on the FPGA module

I prefer option (1), as it means the Beeb and the Adaptor/FPGA module power on and off at the same time. A suitable source of 5V is the tube connector, or the user port connector, using a long "dupont" style wire.

With (2), it's best to power on and off in the following order:
- Apply power to the USB port on the FPGA module
- Switch the beeb on
- Do stuff....
- Switch the beeb off
- Remove power from the USB port on the FPGA module

If you turn the Beeb on without the FPGA module powered, you may find the Beeb crashes. It's also possible the FPGA module could be damaged, but I think this is unlikely. But best avoid this all the same!

## Initial testing on a Beeb/Master

This assumes power option (1) above:
- Connect the adapter to the Beeb with a 34-way IDC Cable. Make sure pin 1 (normally the red side of the cable) is closest to the two links (J8/9).
- Connect a power cable from pin 39 of the tube socket to the centre pin of J13
- Connect a suitable amplfied set of speakers to the two phono connectors
- Power on the Beeb

If all goes well, this point you should see an Owl logo on the Beeb

(Add photo)

## Running the Music 5000 software (Master only)

TODO: Add instructions for a Beeb

This assumes a Master:
- Download and make available (either on a real floppy, or on a SD card file system) this [SSD image](https://github.com/stardot/b-em/blob/master/discs/Music5plus3000.ssd)
- Boot the disc
- It will load the AMPLE ROMs into sideways RAM and then reset
- Boot the disc again
- It will start AMPLE
- Select the Load program option
- Enter "ppach" as the filename
- Select the Run program option
- You should hear some nice classical music in stereo

## Running the DSP Fractal rendering demo

The above has tested everything apart from the SRAM chip. The DSP Fractal demo is a good test of this.

Do the following steps:
- Power off the Beeb (and adapter board)
- Connect a Digilent PmodVGA VGA adapter into Pmod PM0/1
- Connect this to a monitor
- Connect the programming cable to the FPGA module
- Download and make available (either on a real floppy, or on a SD card file system) this [SSD image](https://github.com/hoglet67/DSPFract/raw/master/releases/latest/269.ssd)
- Power on the Beeb (and adapter board)
- The OWL logo should still appear if you have the Music 5000 design loaded
- Start iMPACT
- Program the [dsp_fractal_lx9core.mcs](https://github.com/hoglet67/DSPFract/raw/master/releases/latest/dsp_fractal_lx9core.mcs) file into the W25Q32BV EEPROM
- Once programmed, you should see a Mandelbrot set appear on the VGA monitor
- LOAD and RUN the program MANDEL3 from the above disc image (269.ssd)
- This allows you to move around

The keys are as follows:
- Cursor keys to move up/down/left/roght
- Z and X to zoom in/out
- < and > to change palette
- A and S to change the max iterations (larger values are slower)


