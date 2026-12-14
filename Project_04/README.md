# 16-Bit Block-Ripple Carry-Lookahead Adder Design in ASAP7 FinFET

Transistor-level design, sizing, and timing characterization of a 16-bit unsigned adder in the ASAP7 7 nm predictive FinFET process at 0.7 V. The adder is built bottom-up from static CMOS gates into propagate/generate cells, a 4-bit carry generator, a 4-bit carry-lookahead block (CLA4), and finally four CLA4 blocks connected through their carries.

With an 11.22 fF load on every output, equivalent to 32 reference inverters, the full-length carry reaches Cout in **198.2 ps**. The required limit is 333 ps (3 GHz equivalent). The latest sum bit, S15, settles slightly later at about 208 ps, so every output meets the 3 GHz requirement in the tested transition, while the 200 ps (5 GHz) stretch target is met at Cout but not at S15.

<p align="center">
  <img src="diagrams/cla16_architecture.svg"
       alt="Block diagram of the 16-bit adder: four CLA4 blocks linked by carries C4, C8 and C12"
       width="850">
</p>

<p align="center">
  <em>Figure 1. Adder architecture. Carries are computed in parallel inside each block and ripple between blocks.</em>
</p>

### Project highlights

| Parameter | Value |
|---|---|
| Architecture | 16-bit block-ripple carry-lookahead, 4 groups of 4 bits |
| Technology | ASAP7 7 nm predictive FinFET, regular threshold voltage (RVT) devices |
| Supply, corner, temperature | 0.7 V, TT, 25 °C |
| Logic style | Static CMOS, two-level NAND-NAND carry logic |
| Reference inverter | 3-fin NMOS, 4-fin PMOS, 6.329 ps average delay at 1 fF |
| Output load | 11.22 fF on each of 17 outputs (32 reference inverters) |
| B0 to Cout delay | 165.4 ps at 1 fF, 198.2 ps at 11.22 fF |
| Latest sum output, S15 | About 208 ps at 11.22 fF, read from the waveform |
| Timing status | 333 ps requirement met. 200 ps stretch target met at Cout only |
| Implementation level | Schematic and transient simulation. No layout |

## Contents

