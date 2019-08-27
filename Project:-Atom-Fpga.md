# Introduction

This project is a full implementation of AtomFpga for the Beeb 1MHz Bus FPGA Adapter board.

It supports the following features:
- 32K of normal RAM
- 8K of Video RAM
- Atom 2K15 compatible RamRom card (with 8 soft loadable paged ROMs)
- AtoMMC2 (using a soft AVR core running at 32MHz)
- AtomGodilVideo providing VGA output, including 80x40 text mode and [lots more goodies](https://github.com/hoglet67/AtomGodilVideo/wiki).
- UART, upto 115200 baud
- SID Audio

No connection to the 1MHz Bus Port is required.

[[images/IMG_1661.JPG]]
[[images/IMG_1662.JPG]]

# FPGA Design

There is a binary build of the FPGA design here:
https://github.com/hoglet67/AtomFpga/blob/master/xilinx/release/AtomFpga_BeebAdapter.mcs

This .mcs file contains both the FPGA bitstream and the initial set of ROMs. This should be programmed into the FLASH EEPROM on the eepizza board in the normal manner.

Note: because this design also uses stores the Atom ROM data in the EEPROM, it's not possible to run it simply by uploading a .bit file to the FPGA. The .mcs file must be programmed to the EEPROM.

# Connections

## Video

The VGA connection uses a Digilent PMod VGA plugged into Pmods PM0 and PM1.

## Audio

The Audio connection is provided by the high quality on-board DAC that outputs to the two phono connectors. Both left and right channels contain the same signal, which is the SID and Atom audio channels mixed together.

## Keyboard

The PS/2 keyboard is provided using two spare pins on the Digilent PMod VGA:

The PS/2 keyboard connections are as follows:

* PS/2 pin 1 DATA connects to PMOD 1.7
* PS/2 pin 2 N/C
* PS/2 pin 3 GND connects to 0V
* PS/2 pin 4 VCC connects to 3.3V
* PS/2 pin 5 CLK connects to PMOD 1.6
* PS/2 pin 6 N/C

I soldered an additional socket onto the bottom of the the PMod VGA adapter to make detaching the keyboard easier. I then made up a custom adapter that used a standard PS/2 socket and a short length of ribbon cable.

Hopefully some photos will make this clear:
[[images/IMG_1740.JPG]]
[[images/IMG_1741.JPG]]
[[images/IMG_1745.JPG]]

Important note: The PMOD inputs are not 5V tolerant, so the keyboard must be powered off 3V3. Some keyboards are happy with this, some are not. I'm using a HP Model SK-2880 which works reliably from 3V3. These are widely available.

## SD Card

The SD Card plugs into the top row of PM2. 

I used a standard Arduino SD Card adapter, and made two modifications:
* Desoldered the 3.3V regulator (as we will be supplying 3.3V directly)
* Soldered a 7cm extension cable to the 3V3 pin

The connections (left to right) are as follows:
* 3V3 connects to 3V3
* GND connects to 0V
* MISO connects to PMOD 2.3 
* SCK connects to PMOD 2.2
* MOSI connects to PMOD 2.1
* CS connects to PMOD 2.0

Physically, the 5 pins (GND, MISO, SCK, MOSI, CS) connects directly, and the final connection, 3V3, is made with the extension cable.

Hopefully some photos will make this clear:

[[images/IMG_1742.JPG]]
[[images/IMG_1747.JPG]]
[[images/IMG_1744.JPG]]

I just looked on ebay and couldn't see any identical modules. However, this one should do th job:
https://www.ebay.co.uk/itm/61F8-D899-USB-Memory-Module-Kit-Adapter-Storage-Components-for-Arduino-SD-Card/303222061923

The SD Card should be freshly formatted with FAT32, and the you can unzio the latest version of the [Atom Software Archive](https://github.com/hoglet67/AtomSoftwareArchive/releases).

# Usage

This FPGA implementation behaves very much like Atom2K15 and Atom2K18.

The system speed can be changed on the fly as follows:
* F1 - 1 MHz
* F2 - 2 MHz
* F3 - 4 MHz
* F4 - 8 MHz

The break key is F10.

SW1 on the FPGA Board also acts a BREAK.

LED1 on the FPGA indicates SD Card activity. It's also on when BREAK is pressed.

To boot the Atom Software Archive, press Shift-F10.

There is a hidden menu item in the Atom Software Archive that will preload a set of interesting ROMs. To run this, simply press R from the archive spash screen. The following ROMs are loaded:
- P-Charme
- GAGS
- JBOX
- JOSBOX
- SALFAA
- Atomic Windows
- SDDOS 3
- FPGA Utils

You can find manual for most of these ROMS [here](http://tinyurl.com/atomroms)

Two of my favourite demos are:
- Star Wars Asciimation (Chapter B)
- Bad Apple (Chapter B)

The Clear 4 full screen version of Bad Apple is best run at 8MHz. Switch to 8MHz first, then load the program, otherwise the SID sound track runs too fast.

[[images/IMG_1664.JPG]]
[[images/IMG_1665.JPG]]




