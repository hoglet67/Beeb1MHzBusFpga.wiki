**Introduction**

A development release of the HD Life FPGA project is now available:
https://github.com/hoglet67/Beeb1MHzBusFpga/releases

It's compiled to run at 1600x1200 resolution over VGA (connected using a Digilent PMOD-VGA plugging into PMOD 1 and 2).

Other resolutions are possible (including 800x600, 1024x768, 1280x1024 and 1920x1080), but these require changing a `define in the [life.v file](https://github.com/hoglet67/Beeb1MHzBusFpga/blob/master/life/life.v#L13) and rebuilding the FPGA.

I hope to make a multi-boot version available soon that supports several resolutions.

**Compatibility with MMFS**

If using MMFS as a filesystem, loading of RLE files will fail unless you disable any higher priority DFS-like file system, because OSWORD A=7F is used to speed up loading. On a Master 128, do this with *UNPLUG 9 followed by Ctrl-Break.

**Compatibility with DataCentre**

The original DataCentre hardware will not play nicely on the 1MHz bus with other devices that implement paged RAM at &FDxx. This includes the Music 5000 and HD Life FPGA projects.

Since DataCentre is now Open Source, Dominic Beesley has created an updated CPLD and RAMFS 2.0 that resolve this issue. It's available [here](https://github.com/dominicbeesley/DataCentre), for more details see the Stardot thread [here](https://stardot.org.uk/forums/viewtopic.php?t=17222).

The HD LIfe FPGA projects is compatible with the updated DataCentre and RAMFS 2.0, as long as you enable DataCentre's DTRAP mode (using *DTRAP).
