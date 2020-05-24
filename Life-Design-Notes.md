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
(NR+2) rows active (the first and last row need to be read twice)

        Mem Read           Mem Write
        --------           ---------
Video   Row 0
Video   Row 1           ==> Row 0 (*)
Video   Row 2           ==> Row 1
        ...
Video   Row NR-2        ==> Row NR-3
Video   Row NR-1        ==> Row NR-2
        Row 0           ==> Row NR-1 (bank switch here)       
        Row NR-1
```
(*) Minimally, writes to Row 0 need to be double buffered, so when it's re-read at the end, the original data is seen. Bank switching should happen after processing the row indicated above.

**Sequence of Cols:**
```
(NC+2) cols active  (the first and last col need to be read twice)

Col 0
Col 1
...
Col NC-2
Col NC-1
Col 0
       <====== Row Increments at this point
Col NC-1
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