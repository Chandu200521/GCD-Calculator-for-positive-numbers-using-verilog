# GCD-Calculator-for-positive-numbers-using-verilog
Designed and implemented a GCD calculator for positive integers using Verilog HDL based on the Euclidean subtraction algorithm. Developed a modular RTL architecture with an FSM-based controller and datapath, verified functionality through simulation in Xilinx Vivado, and confirmed correct GCD computation using comprehensive test cases.
# GCD Calculator for Positive Numbers using Verilog HDL

## Overview

This project implements a **Greatest Common Divisor (GCD) Calculator** for positive integers using **Verilog HDL**. The design follows the **Euclidean subtraction algorithm**, where the larger number is repeatedly reduced by subtracting the smaller number until both numbers become equal. The final value represents the GCD.

The design is modular and consists of a controller and datapath architecture, making it easy to understand, simulate, and extend.

---

## Features

* Verilog HDL implementation
* Euclidean subtraction algorithm
* FSM-based controller
* Modular RTL architecture
* Synthesizable design
* Functional verification using a Verilog testbench
* Compatible with Xilinx Vivado

---

## Algorithm

1. Load two positive integers A and B.
2. Compare A and B.
3. If A > B, compute A = A − B.
4. If B > A, compute B = B − A.
5. Repeat until A = B.
6. The resulting value is the Greatest Common Divisor (GCD).

---

## Project Structure

```text
GCD-Calculator-Verilog/
│
├── src/
│   ├── gcd_top.v
│   ├── controller.v
│   ├── datapath.v
│   ├── comparator.v
│   ├── subtractor.v
│   ├── register.v
│   └── mux.v
│
├── tb/
│   └── gcd_tb.v
│
├── simulation/
│   ├── waveform.png
│   └── simulation_result.png
│
├── docs/
│   ├── FSM_Diagram.png
│   ├── Datapath_Block_Diagram.png
│   └── Algorithm_Flowchart.png
│
├── LICENSE
├── .gitignore
└── README.md
```

---

## Hardware Architecture

The design is divided into two major components:

* **Controller:** Implements a Finite State Machine (FSM) that controls the sequence of operations.
* **Datapath:** Contains registers, comparator, subtractor, multiplexers, and arithmetic logic used to perform the GCD computation.

---

## Simulation

The project was verified using a Verilog testbench in **Xilinx Vivado**.

Example test cases:

| Input A | Input B | Expected GCD |
| ------: | ------: | -----------: |
|      24 |      16 |            8 |
|      15 |      10 |            5 |
|      18 |      12 |            6 |
|      27 |       9 |            9 |
|      49 |      35 |            7 |

Simulation waveforms confirm correct controller operation, datapath functionality, and GCD output generation.

---

## Tools Used

* Verilog HDL
* Xilinx Vivado
* RTL Design
* Digital Logic Design

---

## Future Improvements

* Euclidean division-based algorithm for faster computation
* Parameterized input width
* FPGA implementation on Basys3 or other Xilinx boards
* UART interface for user input/output
* Performance and resource utilization analysis

---

## Author

**Purre H N S Chandra Shekar**

B.Tech Electronics and Communication Engineering (ECE)

Interested in RTL Design, Digital Design, and VLSI.
