## Introduction

This is a bill of materials for the Beeb 1MHz Bus FPGA Adapter board.

Latest schematics are here:
- [(github)](https://github.com/hoglet67/Beeb1MHzBusFpga/blob/master/kicad/v2/BusAdapter.pdf)
- [(raw.githack.com)](https://rawcdn.githack.com/hoglet67/Beeb1MHzBusFpga/6701e935116b03c07cd17331f471ea6b3a01f571/kicad/v2/BusAdapter.pdf)

## Resistors

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 100R  | [Farnell 2401727](https://uk.farnell.com/multicomp/mcmf006ff1000a50/res-100r-1-600mw-axial-metal-film/dp/2401727) | 2 | R8-9 | min order 10 |
| 330R | [Farnell 2401740](https://uk.farnell.com/multicomp/mcmf006ff3300a50/res-330r-1-600mw-axial-metal-film/dp/2401740) | 2 | R5-6 | min order 10 |
| 1K0 | [Farnell 2401753](https://uk.farnell.com/multicomp/mcmf006ff1001a50/res-1k-1-600mw-axial-metal-film/dp/2401753) | 6 | R1-4,10-11 | min order 10 |
| 10K | [Farnell 2401780](https://uk.farnell.com/multicomp/mcmf006ff1002a50/res-10k-1-600mw-axial-metal-film/dp/2401780) | 1 | R7 | min order 10  |
| 2K2 8-way network | [Farnell 9356916](https://uk.farnell.com/bourns/4609x-101-222lf/resistor-network-2k2/dp/9356916) | 6 | RN1-6  | 9 pin SIL package |

## Capacitors

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 0.1uF multi layer axial ceramic| [Farnell 2860037](https://uk.farnell.com/vishay/a104m15x7rf5taa/cap-0-1-f-50v-20-x7r/dp/2860037) | 6 | C1-6  | min order 10 |
| 1.0uF polyester film | [Farnell 2763216](https://uk.farnell.com/kemet/r82dc4100dq60k/cap-1-f-63v-10-pet-radial/dp/2763216) | 2 | C7-8 | check footprint if substituting |
| 10uF >16V radial electrolytic | [Farnell 2917914](https://uk.farnell.com/panasonic/eca2am100i/cap-10uf-100v-alu-elec-radial/dp/2917914) | 1 | C9 | min order 5 |

## Semiconductors

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 2N3904 NPN transistor | [Farnell 1574370](https://uk.farnell.com/multicomp/2n3904/transistor-npn-to-92/dp/1574370) | 2 | Q1-2 | min order 5 |
| SN74LVC245AN | [Farnell 1749756](https://uk.farnell.com/texas-instruments/sn74lvc245an/logic-bus-transcvr-octal-20dip/dp/1749756) | 3 | U1-3 | |
| IS61WV5128BLL-10TLI<br/>512Kx8 10ns SRAM | [Farnell 2901200](https://uk.farnell.com/integrated-silicon-solution-issi/is61wv5128bll-10tli/sram-4mbit-10ns-tsop-ii-44/dp/2901200) | 1 | U4 | | 
| MCP4822-E/P SPI DAC | [Farnell 1439413](https://uk.farnell.com/microchip/mcp4822-e-p/12bit-dac-spi-vref-dual-pdip8/dp/1439413) | 1 | U5 | |
| 0.3mm green LED | [Farnell 1581123](https://uk.farnell.com/multicomp/mcl034gt/led-3mm-32-green/dp/1581123) | 1 | D1 | min order 5 |
| 0.3mm red LED | [Farnell 1581122](https://uk.farnell.com/multicomp/mcl034gt/led-3mm-32-green/dp/1581122) | 1 | D2 | min order 5 |

## Sockets / Connectors

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 8 pin IC socket | [Farnell 1103844](https://uk.farnell.com/multicomp/2227mc-08-03-18-f1/socket-ic-dil-0-3-8way/dp/1103844) [CPC SC06498](https://cpc.farnell.com/unbranded/634008/ic-socket-8-pin-0-3/dp/SC06498) | 1 | | Min order 10 |
| 20 pin IC socket | [Farnell 1103848](https://uk.farnell.com/multicomp/2227mc-20-03-07-f1/socket-ic-dil-0-3-20way/dp/1103848)[ CPC SC06497](https://cpc.farnell.com/unbranded/634020/ic-socket-20-pin-0-3/dp/SC06497) | 3 |  | Min order 5 |
| 64 way 0.1" SIL socket strip | [Farnell 2839818](https://uk.farnell.com/preci-dip/310-87-164-41-001101/connector-rcpt-64pos-1row-2-54mm/dp/2839818) | 1 | for RN1-RN6 |
| 34 way male IDC connector | [Farnell 2217551](https://uk.farnell.com/amphenol/t816134a1r102ceu/header-l-latch-ra-2-54mm-34way/dp/2217551) | 1 | J1 | either straight or right angled can be used |
| 2x20 way straight female 0.1" socket | [Farnell 2827916](https://uk.farnell.com/wurth-elektronik/61304021821/connector-rcpt-40pos-2row-2-54mm/dp/2827916) | 2 | J2-3 | |
| 2x6 way right-angle female 0.1" socket | [Farnell 2827956](https://uk.farnell.com/wurth-elektronik/613012243121/connector-rcpt-12pos-2row-2-54mm/dp/2827956) | 3 | J4-5,12 | | 
| Lumberg 1553-02 RCA Socket | [Farnell 2472275](https://uk.farnell.com/lumberg/1553-02-black/rca-chassis-socket-90deg-2pos/dp/2472275) [RS 909-2235](https://uk.rs-online.com/web/p/rca-connectors/9092235) | 2 | J6-7 | very specific footprint |
| 1x2 way straight male 0.1" header | [Farnell 1593411](https://uk.farnell.com/multicomp/2211s-02g/header-1-row-vert-2way/dp/1593411)| 4 | J8-9,J11 | min order 50 |
| 2x6 way straight female 0.1" socket | [Farnell 2827902](https://uk.farnell.com/wurth-elektronik/61301221821/connector-rcpt-12pos-2row-2-54mm/dp/2827902) | 1 | J10 | | 
| 1x3 way straight male 0.1" header | [Farnell 1593412](https://uk.farnell.com/multicomp/2211s-03g/header-1-row-vert-3way/dp/1593412)| 2 | J13 | min order 50 |
| 1x2 way straight female 0.1" header | [Farnell 1593458](https://uk.farnell.com/multicomp/2212s-02sg-85/receptacle-tht-vertical-2-54mm/dp/1593458) | 2 | J14 | min order 50 |

## Miscellaneous

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 6mm Tactile Switch | [Farnell 1656423](https://uk.farnell.com/alps/skhhaka010/switch-spst-0-05a-12v-tht/dp/1656423)<br/>[RS 758-1941](https://uk.rs-online.com/web/p/tactile-switches/7581941) | 2 | SW1-2 | min order 10 |  
| M3 nylon standoffs (8mm) | [Farnell 1733419](https://uk.farnell.com/duratool/d01488/hex-threaded-spacer-nylon66-natural/dp/1733419)<br/>[CPC PC01654](https://cpc.farnell.com/duratool/d01488/hex-threaded-spacer-m3-nylon66/dp/PC01654) | 4 | |
| M3 machine screws (6mm) | [Farnell 1419986](https://uk.farnell.com/tr-fastenings/m3-6-prstmc-z100/screw-steel-bzp-6mm-m3-pk100/dp/1419986)| 4 | pack of 100 |

## Cable Assembly

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 34-way cable mounting IDC header with strain relief | [Farnell 2215256](https://uk.farnell.com/amphenol/t812134a101ceu/socket-idc-s-relief-2-54mm-34way/dp/2215256) |2 | | |
| 34-way IDC cable | [Farnell 1207445](https://uk.farnell.com/amphenol-spectra-strip/191-2801-134/ribbon-cable-34way-per-m/dp/1207445)| 1M | | |

## Accessories

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| Digilent PModVGA adapter | [Farnell 2768189](https://uk.farnell.com/digilent/410-345/pmod-board-video-graphics-array/dp/2768189) | 1 | | |

This supports designs that provide VGA Output (e.g. the [DSP Fractal Renderer](https://github.com/hoglet67/DSPFract/)).

## FPGA Module

[Xilinx FPGA SPartan 6 XS6SLX9 Core Board](https://www.ebay.com/itm/Xilinx-XC6SLX9-Spartan-6-FPGA-Core-Board-Nano-Size-/111640406811) (eBay seller eepizza, price ~£25)

The 6-pin programming header needs some modification to be accessible when the module is fitted. Options include:
- desolder the header and fit on the reverse side
- desolder the header and replace with a right angle version
- carefully bend the existing header so the pins are at a right angle
- message the seller when ordering and ask that the board be supplied with just this header unfitted

## Xilinx Programming Cable

[Xilinx USB Platform Cable Clone](https://www.ebay.co.uk/itm/Xilinx-Platform-USB-Download-Cable-Jtag-Programmer-for-FPGA-CPLD-C-Mod-XC2C64A/281641090853) (eBay seller t-mall2013, price ~£20)