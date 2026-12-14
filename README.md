# Digital VLSI Design

Author: Saif Alomari

A collection of transistor-level CMOS design, simulation, and optimization projects. The work began in Fall 2026 and explores how circuit behavior, timing, transistor sizing, and performance respond to design decisions, using industry-standard electronic design automation tools, a 7 nm FinFET predictive process, and the SkyWater 130 nm process.

Each project directory contains its own detailed README with the design setup, simulation parameters, measured results, and the full set of simulation screenshots.

## Technical Areas

- CMOS digital circuit design
- FinFET and planar transistor sizing
- Standard cell design and cell reuse
- DC and transient circuit simulation
- Process corner analysis (TT, SS, FF)
- Propagation delay and timing optimization
- Capacitive loading
- Ring oscillator design
- Flip-flop design and data-driven clock gating
- Hold-time characterization and average power measurement
- Carry-lookahead adder architecture and hierarchical integration
- Critical path analysis and output load characterization
- Physical layout, DRC, and LVS
- Circuit performance analysis

## Tools and Technologies

| Category | Tool |
|---|---|
| Schematic capture | Cadence Virtuoso |
| Simulation control | Cadence ADE Explorer |
| Waveform measurement | Cadence ViVA Calculator |
| Circuit simulator | HSPICE, Spectre APS |
| Physical verification | Cadence PVS |
| Process models | ASAP7 7 nm predictive technology models, SkyWater 130 nm PDK |
| Device types | CMOS and FinFET circuit design |

## Projects

### [Project 01: CMOS Inverter Design and Timing Optimization](Project_01/README.md)

Transistor-level design and characterization of a static CMOS inverter in ASAP7 FinFET technology at a 0.7 V supply. In this project I:

- Designed the CMOS inverter schematic and symbol, plus DC and transient testbenches
- Analyzed the DC voltage transfer characteristic across a sweep of PMOS fin counts
- Investigated how PMOS and NMOS fin allocation moves the switching threshold
- Compared the transfer characteristic at the TT, SS, and FF process corners
- Optimized output rise and fall times under a fixed seven-fin budget into a 1 fF load
- Built a seven-stage ring oscillator from the inverter and began exploring its startup behavior

**Main result.** Among the six NMOS/PMOS fin splits tested, the most balanced configuration was:

| NMOS fins | PMOS fins | Load | Rise time | Fall time | Difference |
|---|---|---|---|---|---|
| 3 | 4 | 1 fF | 7.625 ps | 7.818 ps | 0.193 ps |

The ring oscillator and propagation delay measurements are still in progress; the project README states exactly what has and has not been verified.

### [Project 02: CMOS Standard Cell Design, Sizing, and Layout in SkyWater 130 nm](Project_02/README.md)

Transistor-level design of a static CMOS cell set at a 1.8 V supply, from inverter sizing through logic verification to a DRC-clean inverter layout. In this project I:

- Characterized inverter rise and fall times across PMOS widths and interpolated the balanced sizing
- Derived NAND2 and NOR2 transistor widths from the reference inverter using equal effective resistance
- Built AND2, XOR2, and a 2:1 multiplexer by reusing the NAND2 and inverter cells
- Verified every input combination of all five logic cells in transient simulation
- Drew the inverter layout and resolved well, tap, and metal violations through six DRC runs

**Main result.** With a 500 nm NMOS, 150 nm channel length, and no external load, the balanced inverter was:

| NMOS width | PMOS width | Rise time | Fall time | Difference | DRC |
|---|---|---|---|---|---|
| 500 nm | 3838 nm | 25.48 ps | 25.38 ps | 0.10 ps | 0 violations in 279 checks |

Layout versus schematic comparison did not pass because no schematic devices reached the comparison, and the multiplexer layout was not completed; the project README documents both.

### [Project 03: Transmission-Gate Flip-Flop Design with Data-Driven Clock Gating in ASAP7](Project_03/README.md)

Transistor-level design of a conventional transmission-gate flip-flop (TGFF) and a clock-gated version (TGFF_CG) in ASAP7 FinFET technology at 0.7 V and 5 GHz. In this project I:

- Built a 28-transistor master-slave flip-flop from inverters, tri-state inverters, and transmission gates
- Traced a non-toggling first version to incorrect clock phases by probing internal nodes, then corrected it
- Added XOR2 and AND2 gating logic that passes a clock pulse only when the input differs from the stored output
- Located the hold-time boundary with a post-edge data pulse swept in 10 ps and 1 ps steps
- Measured supply and clock source energy over ten clock cycles

