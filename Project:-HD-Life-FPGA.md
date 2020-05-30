## Introduction

*HD Life FPGA* is an FPGA implementation of Conway's Life for the Beeb 1MHz Bus FPGA board.

It uses a Digilent PMOD VGA (Digilent Part No 410-345) to connect to a VGA monitor (get this at [RS 146-5603](https://uk.rs-online.com/web/p/processor-microcontroller-development-kits/1465603/) or [Farnell 2768189](https://uk.farnell.com/digilent/410-345/pmod-board-video-graphics-array/dp/2768189))

[[images/life_board.jpg]]

Hardware features include:
- supports resolutions up to full HD (1920x1080) over VGA at 60Hz
- video is refreshed at 60fps regardless of the complexity of the scene
- upto 8 life pipeline stages can be cascaded, allowing speedup factors between 1x and 8x (< and > keys)
- cell computation rate at 1920x1080 with 8 pipeline stages is ~1 billion cells / second
- supports 1x, 2x, 4x, 8x and 16x zoom (Z and X keys)
- supports fixed panning (cursor keys, and tab to reset)
- supports velocity based panning (shift cursor keys, and copy to stop)
- supports single stepping
- the playfield can be set to wrap or not at the boundaries (using F4)
- the boundaries can be made visible or not (using F5)

Software features include:
- user interface runs on the Beeb screen in Mode 0
- written in 6502 assembler and is highly responsive
- statistics such as generation and cell counts update in real time
- supports upto 4 disks of RLE pattern files (max 24 files per disk)
- disks are indexed at run time, making it easy to add new files (e.g. by downloading from [LifeWiki](https://www.conwaylife.com/wiki/Main_Page)
- RLE files are displayed in alphabetical order (using a 6502 implementation of [QuickSort](http://c64os.com/post/?p=58))
- RLE metadata (such as name, author and pattern size) is displayed alongside filenames

[[images/life_ui.png]]

## Installation

A development release of the HD Life FPGA project is available at:
https://github.com/hoglet67/Beeb1MHzBusFpga/releases

This includes Beeb disc images and FPGA programming files:
```
beeb_fpga_life_20200530_1436/fpgalife0.ssd
beeb_fpga_life_20200530_1436/fpgalife1.ssd
beeb_fpga_life_20200530_1436/fpgalife2.ssd
beeb_fpga_life_20200530_1436/fpgalife3.ssd
beeb_fpga_life_20200530_1436/loader.log
beeb_fpga_life_20200530_1436/life_1024_768.bin
beeb_fpga_life_20200530_1436/life_1024_768.bit
beeb_fpga_life_20200530_1436/life_1024_768.mcs
beeb_fpga_life_20200530_1436/life_1280_1024.bin
beeb_fpga_life_20200530_1436/life_1280_1024.bit
beeb_fpga_life_20200530_1436/life_1280_1024.mcs
beeb_fpga_life_20200530_1436/life_1280_720.bin
beeb_fpga_life_20200530_1436/life_1280_720.bit
beeb_fpga_life_20200530_1436/life_1280_720.mcs
beeb_fpga_life_20200530_1436/life_1280_768.bin
beeb_fpga_life_20200530_1436/life_1280_768.bit
beeb_fpga_life_20200530_1436/life_1280_768.mcs
beeb_fpga_life_20200530_1436/life_1600_1200.bin
beeb_fpga_life_20200530_1436/life_1600_1200.bit
beeb_fpga_life_20200530_1436/life_1600_1200.mcs
beeb_fpga_life_20200530_1436/life_1920_1080.bin
beeb_fpga_life_20200530_1436/life_1920_1080.bit
beeb_fpga_life_20200530_1436/life_1920_1080.mcs
beeb_fpga_life_20200530_1436/life_800_600.bin
beeb_fpga_life_20200530_1436/life_800_600.bit
beeb_fpga_life_20200530_1436/life_800_600.mcs
beeb_fpga_life_20200530_1436/multiboot.mcs
```

There are FPGA .bit and .mcs files for individual resolutions. These are programmed into the EEPIZZA board in the usual way using iMPACT (see [[Assembly Notes]] for a walk though of this step)

Alternatively, there is a single multiboot image that picks the resolution on power up by looking at jumpers on connector PM2, as shown in the diagram below.

One you have the board programmed, the User Interface software needs to be installed on the Beeb:
* Add the beebfpga0.ssd disk image to you Beeb MMB filesystem (or write to a real floppy disk)
* Boot the disc using Shift-BREAK.

[[images/life_pm2_jumpers.png]]

## Compatibility

**Compatibility with MMFS**

If using MMFS as a filesystem, loading of RLE files will fail unless you disable any higher priority DFS-like file system, because OSWORD A=7F is used to speed up loading. On a Master 128, do this with *UNPLUG 9 followed by Ctrl-Break.

**Compatibility with ADFS**

The software will not currently work with ADFS.

**Compatibility with DataCentre**

The original DataCentre hardware will not play nicely on the 1MHz bus with other devices that implement paged RAM at &FDxx. This includes the Music 5000 and HD Life FPGA projects.

Since DataCentre is now Open Source, Dominic Beesley has created an updated CPLD and RAMFS 2.0 that resolve this issue. It's available [here](https://github.com/dominicbeesley/DataCentre), for more details see the Stardot thread [here](https://stardot.org.uk/forums/viewtopic.php?t=17222).

The HD LIfe FPGA projects is compatible with the updated DataCentre and RAMFS 2.0, as long as you enable DataCentre's DTRAP mode (using *DTRAP).

**Compatibility with Second Processors**

The software will not currently work over the Tube; any second processor must be disable

## Ideas for Future Work

**Hardware:**
* Support Panning at 1x Zoom
* Support Zooming at any integer multiple (i.e. 2x 3x 4x 5x 6x 7x 8x)
* Produce a multi-boot version that supports several resolutions (selected using jumpers on PMOD 3)

**Software:**
* Populate disks 1-3 with interesting RLE pattern files
* Slow motion modes (i.e. update 1 frame in N) (might be easier to do this in hardware)
* Save playfield back to disk as a compressed bitmap (plus utility to convert to .png)
* Pattern editing mode

## Known Issues

* Some tearing may be visible at when panning at 2x Zoom (because there is insufficient block RAM to double buffer). At higher zoom the scaler buffer is double-buffered, so panning should be super smooth.
* Masking of the boundary only works well at 1x speed
* Panning not possible at 1x Zoom
* Boundary not visble at 1x Zoom
* Some VGA monitors have a panel with a fixed update rate, and slight frame rate difference result in judder. This is most noticable when using the velocity-based panning.

## Some images

[[images/life_6eng_1.jpg]]
[[images/life_6eng_2.jpg]]
[[images/life_6eng_4.jpg]]
[[images/life_6eng_8.jpg]]
[[images/life_6eng_16.jpg]]
