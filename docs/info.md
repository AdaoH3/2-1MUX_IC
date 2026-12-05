<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

NAND 1 has both inputs tied to A, so it works as an inverter and produces A'.
NAND 2 takes I0 and A, giving (I0 · A)'.
NAND 3 takes I1 and A', giving (I1 · A')'.
NAND 4 combines the outputs of NAND 2 and NAND 3, giving Q = (I0 · A) + (I1 · A').

## How to test

Set ui[1] (I1) and ui[2] (I0) to different values, for example I0 = 1 and I1 = 0. Set ui[0] (A) to 1. uo[0] (Q) should match I0. Set ui[0] (A) to 0. uo[0] (Q) should match I1. Check with 2:! MUX Truth Table.

## External hardware

N/A
