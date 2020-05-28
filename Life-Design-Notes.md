## Design Iteration 1

Use pixel clock as the system clock, and a single 3x3 life cell

(inspired by: https://github.com/hrvach/Life_MiSTer)

At 1600x1200, the system clock is 162.5MHz, which will make timing increasing hard to meet.

Memory Controller uses 8 clocks for a Read Cycle/Write Cycle pair

Last commit of this version: 9ffd61cd

## Design Iteration 2

Use pixel clock / 2 as the system clock, and a pair of life cells

At 1600x1200, the system clock is 81.25MHz

Memory Controller uses 4 clocks for a Read Cycle/Write Cycle pair

This is working well, but there are a few topological issues:
- the left/right edges are connected helically (i.e. one-off from being a torus)
- the top/bottom edges are connected via an additional row of shift registers (in the life engine)
- the shift register is not directly loadable

## Design Iteration 3

(Inspired by [Hamsterwork's HDLIfe](https://web.archive.org/web/20180219060917/http://hamsterworks.co.nz/mediawiki/index.php/HDlife))

**Sequence of Rows:**
```
(NR+S+1) rows active, where S is the number of cascaded pipeline stages

        Mem Read           Mem Write
        --------           ---------
        Row NR-(S+1)
        Row NR-S
        ...
        Row NR-1
Video   Row 0
Video   Row 1           ==> Row 0 (*)
Video   Row 2           ==> Row 1
        ...
Video   Row NR-2        ==> Row NR-3
Video   Row NR-1        ==> Row NR-2
        Row 0           ==> Row NR-1 
```
(*) Minimally, writes to Row 0 need to be double buffered, so when it's re-read at the end, the original data is seen. Bank switching should happen after the last write has happened.

**Sequence of Cols:**
```
(NC+2) cols active  (the first and last col need to be read twice)

Col NC-1
Col 0
Col 1
...
Col NC-2
Col NC-1
Col 0
```
**Life Engine Sketch:**
```
                +== A[23:0] <== Read Data In
                |     ||||
                +=====================================+
                                                      |
                +== B[23:0] <== Delay[(N-1)*8-1:0] <==+
                |     ||||
                +=====================================+
                                                      |
                    C[16:0] <== Delay[(N-1)*8-1:0] <==+
                      ||||
Write Data Out <== [8x 3x3 Life Cells]
                    (bits 16..7)
```
Pipeline Delay is 3 clocks from Read Data to Write Data 

Make this byte wide with a clock enable

**Double Buffering and where to switch:**

```
Upper/Lower case distinguised the two buffers being used

* indicate here bank switching as to occur (only after the writes have completed)

. indicates inactive parts of the frame during h/v blanking

(start of visible frame 0)
A0 A1 A2 A3 A4 A5 A0 ..... B5
B0 B1 B2 B3 B4 B5 B0 ..... C5 -> a0...a5
C0 C1 C2 C3 C4 C5 C0 ..... D5 -> b0...b5
D0 D1 D2 D3 D4 D5 D0 ..... E5 -> c0...c5
E0 E1 E2 E3 E4 E5 E0 ..... F5 -> d0...d0
F0 F1 F2 F3 F4 F5 F0 ..... A5 -> e0...e5
A0 A1 A2 A3 A4 A5 A0 ..*.. f5 -> f0...f5
.
.
.
f0 f1 f2 f3 f4 f5 f0 ..... a5
(start of visible frame 1)
a0 a1 a2 a3 a4 a5 a0 ..... b5
b0 b1 b2 b3 b4 b5 b0 ..... c5 -> A0...A5
c0 c1 c2 c3 c4 c5 c0 ..... d5 -> B0...B5
d0 d1 d2 d3 d4 d5 d0 ..... e5 -> C0...C5
e0 e1 e2 e3 e4 e5 e0 ..... f5 -> D0...D0
f0 f1 f2 f3 f4 f5 f0 ..... a5 -> E0...E5
a0 a1 a2 a3 a4 a5 a0 ..*.. B5 -> F0...F5
.
.
.
F0 F1 F2 F3 F4 F5 F0 A5
(start of visible frame 2)
A0 A1 A2 A3 A4 A5 A0 ..... B5
```
