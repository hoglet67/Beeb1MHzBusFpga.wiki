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
[[images/IMG_1664.JPG]]
[[images/IMG_1665.JPG]]

# FPGA Design

There is a binary build of the FPGA design here:
https://github.com/hoglet67/AtomFpga/blob/master/xilinx/release/AtomFpga_BeebAdapter.mcs

This .mcs file contains both the FPGA bitstream and the initial set of ROMs

# Connections

## Video

The VGA connection uses a Digilent PMod VGA plugged into Pmods PM0 and PM1.

## Audio

The Audio connection is provided by the on-board DAC that output to the two phono connections. Both left and right channels contain the same signal, which is the SID and Atom audio channels mixed together.

## Keyboard

The PS/2 keyboard is provided using two spare pins on the Digilent PMod VGA:

The PS/2 keyboard connections are as follows:

* PS/2 pin 1 DATA connects to PMOD 1.7
* PS/2 pin 2 N/C
* PS/2 pin 3 GND connects to 0V
* PS/2 pin 4 VCC connects to 3.3V
* PS/2 pin 5 CLK connects to PMOD 1.6
* PS/2 pin 6 N/C

I soldered an additional socket onto the bottom of the the PMod VGA to make detaching the keyboard easier:

I then made up a custom adapter that used a standard PS/2 socket and a short length of ribbon cable.

Hopefully some photos will make this clear:

[[images/IMG_1740.JPG]]
[[images/IMG_1741.JPG]]
[[images/IMG_1745.JPG]]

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