1. [Project Overview](#1-project-overview)
2. [Tools and Technologies](#2-tools-and-technologies)
3. [Carry-Lookahead Principles](#3-carry-lookahead-principles)
4. [System Architecture](#4-system-architecture)
5. [Logic Gates and Transistor Sizing](#5-logic-gates-and-transistor-sizing)
6. [CLA4 Building Blocks](#6-cla4-building-blocks)
7. [Top-Level Integration](#7-top-level-integration)
8. [Functional Verification](#8-functional-verification)
9. [Output Load Characterization](#9-output-load-characterization)
10. [Timing and Critical Path Analysis](#10-timing-and-critical-path-analysis)
11. [Engineering Discussion](#11-engineering-discussion)
12. [Results Summary](#12-results-summary)
13. [Repository Structure and Available Design Files](#13-repository-structure-and-available-design-files)
14. [Conclusion](#14-conclusion)

---

## 1. Project Overview

In a ripple-carry adder the carry may have to pass through every bit position in turn, so delay grows with word length. Carry-lookahead logic removes that dependency by computing carries directly from the inputs, but its gates grow wider with each bit. This project takes the middle path: full lookahead inside 4-bit groups, where the widest gate has five inputs, and a simple ripple connection between groups.

### Design targets

| Target | Value | Type |
|---|---|---|
| Function | 16-bit unsigned addition with carry-in and carry-out | Requirement |
| Propagation delay, 50% to 50% | 333 ps or less, a 3 GHz equivalent | Requirement |
| Output drive | 32 reference inverters on every output | Requirement |
| Propagation delay | 200 ps or less, a 5 GHz equivalent | Stretch target |
| Devices | RVT NMOS and PMOS, 20 nm gate length, 0.7 V | Constraint |

The adder is combinational and has no clock. The frequencies above are reciprocals of a delay limit and are used only as a shorthand for it.

### Design methodology

```mermaid
flowchart TD
    A["Size reference inverter: 3 NMOS fins, 4 PMOS fins"] --> B["Derive NAND2 and NOR2 sizes from series stack depth"]
    B --> C["Build AND2, OR2, XOR2 from those cells"]
    C --> D["Simulate all gates over every input pair"]
    D --> E["Build PG cell and 4-bit carry generator"]
    E --> F["Assemble CLA4, then CLA16"]
    F --> G["Functional simulation: 8 + 0 and 8 + 1"]
    G --> H["Full carry propagation at 1 fF"]
    H --> I["Extract inverter input capacitance, scale by 32"]
    I --> J["Full carry propagation at 11.22 fF"]
    J --> K["Compare delay with the 333 ps and 200 ps limits"]
```

1. **Reference first.** One balanced inverter sets the drive strength that the other gates are sized to match, and it also defines the unit of output load.
2. **Verify before reuse.** The basic gates were simulated together before they were placed in larger cells.
3. **Reuse one block.** A single CLA4 cell is instantiated four times, so the 16-bit level contains only block-to-block wiring.
4. **Light load, then real load.** Running the same transition at 1 fF and 11.22 fF separates the delay of the carry logic from the cost of driving the output.

---

## 2. Tools and Technologies

| Item | Use in this project |
|---|---|
| ASAP7 7 nm predictive process | `nmos_rvt` and `pmos_rvt` FinFET devices, 20 nm gate length |
| Cadence Virtuoso | Schematics, symbols, and hierarchy |
| Cadence ADE Explorer | Simulation setup |
| HSPICE (`hspiceD` interface) | Transient circuit simulation |
| Cadence ViVA and the Virtuoso Calculator | Waveforms, threshold crossings, and charge integration |

### Simulation conditions

| Parameter | Value |
|---|---|
| Analysis | Transient |
| Supply voltage | 0.7 V |
| Process corner and temperature | TT, 25 °C |
| Input rise and fall times | 10 ps |
| Input pulse in the adder runs | Rises at 200 ps, falls at 710 ps, observed for 1 ns |
| Delay threshold | 0.35 V, 50% of the supply, on input and output |
| Transition time thresholds | 0.07 V and 0.63 V, 10% and 90% of the supply |
| Output load | 1 fF for functional and preliminary runs, 11.22 fF for the loaded run |

---

## 3. Carry-Lookahead Principles

For each bit $i$, two signals describe what the bit does to a carry:

$$
P_i = A_i \oplus B_i \qquad G_i = A_i B_i
$$

where

- $P_i$ = propagate: the bit passes an incoming carry on
- $G_i$ = generate: the bit creates a carry regardless of the incoming one

The carry into the next bit and the sum are then

$$
C_{i+1} = G_i + P_i C_i \qquad S_i = P_i \oplus C_i
$$

Used directly, the carry equation is a ripple chain, because $C_{i+1}$ waits for $C_i$. Substituting it into itself removes the intermediate carries:

$$
C_1 = G_0 + P_0 C_0
$$

$$
C_2 = G_1 + P_1 G_0 + P_1 P_0 C_0
$$

$$
C_3 = G_2 + P_2 G_1 + P_2 P_1 G_0 + P_2 P_1 P_0 C_0
$$

$$
C_4 = G_3 + P_3 G_2 + P_3 P_2 G_1 + P_3 P_2 P_1 G_0 + P_3 P_2 P_1 P_0 C_0
$$

Every carry is now a two-level sum of products of signals that are available at the same time. The cost shows in the last term: $C_4$ needs a five-input product and a five-way sum. Extending this flat form to 16 bits would need 17-input gates, which series transistor stacks cannot support at a useful speed. That is why lookahead stops at four bits here.

---

## 4. System Architecture

### Block partition

| Block | Operand bits | Carry in | Carry out | Sum bits |
|---|---|---|---|---|
| 0 | A[3:0], B[3:0] | Cin | C4 | SUM[3:0] |
| 1 | A[7:4], B[7:4] | C4 | C8 | SUM[7:4] |
| 2 | A[11:8], B[11:8] | C8 | C12 | SUM[11:8] |
| 3 | A[15:12], B[15:12] | C12 | Cout | SUM[15:12] |

### Interface

| Signal | Direction | Width | Description |
|---|---|---|---|
| A[15:0] | Input | 16 | First unsigned operand |
| B[15:0] | Input | 16 | Second unsigned operand |
| Cin | Input | 1 | Carry into bit 0, tied to ground in all simulations |
| SUM[15:0] | Output | 16 | Sum, drawn as pins `S15` to `S0` |
| Cout | Output | 1 | Carry out of bit 15 |
| VDD, GND | Supply | 1 each | 0.7 V and ground |

### Operating sequence

1. All 16 bit positions form P and G at the same time, directly from the operands.
2. Block 0 resolves its four carries from P, G, and Cin. Its C4 becomes the carry input of block 1.
3. Blocks 1, 2, and 3 repeat this step, each waiting for the previous block carry if that carry matters.
4. In every block, an XOR2 per bit combines P with the local carry to form the sum.

A block carry depends on its predecessor only when all four of its propagate signals are 1. In any other case it is decided locally. The longest delay therefore needs an operand pair in which a carry is created at the bottom and passed by every higher bit.

### Design hierarchy

```mermaid
flowchart LR
    INV["INV<br/>2 transistors"]
    NAND2["NAND2<br/>4 transistors"]
    NANDX["NAND3, NAND4, NAND5"]
    AND2["AND2<br/>6 transistors"]
    XOR2["XOR2<br/>16 transistors"]
    PG["PG cell<br/>22 transistors"]
    CG["Carry_Logic4<br/>18 gates"]
    CLA4["CLA4"]
    CLA16["CLA16"]
    INV -- "x1" --> AND2
    NAND2 -- "x1" --> AND2
    NAND2 -- "x4" --> XOR2
    AND2 -- "x1" --> PG
    XOR2 -- "x1" --> PG
    INV -- "x4" --> CG
    NAND2 -- "x5" --> CG
    NANDX -- "x9" --> CG
    PG -- "x4" --> CLA4
    CG -- "x1" --> CLA4
    XOR2 -- "x4" --> CLA4
    CLA4 -- "x4" --> CLA16
```

*Arrows show cell instances, counted from the schematics.*

| Component | Function | Implementation | Role in the adder |
|---|---|---|---|
| PG | P = A ⊕ B, G = A B | XOR2 and AND2 | One per bit, prepares signals for lookahead |
| Carry_Logic4 | C1 to C4 from P, G, Cin | Two-level NAND-NAND | One per block, sets the carry speed |
| Sum gate | S = P ⊕ C | XOR2 | One per bit, drives a sum output |
| CLA4 | 4-bit addition | 4 PG, 1 Carry_Logic4, 4 XOR2 | Repeated four times |

---

## 5. Logic Gates and Transistor Sizing

### Reference inverter

| Schematic | Symbol |
|---|---|
| ![Inverter schematic with a 4-fin PMOS and a 3-fin NMOS](images/logic-gates/inverter_schematic.png) | ![Inverter symbol](images/logic-gates/inverter_symbol.png) |

<p align="center">
  <em>Figure 2. Reference inverter. PMOS M1 has 4 fins and NMOS M0 has 3 fins, both with l = 20 nm.</em>
</p>

Measured with a 1 fF load:

| Quantity | Value |
|---|---|
| Output rise time, 10% to 90% | 7.746 ps |
| Output fall time, 90% to 10% | 8.094 ps |
| Rise/fall mismatch, relative to the average | 4.39% |
| High-to-low delay, $t_{PHL}$ | 6.385 ps |
| Low-to-high delay, $t_{PLH}$ | 6.273 ps |

The average propagation delay is

$$
t_{pd} = \frac{t_{PHL} + t_{PLH}}{2} = \frac{6.385 + 6.273}{2} = 6.329\ \text{ps}
$$

The pull-up is slightly faster than the pull-down, but the difference is small enough to use 3 and 4 fins as the unit of drive strength.

### Sizing rule

Two equal transistors in series have roughly twice the resistance of one. To keep the worst-case path of each gate close to the reference inverter, a device in a stack of depth $k$ receives $k$ times the reference fin count:

$$
N_{fin} = k\ N_{fin,ref}
$$

where $N_{fin,ref}$ is 3 for NMOS and 4 for PMOS. Parallel devices keep the reference size, because a single conducting device must be able to switch the output alone. Fins are discrete, and this rule conveniently gives whole numbers.

| NAND2 | NOR2 |
|---|---|
| ![NAND2 schematic with two parallel 4-fin PMOS and two series 6-fin NMOS devices](images/logic-gates/nand2_schematic.png) | ![NOR2 schematic with two series 8-fin PMOS and two parallel 3-fin NMOS devices](images/logic-gates/nor2_schematic.png) |
| ![NAND2 symbol](images/logic-gates/nand2_symbol.png) | ![NOR2 symbol](images/logic-gates/nor2_symbol.png) |

<p align="center">
  <em>Figure 3. NAND2 doubles its series NMOS to 6 fins. NOR2 doubles its series PMOS to 8 fins.</em>
</p>

### Composite gates

| AND2 | OR2 | XOR2 |
|---|---|---|
| ![AND2 schematic: NAND2 followed by an inverter](images/logic-gates/and2_schematic.png) | ![OR2 schematic: NOR2 followed by an inverter](images/logic-gates/or2_schematic.png) | ![XOR2 schematic built from four NAND2 cells](images/logic-gates/xor2_schematic.png) |
| ![AND2 symbol](images/logic-gates/and2_symbol.png) | ![OR2 symbol](images/logic-gates/or2_symbol.png) | ![XOR2 symbol](images/logic-gates/xor2_symbol.png) |

<p align="center">
  <em>Figure 4. Composite gates assembled from the sized primitives.</em>
</p>

The XOR2 uses $N = \overline{A B}$ as a shared node, so that its output is

$$
\overline{\overline{A N} \cdot \overline{B N}} = A \oplus B
$$

This needs only true inputs and restores full logic levels at every stage. The price is area and up to three NAND2 delays in series, which becomes visible in the [timing of the sum outputs](#10-timing-and-critical-path-analysis).

### Sizing table

| Gate | Structure | NMOS fins per device | PMOS fins per device | Transistors | Total fins |
|---|---|---|---|---|---|
| INV | Static CMOS | 3 | 4 | 2 | 7 |
| NAND2 | Static CMOS | 6 | 4 | 4 | 20 |
| NOR2 | Static CMOS | 3 | 8 | 4 | 22 |
| AND2 | NAND2 + INV | 6 and 3 | 4 and 4 | 6 | 27 |
| OR2 | NOR2 + INV | 3 and 3 | 8 and 4 | 6 | 29 |
| XOR2 | 4 × NAND2 | 6 | 4 | 16 | 80 |

Two points about this cell set:

- **NOR2 and OR2 are not used in the adder.** They were sized and verified with the others, but the carry logic needs only INV and NAND gates. The table shows why that is a good outcome: at the same nominal drive strength a NOR2 costs 22 fins and presents 11 fins to each input, against 20 and 10 for a NAND2, and under this rule the gap widens with more inputs.
- **NAND3, NAND4, and NAND5 sizes are not documented.** Their symbols appear in the carry generator, but no transistor-level view or fin count is available for them.

### Gate verification

| Testbench | Transient response |
|---|---|
| ![Testbench with six gates sharing two pulse inputs, each with a load capacitor](images/logic-gates/logic_gates_testbench.png) | ![Transient response of all six gates over 800 ps](images/logic-gates/logic_gates_transient.png) |

<p align="center">
  <em>Figure 5. All six gates driven by the same inputs, with a load capacitor on each output. From top to bottom: INV, NAND2, NOR2, AND2, OR2, XOR2.</em>
</p>

Input A toggles every 100 ps and B every 200 ps, so the inputs step through all four combinations and then repeat. The settled output levels are:

| Interval | A | B | INV (of A) | NAND2 | NOR2 | AND2 | OR2 | XOR2 |
|---|---|---|---|---|---|---|---|---|
| 0 to 100 ps | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 |
| 100 to 200 ps | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 1 |
| 200 to 300 ps | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 |
| 300 to 400 ps | 1 | 1 | 0 | 0 | 0 | 1 | 1 | 0 |

All outputs agree with their truth tables. At 200 ps both inputs switch in opposite directions and XOR2 should stay high; the plot shows only a disturbance of a few tens of millivolts there. The brief excursions beyond the rails at other edges are consistent with gate-to-drain coupling and settle before the next input change.

---

## 6. CLA4 Building Blocks

<p align="center">
  <img src="diagrams/cla4_structure.svg"
       alt="CLA4 block diagram: four PG cells, the carry generator, and four sum XOR2 gates"
       width="850">
</p>

<p align="center">
  <em>Figure 6. Functional structure of the 4-bit block, redrawn from the schematic.</em>
</p>

### Propagate and generate cell

| Schematic | Symbol |
|---|---|
| ![PG cell schematic with an XOR2 producing P and an AND2 producing G](images/cla4/pg_schematic.png) | ![PG cell symbol with inputs A and B and outputs G and P](images/cla4/pg_symbol.png) |

<p align="center">
  <em>Figure 7. PG cell. A and B feed an XOR2 for P and an AND2 for G.</em>
</p>

| A | B | P | G | Effect on the carry |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | Stops it |
| 0 | 1 | 1 | 0 | Passes it |
| 1 | 0 | 1 | 0 | Passes it |
| 1 | 1 | 0 | 1 | Creates one |

P is used twice, once in the carry generator and once in the sum XOR2. Using XOR instead of OR for the propagate signal is what makes that sharing possible.

### Carry generator

The sum-of-products equations from [Section 3](#3-carry-lookahead-principles) could be built from AND and OR gates, but in static CMOS each of those contains an extra inverter. Applying De Morgan's theorem gives the same function with NAND gates and one inverter:

$$
C_4 = \overline{\ \overline{G_3} \cdot \overline{P_3 G_2} \cdot \overline{P_3 P_2 G_1} \cdot \overline{P_3 P_2 P_1 G_0} \cdot \overline{P_3 P_2 P_1 P_0 C_0}\ }
$$

Each carry then costs two inverting stages. The single-literal term needs only the inverter.

<p align="center">
  <img src="diagrams/carry_generator_logic.svg"
       alt="Gate-level logic of C1 to C4 with first-level NAND gates and a final NAND per carry"
       width="850">
</p>

<p align="center">
  <em>Figure 8. Gate-level carry logic, transcribed from the schematic. Orange gates carry the signal in the critical path test.</em>
</p>

| Complete schematic | Symbol |
|---|---|
| ![Complete carry generator schematic with four groups of NAND gates, one group per carry](images/cla4/carry_generator_schematic.png) | ![Carry generator symbol with P, G and Cin inputs and C1 to C4 outputs](images/cla4/carry_generator_symbol.png) |

<p align="center">
  <em>Figure 9. Complete Carry_Logic4 schematic with 18 gates. From top to bottom, the four groups produce C1, C2, C3, and C4.</em>
</p>

| C1 | C2 |
|---|---|
| ![C1 logic: inverter, NAND2 and output NAND2](images/cla4/carry_generator_c1.png) | ![C2 logic: inverter, NAND2, NAND3 and output NAND3](images/cla4/carry_generator_c2.png) |
| **C3** | **C4** |
| ![C3 logic: inverter, NAND2, NAND3, NAND4 and output NAND4](images/cla4/carry_generator_c3.png) | ![C4 logic: inverter, NAND2, NAND3, NAND4, NAND5 and output NAND5](images/cla4/carry_generator_c4.png) |

<p align="center">
  <em>Figure 10. Detail of each carry group. The vertical wires on the left are the shared P, G, and Cin nets.</em>
</p>

Every carry has the same logic depth, but not the same expected delay. C1 uses two-input gates and C4 uses five-input gates, whose longer series NMOS stacks and larger output capacitance tend to make them slower. Because C4 is also the only carry that leaves the block, the widest local gates sit on the global carry path.

The block carry input is the other point of concern. It drives one NAND gate in each of the four groups plus the sum XOR2 of the lowest bit, which adds two more NAND2 inputs. The output NAND5 of blocks 0, 1, and 2 therefore drives six gate inputs in the next block.

### Complete 4-bit block

<p align="center">
  <img src="images/cla4/cla4_schematic.png"
       alt="CLA4 schematic with four PG cells on top, the carry generator in the middle and four XOR2 gates at the bottom"
       width="850">
</p>

<p align="center">
  <em>Figure 11. CLA4 schematic. Four PG cells feed Carry_Logic4, and four XOR2 gates combine P with the carries to drive S3 to S0.</em>
</p>

<p align="center">
  <img src="images/cla4/cla4_symbol.png"
       alt="CLA4 symbol with 4-bit operands, Cin, Cout and four sum pins"
       width="480">
</p>

<p align="center">
  <em>Figure 12. CLA4 symbol. C4 of the carry generator leaves the block as Cout.</em>
</p>

---

## 7. Top-Level Integration

<p align="center">
  <img src="images/cla16/cla16_schematic.png"
       alt="Top-level schematic with four CLA4 instances and carries connected from right to left"
       width="900">
</p>

<p align="center">
  <em>Figure 13. CLA16 schematic. The least significant block is on the right, and each Cout connects to the Cin of the block to its left.</em>
</p>

<p align="center">
  <img src="images/cla16/cla16_symbol.png"
       alt="CLA16 symbol with 32 operand pins, 16 sum pins, Cin, Cout and supplies"
       width="680">
</p>

<p align="center">
  <em>Figure 14. CLA16 symbol, used in all adder testbenches.</em>
</p>

The top level contains four instances and no other logic. There is no second-level lookahead unit, and the sum and carry outputs are driven directly by the last gate inside each block, with no output buffers.

### Transistor count

| Cell | Composition | Transistors |
|---|---|---|
| PG | 16 + 6 | 22 |
| Carry_Logic4 | 4 INV, 5 NAND2, 4 NAND3, 3 NAND4, 2 NAND5 | 96 |
| CLA4 | 4 × 22 + 96 + 4 × 16 | 248 |
| **CLA16** | 4 × 248 | **992** |

This count is derived from the schematics. It assumes that the NAND3, NAND4, and NAND5 cells are standard complementary gates with two transistors per input, since their internal schematics are not available. Sum and propagate XOR2 gates account for 512 of the 992 transistors, a little over half.

### Worked example: 0xFFFF + 0x0001

This example is worked out from the logic equations and explains the pattern used for timing.

| Step | Block 0 | Blocks 1 to 3 |
|---|---|---|
| Operands | A = 1111, B = 0001 | A = 1111, B = 0000 |
| Propagate, bits 3 to 0 | 1110 | 1111 |
| Generate, bits 3 to 0 | 0001 | 0000 |
| Term that sets the block carry | $P_3 P_2 P_1 G_0$ | $P_3 P_2 P_1 P_0 C_{in}$ |
| Carry out | 1 | 1, only after the previous block |
| Sum | 0000 | 0000 |

Bit 0 is the only position that generates a carry, and all 15 higher positions propagate it. The result is SUM = 0x0000 with Cout = 1, which is 65,536.

---

## 8. Functional Verification

<p align="center">
  <img src="images/cla16/functional_testbench.png"
       alt="Functional testbench with A3 tied to the supply, B0 driven by a pulse source and 1 fF on every output"
       width="900">
</p>

<p align="center">
  <em>Figure 15. Functional testbench. A3 is tied to 0.7 V, a pulse source drives B0, and all other operand bits and Cin are grounded. Each output drives 1 fF.</em>
</p>

The testbench holds A at 8 and switches B between 0 and 1. It checks that a constant input reaches its own sum bit unchanged, that a changing input affects only its own bit when no carry is involved, and that unrelated outputs stay quiet.

| Input B0 | Input A3 |
|---|---|
| ![B0 highlighted, a pulse from 200 ps to 710 ps](images/cla16/functional_transient_b0.png) | ![A3 highlighted, constant at 0.7 V](images/cla16/functional_transient_a3.png) |
| **Output S0** | **Output S3** |
| ![S0 highlighted, following B0 after the gate delay](images/cla16/functional_transient_s0.png) | ![S3 highlighted, constant at 0.7 V](images/cla16/functional_transient_s3.png) |

<p align="center">
  <em>Figure 16. One functional run with each active signal highlighted in turn. S0 follows B0 after the delay of two XOR2 gates, and S3 stays high throughout.</em>
</p>

S0 settles at full logic levels after both edges. S3 shows no visible disturbance when B0 switches. Every other sum bit and Cout remain at 0 V.

The carry propagation runs in [Section 10](#10-timing-and-critical-path-analysis) add two more operand pairs:

| A | B | Expected result | Simulated result | Status |
|---|---|---|---|---|
| 8 | 0 | 8, Cout = 0 | Only S3 high | Pass |
| 8 | 1 | 9, Cout = 0 | S3 and S0 high | Pass |
| 65,535 | 0 | 65,535, Cout = 0 | All sum bits high, Cout low | Pass |
| 65,535 | 1 | 0, Cout = 1 | All sum bits low, Cout high | Pass |

These vectors cover the quiet case and the longest carry chain. They are not exhaustive: Cin was never driven high, and operands that generate carries inside blocks 1, 2, or 3 were not simulated.

---

## 9. Output Load Characterization

Each of the 17 outputs has to drive 32 reference inverters. There were two ways to model that:

| Method | Added elements | Trade-off |
|---|---|---|
| Connect real inverters | 544 inverters | Captures nonlinear gate capacitance, larger simulation |
| Connect an equivalent capacitor | 17 capacitors | Simple and fast, but the value must be justified by measurement |

The capacitor was chosen, and its value was extracted from a separate simulation of the reference inverter.

<p align="center">
  <img src="images/load-characterization/inverter_input_testbench.png"
       alt="Inverter testbench with a pulse source on the input and no load on the output"
       width="520">
</p>

<p align="center">
  <em>Figure 17. Input capacitance testbench. The current of source V0 is the current into the inverter input. The output is unloaded.</em>
</p>

| Input voltage | Output voltage |
|---|---|
| ![Inverter input pulse](images/load-characterization/inverter_input_voltage.png) | ![Inverter output falling and rising](images/load-characterization/inverter_output_voltage.png) |

<p align="center">
  <img src="images/load-characterization/inverter_input_current.png"
       alt="Input source current with a negative spike at the rising edge and a positive spike at the falling edge"
       width="700">
</p>

<p align="center">
  <em>Figure 18. Input and output voltage, and the source current. Current flows only during the two input edges, with peaks near 45 µA. It is negative on the rising edge because the simulator counts current entering the source as positive.</em>
</p>

The charge delivered during the rising edge, divided by the voltage step, gives an effective capacitance:

$$
Q_{in} = \left| \int_{190\ \text{ps}}^{300\ \text{ps}} I_{in}(t)\ dt \right| \qquad C_{in} = \frac{Q_{in}}{\Delta V} \qquad C_L = 32\ C_{in}
$$

where $I_{in}$ is the input source current and $\Delta V$ = 0.7 V. The 190 ps to 300 ps window contains the whole 10 ps input ramp and the settling that follows it.

| Quantity | Calculator result | Value |
|---|---|---|
| Input charge | ![Calculator result 245.5E-18](images/load-characterization/input_charge_result.png) | 245.5 aC |
| Input capacitance | ![Calculator result 350.6E-18](images/load-characterization/input_capacitance_result.png) | 0.3506 fF |
| Load of 32 inverters | ![Calculator result 11.22E-15](images/load-characterization/equivalent_load_result.png) | 11.22 fF |

<p align="center">
  <em>Figure 19. Charge integration results from the Virtuoso Calculator.</em>
</p>

Substituting the values confirms the chain: 245.5 aC / 0.7 V = 0.351 fF, and 32 × 0.3506 fF = 11.22 fF. With 7 fins per inverter, the input capacitance corresponds to about 0.05 fF per fin.

This is an effective large-signal value. It averages the voltage-dependent gate capacitance over a full swing and includes the charge coupled from the output as it switches the other way. A fixed capacitor reproduces the total charge but not how it is distributed during the edge.

---

## 10. Timing and Critical Path Analysis

### Test pattern

A is fixed at 0xFFFF and Cin at 0, while B0 switches and the other bits of B stay at 0. Before the edge, all 16 propagate signals are 1 and no carry exists. When B0 rises, bit 0 stops propagating and starts generating, and the new carry must travel through all four blocks.

<p align="center">
  <img src="diagrams/critical_path.svg"
       alt="Gate-level carry path from B0 through four blocks to Cout and S15"
       width="850">
</p>

<p align="center">
  <em>Figure 20. Carry path in this test, traced through the schematics. Cout is 10 inverting stages from B0 and S15 is 13.</em>
</p>

To first order, the delay to Cout is the sum of one generate delay and four block carry delays:

$$
t_{pd,Cout} \approx t_{PG} + \sum_{j=0}^{3} t_{CLG,j}
$$

where $t_{PG}$ is the delay of the generate AND2 and $t_{CLG,j}$ the carry generator delay of block $j$. The sum over four blocks is the ripple part of the architecture.

### Preliminary run: 1 fF per output

<p align="center">
  <img src="images/timing/critical_path_testbench_1ff.png"
       alt="Critical path testbench with all A bits at 0.7 V, B0 pulsed and 1 fF loads"
       width="900">
</p>

<p align="center">
  <em>Figure 21. Critical path testbench. The A inputs connect to VDD, B15 to B1 and Cin to ground, and B0 to the pulse source.</em>
</p>

| Input B0 | Output Cout |
|---|---|
| ![Carry propagation at 1 fF with B0 highlighted](images/timing/critical_path_1ff_b0.png) | ![Carry propagation at 1 fF with Cout highlighted](images/timing/critical_path_1ff_cout.png) |

<p align="center">
  <em>Figure 22. Carry propagation with 1 fF loads. After B0 rises, S0 to S15 fall one after another and Cout rises. The order repeats after the falling edge.</em>
</p>

The sum outputs switch in four visible groups of four, one group per block. Within a group the spacing is small, and between groups there is a larger step while the carry crosses a block boundary.

<p align="center">
  <img src="images/timing/cout_delay_1ff_result.png"
       alt="Calculator result 165.4E-12 for the 1 fF run">
</p>

The delay from B0 to Cout, rising edge to rising edge at 0.35 V, is **165.4 ps**.

### Loaded run: 11.22 fF per output

<p align="center">
  <img src="images/timing/critical_path_testbench_11p22ff.png"
       alt="Critical path testbench with 11.22 fF on each of the 17 outputs"
       width="900">
</p>

<p align="center">
  <em>Figure 23. The same testbench with every load capacitor raised to 11.22 fF.</em>
</p>

| Input B0 | Output Cout |
|---|---|
| ![Carry propagation at 11.22 fF with B0 highlighted](images/timing/critical_path_11p22ff_b0.png) | ![Carry propagation at 11.22 fF with Cout highlighted](images/timing/critical_path_11p22ff_cout.png) |

<p align="center">
  <em>Figure 24. Carry propagation with 11.22 fF loads. Transitions are much slower, but all sum outputs and Cout reach full logic levels before B0 falls.</em>
</p>

<p align="center">
  <img src="images/timing/cout_delay_11p22ff_result.png"
       alt="Calculator result 198.2E-12 for the 11.22 fF run">
</p>

The delay from B0 to Cout is **198.2 ps**. The equivalent frequency is

$$
f_{eq} = \frac{1}{t_{pd}} = \frac{1}{198.2\ \text{ps}} = 5.045\ \text{GHz}
$$

This figure restates the delay of one path. It is not a maximum clock frequency, which would also have to include register setup time, clock-to-output delay, and clock uncertainty.

### Effect of output loading

| Metric | 1 fF | 11.22 fF | Change |
|---|---|---|---|
| B0 to Cout delay | 165.4 ps | 198.2 ps | +32.8 ps, +19.83% |
| Equivalent frequency | 6.046 GHz | 5.045 GHz | -16.55% |

The load grew by a factor of 11.2 while the delay grew by only a fifth. The reason is structural: the load capacitors connect only to the outputs, so they slow only the last gate of the path. Two load points give a slope of

$$
\frac{198.2 - 165.4}{11.22 - 1} = 3.21\ \text{ps/fF}
$$

Extending that line to zero load leaves about 162 ps, or 82% of the loaded delay, inside the carry logic. This is a two-point linear estimate, but it shows where optimization effort belongs.

### Arrival time of every output

Cout was the only output measured with the Calculator. Since all 17 outputs are plotted, the sum delays can be read from the same waveforms, which gives a more complete view.

<p align="center">
  <img src="diagrams/output_arrival_times.svg"
       alt="Arrival times of S0 to S15 and Cout at 1 fF and 11.22 fF, with S15 above the 200 ps line"
       width="850">
</p>

<p align="center">
  <em>Figure 25. Arrival time of each output after the rising edge of B0, derived from Figures 22 and 24.</em>
</p>

The values were obtained by locating the 0.35 V crossing of each trace in the plots. One pixel is 0.9 ps in the loaded plot and 1.3 ps in the 1 fF plot. Applied to Cout, the method returns 198.2 ps and 166.3 ps, against 198.2 ps and 165.4 ps from the Calculator. An uncertainty of about ±2 ps is assumed for the sum outputs.

| Output | 1 fF, B0 rising | 11.22 fF, B0 rising | 11.22 fF, B0 falling |
|---|---|---|---|
| S0 | 34 ps | 63 ps | 65 ps |
| S4 | 72 ps | 100 ps | 101 ps |
| S8 | 114 ps | 144 ps | 143 ps |
| S12 | 157 ps | 186 ps | 184 ps |
| S14 | 171 ps | 200 ps | 201 ps |
| **S15** | **178 ps** | **207 ps** | **208 ps** |
| Cout | 165.4 ps (Calculator) | 198.2 ps (Calculator) | 194 ps |

<p align="center">
  <img src="images/timing/critical_path_11p22ff_crossing_detail.png"
       alt="Enlarged view in which the red S15 trace crosses mid-supply after the green Cout trace"
       width="480">
</p>

<p align="center">
  <em>Figure 26. Enlarged section of Figure 24, about 344 ps to 491 ps. Along the 350 mV grid line just below the center, the falling S15 trace (red) crosses to the right of Cout (green).</em>
</p>

Three results follow:

- **S15 is the slowest output in this test, not Cout.** It trails Cout by about 9 ps after the rising edge of B0 and 14 ps after the falling edge. Figure 20 explains it: both paths share everything up to C12, and S15 then needs C15 plus a sum XOR2.
- **Crossing one block costs about 41 ps.** The steps from S0 to S4, S8, and S12 average 41.1 ps with the heavy load and 41.0 ps with the light one. The two agree because the block carries are internal nets without load capacitors, which supports the conclusion that loading affects only the final stage.
- **Block crossings dominate the total.** Three of them make up about 123 ps of the 207 ps to S15.

### Timing margins

<p align="center">
  <img src="diagrams/timing_budget.svg"
       alt="Bars for the Cout and S15 delay compared with the 200 ps and 333 ps limits"
       width="850">
</p>

<p align="center">
  <em>Figure 27. Loaded delay against both timing limits.</em>
</p>

| Limit | Cout, 198.2 ps | S15, about 208 ps |
|---|---|---|
| 333 ps, required | Met, 134.8 ps margin (40.48%) | Met, about 125 ps margin (38%) |
| 200 ps, stretch | Met, 1.8 ps margin (0.90%) | Missed by about 8 ps (4%) |

The requirement is met with room to spare. The stretch target is not met by the adder as a whole in this transition, because the result is complete only when S15 has settled, at an equivalent of about 4.8 GHz. Even at Cout, a margin of 1.8 ps leaves almost no allowance for wire parasitics or a slower corner.

---

## 11. Engineering Discussion

### Why the architecture works at this width

A 16-bit ripple-carry adder has 16 carry stages in sequence. Here the carry crosses four blocks, and the local carries inside each block are ready soon after the block carry arrives. Gate fan-in stays at five or below, and one block design covers the full width. No ripple-carry version was simulated, so the benefit is argued from the structure and not from a measured comparison.

### What limits the speed

| Limitation | Evidence |
|---|---|
| Sequential block carries | About 41 ps per block, the largest part of the delay |
| NAND5 gates on the global carry path | Two in series in blocks 1 to 3, each with a five-input series NMOS stack |
| Fan-out of the block carry | Each inter-block carry drives six gate inputs |
| NAND-based sum XOR2 | Three extra stages after C15, which make S15 the last output |
| Unbuffered outputs | The last logic gate drives 11.22 fF directly, adding about 30 ps over a 1 fF load |

### Sizing considerations

Matching the resistance of every gate to the reference inverter is simple and aims for similar rise and fall times, but it gives all gates the same nominal strength regardless of what they drive. The output gates see 11.22 fF, or 32 reference inverter inputs, while the internal gates see only a few gate inputs. Sizing by load, for example with the method of logical effort, would strengthen the gates that need it. The requirement was met without any such upsizing.

Stack compensation also has a cost. Wider series devices restore the pull-down strength but add gate capacitance to every net that drives them, so wide NAND gates slow the stage before them as well.

### Is this the worst-case pattern?

The test exercises the full carry chain, but the schematics suggest that another pattern could be slightly slower. Here the carry starts at G0, which drives four gate inputs, and enters block 0 through a NAND4. If Cin is 1 and bit 0 changes from stopping to propagating a carry, it starts at P0 instead. That net drives six gate inputs, including the sum XOR2, and the block 0 path then goes through the NAND5. This pattern was not simulated. The margin of about 125 ps makes a violation of the 333 ps limit unlikely at TT, but 208 ps should be read as the slowest observed delay and not as a proven worst case.

### Possible improvements

None of the following was implemented:

- **Second-level lookahead.** Group propagate and generate signals would let C4, C8, and C12 be computed in parallel and target the largest delay component directly.
- **Faster sum XOR.** A transmission-gate or compound-gate XOR could shorten the final step to S15, the output that decides the 200 ps target.
- **Output buffers or stronger output gates.** These would separate the load from the logic gates, at the cost of extra stages or input capacitance.
- **Compound gates in the carry path.** AOI-based carry logic could reduce the number of wide NAND gates.
- **Carry-select upper blocks.** These would trade extra area for fewer sequential block delays.

---

## 12. Results Summary

| Result | Value | Source |
|---|---|---|
| Gate functions, six cells | Correct for all input combinations | Simulation |
| Adder function | Correct for four operand pairs, including the full carry chain | Simulation |
| Reference inverter delay at 1 fF | 6.329 ps average | Simulation |
| Reference inverter rise and fall times | 7.746 ps and 8.094 ps | Simulation |
| Reference inverter input capacitance | 0.3506 fF | Simulation and integration |
| Equivalent load of 32 inverters | 11.22 fF | Calculation |
| B0 to Cout, 1 fF | 165.4 ps | Simulation |
| B0 to Cout, 11.22 fF | 198.2 ps | Simulation |
| B0 to S15, 11.22 fF | ≈ 207 ps and ≈ 208 ps, falling and rising output | Read from plotted waveforms |
| Delay per block crossing | ≈ 41 ps | Derived from plotted waveforms |
| Load sensitivity at Cout | 3.21 ps/fF | Calculation from two load points |
| Transistor count | 992 | Derived from schematics, with the assumption in Section 7 |

### Scope of verification

| Item | Status |
|---|---|
| Transistor-level schematics of INV, NAND2, NOR2, and composite gates | Completed |
| Functional simulation | Completed for four operand pairs |
| Full carry propagation at 1 fF and 11.22 fF | Completed at TT, 25 °C, 0.7 V |
| Calculator measurement of sum output delays | Not performed, read from plots instead |
| Cin-driven paths and random operand tests | Not simulated |
| SS and FF corners, voltage and temperature variation | Not simulated |
| Power and energy | Not measured |
| Physical layout, DRC, LVS, and parasitic extraction | Not performed |

All delays are schematic-level. Wire resistance and capacitance would add to them, particularly on the block carries and on the shared P, G, and Cin nets in the carry generator.

---

## 13. Repository Structure and Available Design Files

```text
Project_04/
|-- README.md
|-- diagrams/
|   |-- carry_generator_logic.svg
|   |-- cla16_architecture.svg
|   |-- cla4_structure.svg
|   |-- critical_path.svg
|   |-- output_arrival_times.svg
|   `-- timing_budget.svg
`-- images/
    |-- cla16/                    top-level schematic, symbol, functional testbench, and waveforms
    |-- cla4/                     PG cell, carry generator, and 4-bit block
    |-- load-characterization/    inverter input capacitance extraction
    |-- logic-gates/              gate schematics, symbols, and verification
    `-- timing/                   critical path testbenches, waveforms, and delay results
```

The available design artifacts are the circuit schematics, symbols, testbenches, simulation waveforms, and Calculator results shown above. The original Cadence Virtuoso design database, simulation netlists, raw waveform data, and the NAND3, NAND4, and NAND5 cell views are not included. The files in `diagrams/` were created for this documentation. There are no analysis scripts: measurements were made in the Virtuoso Calculator, and the remaining arithmetic is given in the text.

### Calculator expressions

| Measurement | Expression |
|---|---|
| Rise time | `cross(VT("/Y_INV") 0.63 1 "rising" nil nil) - cross(VT("/Y_INV") 0.07 1 "rising" nil nil)` |
| Fall time | `cross(VT("/Y_INV") 0.07 1 "falling" nil nil) - cross(VT("/Y_INV") 0.63 1 "falling" nil nil)` |
| High-to-low delay | `cross(VT("/Y_INV") 0.35 1 "falling" nil nil) - cross(VT("/A_w") 0.35 1 "rising" nil nil)` |
| Low-to-high delay | `cross(VT("/Y_INV") 0.35 1 "rising" nil nil) - cross(VT("/A_w") 0.35 1 "falling" nil nil)` |
| Load of 32 inverters | `32 * abs(integ(clip(IT("/V0/PLUS") 190p 300p))) / 0.7` |
| B0 to Cout delay | `cross(VT("/Cout") 0.35 1 "rising" nil nil) - cross(VT("/B0") 0.35 1 "rising" nil nil)` |

---

## 14. Conclusion

A 16-bit adder was built in ASAP7 FinFET technology from individually sized static CMOS gates, using four identical carry-lookahead blocks with two-level NAND carry logic. It produced correct results for the tested operands and carried a signal from bit 0 to Cout in 198.2 ps while driving the equivalent of 32 reference inverters on every output.

Looking at all outputs instead of Cout alone refines that result. Every output settles within about 208 ps, well inside the 333 ps requirement, but S15 and not Cout decides when the sum is complete, and it misses the 200 ps stretch target by about 8 ps. The delay is dominated by about 41 ps per block crossing and not by the output load, so second-level lookahead and a faster sum XOR are the most promising next steps.

---

[Back to the repository overview](../README.md)
