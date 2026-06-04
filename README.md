# 3-Bit Parity Checker Layout Using Microwind

## Overview

This project presents the design and implementation of a 3-Bit Parity Checker using CMOS technology in Microwind. The circuit detects whether the number of logic '1' inputs in a 3-bit binary word is odd or even. The layout was designed, simulated, and verified using Microwind software.

## Objective

* To understand CMOS layout design principles.
* To implement a 3-bit parity checker using CMOS logic.
* To verify the functionality through simulation.
* To gain practical experience with VLSI layout design tools.

## Theory

A parity checker is a digital circuit used for error detection in digital communication systems. It determines whether the number of logic '1's in a binary sequence is odd or even.

For a 3-bit input (A, B, C), the parity output is given by:

Parity = A ⊕ B ⊕ C

Where ⊕ represents the XOR operation.

The output is:

* Logic 1 when the number of input 1's is odd.
* Logic 0 when the number of input 1's is even.

## Truth Table

| A | B | C | Parity Output |
| - | - | - | ------------- |
| 0 | 0 | 0 | 0             |
| 0 | 0 | 1 | 1             |
| 0 | 1 | 0 | 1             |
| 0 | 1 | 1 | 0             |
| 1 | 0 | 0 | 1             |
| 1 | 0 | 1 | 0             |
| 1 | 1 | 0 | 0             |
| 1 | 1 | 1 | 1             |

## Tools Used

* Microwind
* CMOS Technology
* Digital Logic Design Concepts

## Design Methodology

1. Derived the parity checker logic equation.
2. Implemented the XOR-based circuit design.
3. Created the CMOS layout in Microwind.
4. Performed Design Rule Check (DRC).
5. Simulated the circuit to verify functionality.
6. Analyzed the output waveform.

## Results

* Successfully designed the 3-bit parity checker layout.
* Verified correct operation through simulation.
* Output matched the expected truth table for all input combinations.

## Applications

* Error detection in communication systems.
* Data transmission and storage systems.
* Digital processors and embedded systems.
* Network communication protocols.

## Future Scope

* Design higher-bit parity generators and checkers.
* Implement the design using advanced CMOS technologies.
* Integrate parity circuits into larger VLSI systems.

## Author

Rajesh Joshi

## Project Status

Completed
