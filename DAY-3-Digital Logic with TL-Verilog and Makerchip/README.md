# Day 03 – Digital Logic Design Using TL-Verilog and Makerchip

## Overview

Day 3 of the RISC-V MYTH Workshop focused on digital logic design using **TL-Verilog and the Makerchip IDE**. This day covered combinational logic, sequential logic, pipelining, and transaction validity.

The exercises provided practical experience in describing digital circuits using TL-Verilog, compiling designs, and analyzing circuit behavior through logic diagrams and simulation waveforms.

## Tools and Technologies

- **Makerchip IDE** – Online platform for TL-Verilog design and simulation.
- **TL-Verilog** – Transaction-Level Verilog for digital hardware design.
- **Verilog Concepts** – Combinational and sequential logic.
- **Waveform Viewer** – Simulation output analysis.

## Topics Covered

### 1. Introduction to Makerchip
- Explored the Makerchip IDE and its interface.
- Understood the editor, NAV-TLV, diagram, and waveform panels.
- Learned the basic TL-Verilog design and compilation workflow.

### 2. Combinational Logic Design
- Implemented and explored basic digital logic gates.
- Studied combinational logic behavior.
- Worked with arithmetic operations and logic expressions.

### 3. Vectors
- Understood vector declarations and bit-width representation.
- Performed arithmetic operations on multi-bit vectors.
- Observed vector values in simulation waveforms.

### 4. Multiplexer (MUX)
- Studied multiplexer operation and selection logic.
- Explored conditional data selection in TL-Verilog.

### 5. Combinational Calculator
- Implemented arithmetic operations:
  - Addition
  - Subtraction
  - Multiplication
  - Division
- Explored operation selection using a multiplexer.

### 6. Fibonacci Sequence
- Explored Fibonacci sequence generation.
- Understood the relationship between previous values and subsequent outputs.

### 7. Sequential Calculator
- Studied sequential circuit behavior.
- Explored clock-cycle-based operations and previous transaction values.

### 8. Pipelined Logic Design
- Understood the concept of pipelining in digital circuits.
- Explored pipeline stages using TL-Verilog.
- Implemented a three-stage Pythagorean calculation:
  - Stage 1: Squaring two input values.
  - Stage 2: Adding the squared values.
  - Stage 3: Calculating the square root.

### 9. Pipeline Optimization
- Explored pipeline stages, retiming, and high-frequency design concepts.
- Studied how dividing operations into stages can improve timing performance.

### 10. Transaction Validity
- Explored transaction validity concepts.
- Studied how validity signals help identify meaningful transactions in a pipeline.

## Practical Work

During this day, I worked with the Makerchip IDE to:

- Write and modify TL-Verilog code.
- Compile hardware designs.
- Inspect generated logic diagrams.
- Analyze simulation waveforms.
- Understand the relationship between combinational logic, sequential logic, and pipelined architectures.

## Key Learnings

- Understanding the difference between combinational and sequential circuits.
- Working with vectors and arithmetic expressions in TL-Verilog.
- Understanding multiplexers and arithmetic circuit design.
- Understanding clock-cycle-based sequential operations.
- Learning pipeline stages and transaction flow.
- Developing practical experience with hardware design and simulation using Makerchip.

## Screenshots

All practical exercise screenshots and implementation evidence are organized in the `screenshots/` folder.

```text
Day-03-RISC-V/
│
├── README.md
│
└── screenshots/
    ├── 01_makerchip_pyth.png
    ├── 02_comb_logic.png
    ├── 03_vectors.png
    ├── 04_mux.png
    ├── 05_comb_calc.png
    ├── 06_fib.png
    ├── 07_seq_calc.png
    ├── 08_pipeline_stages.png
    └── ...
```

## Conclusion

Day 3 provided practical exposure to digital hardware design using TL-Verilog and Makerchip. Working through combinational, sequential, and pipelined logic exercises strengthened my understanding of digital circuit implementation, simulation, and hardware design concepts.

**Continuing my journey towards RTL Design and VLSI Engineering.**

#RISCVMYTH #VSD #TLVerilog #Makerchip #DigitalDesign #RTLDesign #VLSI #RISCVDAY3