**Main result.** Under the same clock, loads, and slowly changing input:

| Design | Transistors | Average power | Post-edge data change |
|---|---|---|---|
| TGFF | 28 | 3.053 µW | Safe at every tested delay from 0 to 100 ps |
| TGFF_CG | 50 | 2.326 µW (23.8% lower) | Fails up to 90 ps, safe from 91 ps |

The work is schematic-level, with no layout or parasitic extraction; the project README explains why the power saving weakens the hold behavior.

### [Project 04: 16-Bit Block-Ripple Carry-Lookahead Adder Design in ASAP7 FinFET](Project_04/README.md)

Transistor-level design of a 16-bit CMOS adder in ASAP7 FinFET technology at 0.7 V, from individually sized logic gates to the complete hierarchy. In this project I:

- Sized static CMOS gates by fin count to match a balanced 3-fin NMOS, 4-fin PMOS reference inverter
- Built a 4-bit carry-lookahead block with two-level NAND carry logic and reused it four times
- Extracted the inverter input capacitance to model a load of 32 inverters on each of the 17 outputs
- Simulated a full 16-bit carry propagation with light and heavy output loads
- Compared the arrival time of every output to find the one that limits the adder

**Main result.** For the transition 0xFFFF + 0x0000 to 0xFFFF + 0x0001:

| Output | Load | Delay | 333 ps requirement (3 GHz) | 200 ps stretch target (5 GHz) |
|---|---|---|---|---|
| Cout | 11.22 fF | 198.2 ps | Met | Met |
| S15, latest sum bit | 11.22 fF | About 208 ps, read from the waveform | Met | Missed by about 8 ps |

The work is schematic-level at the TT corner, with no layout or power measurement; the project README traces the delay to the carry crossing between blocks.

## Project Screenshots

![Family of DC voltage transfer curves for PMOS fin counts of 1 through 6](Project_01/images/dc-analysis/DC_Simulation.png)

*Parametric DC sweep of the inverter voltage transfer characteristic. Each curve is one PMOS fin count from 1 to 6 with the NMOS fixed at 3 fins; the switching threshold moves to a higher input voltage as PMOS fins are added.*

![Output rise and fall time versus NMOS/PMOS fin split, crossing at 3 NMOS and 4 PMOS fins](Project_01/images/transient-analysis/rise_fall_time_vs_fin_split.png)

*Measured 10% to 90% output rise and fall times for the six fin splits that sum to seven fins. The curves cross at 3 NMOS and 4 PMOS fins, the most symmetric configuration.*

![Seven-stage ring oscillator schematic built from the inverter symbol](Project_01/images/ring-oscillator/Schematic.png)

*Seven-stage ring oscillator assembled from the inverter symbol, with the output of the last stage fed back to the first. The first transient run held at 0.7 V; startup investigation is ongoing.*

![Inverter rise and fall time versus PMOS width, converging at 3838 nm](Project_02/diagrams/rise_fall_time_vs_pmos_width.svg)

*Project 02: measured 10% to 90% rise and fall times of the SkyWater 130 nm inverter as the PMOS is widened against a fixed 500 nm NMOS. The two meet close to 3838 nm.*

![Final DRC-clean inverter layout with VDD and GND rails and a tapped N-well](Project_02/images/physical-verification/inverter_layout_final.png)

*Project 02: final inverter layout in SkyWater 130 nm after six design rule checking runs.*

![Corrected transmission-gate flip-flop schematic with master and slave latches](Project_03/images/tgff-design/tgff_schematic_corrected.png)

*Project 03: corrected transmission-gate flip-flop schematic in ASAP7, built from inverter, tri-state inverter, and transmission gate cells.*

![Internal gated clock with one pulse for each change of the data input](Project_03/images/clock-gated-design/tgff_cg_transient_clk_g.png)

*Project 03: internal gated clock of the clock-gated flip-flop. Only four of eight external clock pulses reach the storage element, one per data change.*

![Top-level schematic of the 16-bit adder with four 4-bit carry-lookahead blocks](Project_04/images/cla16/cla16_schematic.png)

*Project 04: 16-bit adder schematic in ASAP7. Four identical 4-bit carry-lookahead blocks are connected through their carries, from right to left.*

![Arrival time of each adder output at two output loads](Project_04/diagrams/output_arrival_times.svg)

*Project 04: arrival time of every adder output during a full carry propagation. The delay grows in steps as the carry crosses each block.*
