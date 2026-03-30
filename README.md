# Logic Design and Microprocessor

This repository is an academic archive of laboratory assignments completed for the **Logic Design and Microprocessor** course. It consolidates **14 submission-ready PDF reports** that document practical work in digital logic, sequential circuit design, and introductory assembly language programming.

The collection reflects a progression from foundational Boolean logic to hardware-oriented digital systems and, finally, to low-level programming tasks implemented in NASM-style x86 assembly. The repository is intended to serve as a structured academic record, revision resource, and reference set for laboratory study.

## Repository Scope

The work in this repository is organized into three major academic areas:

1. **Combinational Logic Design**
   Covers truth tables, Boolean simplification, code conversion, arithmetic circuits, and comparator design using standard TTL ICs and Karnaugh-map based minimization.
2. **Sequential Logic Design**
   Covers asynchronous and synchronous counters as well as shift-register design using flip-flops.
3. **Microprocessor and Assembly Programming**
   Covers introductory 32-bit x86 assembly programs including output routines, number conversion, array processing, block transfer, and arithmetic operations.

## Repository Contents

```text
.
├── Assignment-1.pdf
├── Assignment-2.pdf
├── Assignment-3.pdf
├── Assignment-4.pdf
├── Assignment-5.pdf
├── Assignment-6.pdf
├── Assignment-7.pdf
├── Assignment-8.pdf
├── Assignment-9.pdf
├── Assignment-10.pdf
├── Assignment-11.pdf
├── Assignment-12.pdf
├── Assignment-13.pdf
├── Assignment-14.pdf
└── README.md
```

## Assignment Index

| No. | File | Area | Assignment Focus |
| --- | --- | --- | --- |
| 1 | [Assignment-1.pdf](Assignment-1.pdf) | Combinational Logic | Verification of basic logic gate truth tables and simplification of Boolean expressions |
| 2 | [Assignment-2.pdf](Assignment-2.pdf) | Combinational Logic | Design of Excess-3 to BCD and BCD to Excess-3 code converters using K-map |
| 3 | [Assignment-3.pdf](Assignment-3.pdf) | Combinational Logic | Implementation of a full adder using multiplexer IC 74153 |
| 4 | [Assignment-4.pdf](Assignment-4.pdf) | Combinational Logic | Design of a 2-bit comparator using 3:8 decoder IC 74138 |
| 5 | [Assignment-5.pdf](Assignment-5.pdf) | Sequential Logic | Design and implementation of an asynchronous up/down counter using JK flip-flop IC 7476 |
| 6 | [Assignment-6.pdf](Assignment-6.pdf) | Sequential Logic | Design of a synchronous up/down counter using JK flip-flops |
| 7 | [Assignment-7.pdf](Assignment-7.pdf) | Sequential Logic | Design of a 4-bit shift register using D flip-flop IC 7474 |
| 8 | [Assignment-8.pdf](Assignment-8.pdf) | Assembly Programming | Hello World program in NASM using a macro-based print routine |
| 9 | [Assignment-9.pdf](Assignment-9.pdf) | Assembly Programming | Printing a 2-digit hexadecimal number |
| 10 | [Assignment-10.pdf](Assignment-10.pdf) | Assembly Programming | Counting positive and negative numbers in an array |
| 11 | [Assignment-11.pdf](Assignment-11.pdf) | Assembly Programming | Transferring data from one array to another |
| 12 | [Assignment-12.pdf](Assignment-12.pdf) | Assembly Programming | Converting a 4-digit hexadecimal value to a 5-digit BCD representation |
| 13 | [Assignment-13.pdf](Assignment-13.pdf) | Assembly Programming | Converting BCD input to hexadecimal form |
| 14 | [Assignment-14.pdf](Assignment-14.pdf) | Assembly Programming | Multiplication of two 8-bit numbers using successive addition |

## Technical Coverage

### Digital Logic Concepts

- Boolean algebra and logic gate verification
- Truth-table construction and interpretation
- Karnaugh-map based simplification
- Code converters
- Adder and comparator design
- Decoder and multiplexer based realization of combinational circuits

### Sequential Circuit Concepts

- JK and D flip-flop operation
- Ripple counters and synchronous counters
- Up/down counting logic
- Serial data movement through shift registers

### Assembly Language Concepts

- NASM program structure using `.data` and `.text` sections
- Linux system-call based output using `int 80h`
- Macro definition and reuse
- Array traversal and counting operations
- Block data transfer
- Number-system conversion between HEX and BCD
- Arithmetic by iterative addition

## Laboratory Tools and Hardware

The hardware-oriented assignments reference commonly used TTL ICs and breadboard-based lab setups, including:

- IC 7408, IC 7432, IC 7404
- IC 74153, IC 74138
- IC 7476, IC 7474
- Breadboard, connecting wires, LEDs, and +5V supply
- Clock source or pulse generator for sequential-circuit experiments

The microprocessor assignments are written in **NASM-style x86 assembly** and follow a Linux-oriented system-call convention.

## Document Format

Each PDF report is structured in a conventional academic lab style and generally includes:

- Aim
- Required apparatus or program listing
- Relevant theory
- Truth tables, logic expressions, or algorithmic steps
- Output or result summary




