**Introduction**

HD Life FPGA is an FPGA implementation of Conways's Life for the Beeb 1MHz Bus FPGA.

Hardware features include:
- supports resolutions up to full HD (1920x1080)
- video is refreshed at 60fps, regardless of the complexity of the scene
- upto 8 pipeline stages allow speedup factors between 1x and 8x (< and > keys)
- maximum cell computation rate at 1920x1080 is ~1 billion cells / second
- supports 1x, 2x, 4x, 8x and 16x zoom (Z and X keys)
- supports fixed panning (cursor keys, and tab to reset)
- supports velocity based panning (shift cursor keys, and copy to stop)
- the playfield can be set to wrap or not (using F4)
- when zoomed, the boundaries can be made visible or not (using F5)

Software features include:
- user interface runs on the Beeb screen in Mode 0
- written in 6502 assembler and is highly responsive
- statistics such a generation and cell counts updates in real time
- supports upto 4 discs of RLE pattern files
- files are sorted in alphabetical order (using a 6502 implementation of [QuickSort](http://c64os.com/post/?p=58))
- discs are indexed at run time, making it easy to add new files (e.g. by downloading from [LifeWiki](https://www.conwaylife.com/wiki/Main_Page)

** Installation **

A development release of the HD Life FPGA project is now available:
https://github.com/hoglet67/Beeb1MHzBusFpga/releases

It's compiled to run at 1600x1200 resolution over VGA (connected using a Digilent PMOD-VGA plugging into PMOD 1 and 2).

Program the design into the EEPIZZA board in the usual way (see [[Assembly Notes]] for a walk though of this step)

Add the beebfpga0.ssd disk image to you beeb filesystem.

Boot the disc using Shift-BREAK.

Other resolutions are possible (including 800x600, 1024x768, 1280x1024 and 1920x1080), but these require changing a `define in the [life.v file](https://github.com/hoglet67/Beeb1MHzBusFpga/blob/master/life/life.v#L13) and rebuilding the FPGA.

I hope to make a multi-boot version available soon that supports several resolutions.

**Compatibility with MMFS**

If using MMFS as a filesystem, loading of RLE files will fail unless you disable any higher priority DFS-like file system, because OSWORD A=7F is used to speed up loading. On a Master 128, do this with *UNPLUG 9 followed by Ctrl-Break.

**Compatibility with DataCentre**

The original DataCentre hardware will not play nicely on the 1MHz bus with other devices that implement paged RAM at &FDxx. This includes the Music 5000 and HD Life FPGA projects.

Since DataCentre is now Open Source, Dominic Beesley has created an updated CPLD and RAMFS 2.0 that resolve this issue. It's available [here](https://github.com/dominicbeesley/DataCentre), for more details see the Stardot thread [here](https://stardot.org.uk/forums/viewtopic.php?t=17222).

The HD LIfe FPGA projects is compatible with the updated DataCentre and RAMFS 2.0, as long as you enable DataCentre's DTRAP mode (using *DTRAP).
