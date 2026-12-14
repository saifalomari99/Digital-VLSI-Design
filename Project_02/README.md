# CMOS Standard Cell Design, Sizing, and Layout in SkyWater 130 nm

Transistor-level design of a small static CMOS cell set in the SkyWater 130 nm process at 1.8 V. An inverter is sized by simulation for equal output rise and fall times, its dimensions are used to derive the NAND2 and NOR2 transistor widths, and those cells are reused to build AND2, XOR2, and a 2:1 multiplexer. The inverter is then taken through physical layout and design rule checking.

## Contents

1. [Project Overview](#1-project-overview)
2. [Design Environment](#2-design-environment)
3. [Technical Background](#3-technical-background)
4. [Design Methodology](#4-design-methodology)
5. [Inverter Characterization and Sizing](#5-inverter-characterization-and-sizing)
6. [Logic Gate Sizing](#6-logic-gate-sizing)
7. [Logic Gate Implementation and Verification](#7-logic-gate-implementation-and-verification)
8. [2:1 Multiplexer](#8-21-multiplexer)
9. [Physical Layout and Verification](#9-physical-layout-and-verification)
10. [Design Trade-offs](#10-design-trade-offs)
11. [Key Results](#11-key-results)
12. [Engineering Insights](#12-engineering-insights)
13. [Project Status](#13-project-status)
14. [Repository Structure and Reproducibility](#14-repository-structure-and-reproducibility)
15. [Conclusion](#15-conclusion)

---

## 1. Project Overview

This project investigates how a reference inverter can anchor the sizing of a static CMOS cell set, and what it takes to carry one of those cells from schematic to a layout that passes design rule checks. Four questions drive the work:

| # | Investigation | Question answered |
|---|---|---|
| 1 | Inverter sizing | Which PMOS width gives equal rise and fall times against a 500 nm NMOS? |
| 2 | Logic gate sizing | How wide must series-connected transistors be to match the reference inverter? |
| 3 | Functional verification | Do the gates and the multiplexer built from them produce the correct output for every input combination? |
| 4 | Physical verification | Does the inverter layout satisfy the process design rules, and does it match its schematic? |

### Key features

- Characterization of inverter rise and fall time at seven PMOS widths from 1500 nm to 4000 nm
- Interpolation of the balance point, confirmed by a follow-up simulation to a 0.10 ps residual mismatch
- Equal-resistance sizing of NAND2 and NOR2 from the reference inverter
- Hierarchical reuse: AND2, XOR2, and MUX2 are built only from the NAND2 and inverter cells
- Exhaustive transient verification: 4 of 4 input combinations for each two-input gate and 8 of 8 for the multiplexer
- Inverter layout iterated through six DRC runs to zero violations across 279 rule checks

### Cell hierarchy

```mermaid
flowchart LR
    INV["Inverter<br/>2 transistors"]
    NAND["NAND2<br/>4 transistors"]
    NOR["NOR2<br/>4 transistors"]
    AND["AND2<br/>6 transistors"]
    XOR["XOR2<br/>16 transistors"]
    MUX["MUX2<br/>14 transistors"]
    INV -. "sets reference widths" .-> NAND
    INV -. "sets reference widths" .-> NOR
    NAND -- "x1" --> AND
    INV -- "x1" --> AND
    NAND -- "x4" --> XOR
    NAND -- "x3" --> MUX
    INV -- "x1" --> MUX
```

*Solid arrows are cell instances; dashed arrows show where the reference inverter determines transistor widths.*

---

## 2. Design Environment

| Parameter | Value |
|---|---|
| Technology | SkyWater 130 nm (SKY130) planar CMOS |
| Device library | `sky130_fd_pr_main` |
| NMOS device | `nfet_01v8` (1.8 V) |
| PMOS device | `pfet_01v8` (1.8 V) |
| Channel length | 150 nm |
| Supply voltage | 1.8 V |
| Schematic and layout editor | Cadence Virtuoso (ICADVM20.1) |
| Simulation environment | Cadence ADE Explorer |
| Circuit simulator | Spectre APS |
| Waveform measurement | Cadence ViVA and the Virtuoso Calculator |
| Physical verification | Cadence PVS 21.10, DRC and LVS |

### Simulation conditions

| Parameter | Inverter testbench | NAND2, NOR2, AND2, XOR2 testbenches | MUX2 testbench |
|---|---|---|---|
| Analysis | Transient | Transient | Transient |
| Input swing | 0 V to 1.8 V pulse | 0 V to 1.8 V pulses | 0 V to 1.8 V pulses |
| Source rise time | 100 ps | 10 ps | 10 ps |
| Displayed window | 2 ns or 5 ns | 4 ns | 8 ns |
| Time per input state | About 1 ns | 1 ns | 1 ns |
| Explicit output load | None | None | None |

The testbenches contain no load capacitor. Each output drives only the parasitic capacitance of its own transistors, which matters when interpreting the timing results in [Section 5](#5-inverter-characterization-and-sizing). Process corner and temperature settings were not recorded, so none are stated here.

---

## 3. Technical Background

### Complementary pull-up and pull-down networks

A static CMOS gate connects its output to VDD through a PMOS network or to ground through an NMOS network. The two networks are logical duals, so for every stable input exactly one conducts. This gives full rail-to-rail output levels with no static current path other than leakage.

### Transition time and effective resistance

![Switch-level RC model showing the PMOS resistance charging the output capacitance on a rising output and the NMOS resistance discharging it on a falling output](diagrams/inverter_rc_model.svg)

*Conceptual illustration. The conducting transistor is approximated by a resistor and the output node by a single capacitor.*

For a resistor $R$ charging or discharging a capacitor $C_{out}$, the time between the 10% and 90% levels is

$$
t_{10-90} = \ln(9)\ R\ C_{out} \approx 2.2\ R\ C_{out}
$$

The effective resistance of a transistor with width $W$ and length $L$ is approximately

$$
R_n \propto \frac{L}{\mu_n W_n}, \qquad R_p \propto \frac{L}{\mu_p W_p}
$$

where

- $R_n$, $R_p$ = effective on-resistance of the NMOS and PMOS
- $W_n$, $W_p$ = transistor widths
- $\mu_n$, $\mu_p$ = electron and hole mobility, with $\mu_p < \mu_n$
- $C_{out}$ = total capacitance at the output node

Because holes are less mobile than electrons, the PMOS must be wider than the NMOS to deliver the same drive. The model is first-order: it ignores input slope, velocity saturation, and the voltage dependence of both $R$ and $C$. It is used here to choose starting dimensions and explain trends, not to predict picosecond values.

### Series stacks

Two identical transistors in series present twice the resistance of one. Widening both by a factor $k$ divides each resistance by $k$, so matching the reference requires

$$
R_{stack} = \frac{R_{ref}}{k} + \frac{R_{ref}}{k} = R_{ref} \quad \Rightarrow \quad k = 2
$$

where $R_{ref}$ is the resistance of the single reference transistor. The same rule generalizes to $k = N$ for a stack of $N$ devices.

---

## 4. Design Methodology

```mermaid
flowchart TD
    A["Fix Wn = 500 nm, L = 150 nm"] --> B["Simulate inverter at a trial Wp"]
    B --> C["Measure 10% to 90% rise and fall times"]
    C --> D{"Has rise minus fall changed sign?"}
    D -- "No" --> E["Increase Wp by 500 nm"]
    E --> B
    D -- "Yes" --> F["Interpolate the zero crossing"]
    F --> G["Confirm by simulation: Wp = 3838 nm"]
    G --> H["Derive NAND2 and NOR2 widths from series-stack resistance"]
    H --> I["Build AND2, XOR2, and MUX2 from NAND2 and inverter"]
    I --> J["Verify every input combination in transient simulation"]
    G --> K["Draw inverter layout"]
    K --> L["Iterate DRC to zero violations"]
    L --> M["Run LVS against the schematic"]
```

1. **Reference first.** The inverter is the simplest cell with one pull-up and one pull-down device, so its width ratio can be found by a one-dimensional sweep.
2. **Sweep, then interpolate.** The PMOS width was stepped by 500 nm until the rise/fall difference changed sign. Interpolating between the last two points avoided a fine sweep.
3. **Scale by topology.** Series devices are widened and parallel devices stay at the reference width, since in the worst case only one parallel device conducts.
4. **Reuse cells.** Composite functions are built from the symbols of existing cells, so a correction to the NAND2 or inverter propagates to every cell that uses it.
5. **Verify exhaustively.** With two or three inputs, all 4 or 8 combinations fit in a single short transient run.

---

## 5. Inverter Characterization and Sizing

### Cell and testbench

| Initial inverter schematic | Testbench |
|---|---|
| ![Inverter schematic with a 1 um PMOS pull-up and a 500 nm NMOS pull-down](images/inverter-sizing/inverter_schematic_initial.png) | ![Inverter testbench with a 1.8 V supply, a pulse source with 100 ps rise time, and an unloaded output net](images/inverter-sizing/inverter_testbench.png) |

*Left: the starting point, Wn = 500 nm and Wp = 1000 nm. The PMOS bulk ties to VDD and the NMOS bulk to GND. Right: a 1.8 V supply and a pulse source (100 ps rise time) drive the inverter symbol. `Output_w` has no load attached.*

![Transient response of the initial inverter with a 1000 nm PMOS over 2 ns](images/inverter-sizing/inverter_transient_wp_1000nm.png)

*Functional check at Wp = 1000 nm. The output inverts the input with full swing. The small excursions above 1.8 V and below 0 V occur while the input is ramping, as the gate-to-drain capacitance couples the input edge onto the output. No rise or fall time was recorded at this width.*

### Measurement method

Rise and fall times are taken between the 10% and 90% levels of the supply, 0.18 V and 1.62 V. On a rising output edge and a falling output edge respectively:

$$
t_r = t\ (V_{out} = 1.62\ \text{V}) - t\ (V_{out} = 0.18\ \text{V})
$$

$$
t_f = t\ (V_{out} = 0.18\ \text{V}) - t\ (V_{out} = 1.62\ \text{V})
$$

The crossing times were extracted with the Virtuoso Calculator, for example:

```text
cross(VT("/Output_w") 1.62 1 "falling" nil nil)
cross(VT("/Output_w") 0.18 1 "falling" nil nil)
```

For the first four widths the individual crossings were recorded and subtracted:

| Wp (nm) | Falling, 1.62 V (ps) | Falling, 0.18 V (ps) | Rising, 0.18 V (ns) | Rising, 1.62 V (ns) |
|---|---|---|---|---|
| 1500 | 61.35 | 80.82 | 1.158 | 1.184 |
| 2000 | 63.63 | 84.65 | 1.157 | 1.183 |
| 2500 | 65.71 | 87.63 | 1.155 | 1.182 |
| 3000 | 67.33 | 90.66 | 1.155 | 1.181 |

> **Note on resolution.** Four significant digits resolve the falling crossings, near 60 to 90 ps, to 0.01 ps. The rising crossings sit beyond 1 ns, so the same four digits resolve only 1 ps. The first four rise times therefore carry an uncertainty of about 1 ps, and the apparent 27 ps peak at 2500 nm is within that rounding. Rise and fall times from 3500 nm onward were recorded directly to 0.01 ps.

### Measured results

NMOS width fixed at 500 nm, channel length 150 nm, VDD = 1.8 V.

| Wp (nm) | Wp/Wn | Fall time (ps) | Rise time (ps) | Rise minus fall (ps) |
|---|---|---|---|---|
| 1500 | 3 | 19.47 | 26.00 | 6.53 |
| 2000 | 4 | 21.02 | 26.00 | 4.98 |
| 2500 | 5 | 21.92 | 27.00 | 5.08 |
| 3000 | 6 | 23.33 | 26.00 | 2.67 |
| 3500 | 7 | 24.47 | 25.64 | 1.17 |
| **3838** | **7.676** | **25.38** | **25.48** | **0.10** |
| 4000 | 8 | 25.79 | 25.23 | -0.56 |

![Rise and fall time versus PMOS width, and their difference crossing zero between 3500 nm and 4000 nm](diagrams/rise_fall_time_vs_pmos_width.svg)

*Plotted from the table above. The fall time climbs steadily while the rise time stays near 26 ps, and the two meet close to 3838 nm.*

### Finding the balance point

The difference between rise and fall time changes sign between 3500 nm and 4000 nm. Linear interpolation between those two simulated points gives

$$
W_{p,opt} \approx 3500 + 500 \left( \frac{1.17}{1.17 + 0.56} \right) \approx 3838\ \text{nm}
$$

The predicted width was then simulated. Interpolating each measured curve to the same width shows how well the linear estimate holds:

| Quantity at Wp = 3838 nm | Analytical interpolation | Simulation |
|---|---|---|
| Fall time | 25.36 ps | 25.38 ps |
| Rise time | 25.36 ps | 25.48 ps |
| Difference | 0 ps | 0.10 ps |
| Mismatch relative to rise time | 0% | 0.39% |

![Transient response of the balanced inverter at a PMOS width of 3838 nm](images/inverter-sizing/inverter_transient_wp_3838nm.png)

*Transient response at Wp = 3838 nm over 5 ns. Edge symmetry is quantified by the measurements above; at this time scale the waveforms of neighboring widths look nearly identical.*

<details>
<summary>Transient waveforms at the other six PMOS widths</summary>

| | |
|---|---|
| ![Inverter transient at Wp = 1500 nm](images/inverter-sizing/inverter_transient_wp_1500nm.png) | ![Inverter transient at Wp = 2000 nm](images/inverter-sizing/inverter_transient_wp_2000nm.png) |
| Wp = 1500 nm: 26.00 ps rise, 19.47 ps fall | Wp = 2000 nm: 26.00 ps rise, 21.02 ps fall |
| ![Inverter transient at Wp = 2500 nm](images/inverter-sizing/inverter_transient_wp_2500nm.png) | ![Inverter transient at Wp = 3000 nm](images/inverter-sizing/inverter_transient_wp_3000nm.png) |
| Wp = 2500 nm: 27.00 ps rise, 21.92 ps fall | Wp = 3000 nm: 26.00 ps rise, 23.33 ps fall |
| ![Inverter transient at Wp = 3500 nm](images/inverter-sizing/inverter_transient_wp_3500nm.png) | ![Inverter transient at Wp = 4000 nm](images/inverter-sizing/inverter_transient_wp_4000nm.png) |
| Wp = 3500 nm: 25.64 ps rise, 24.47 ps fall | Wp = 4000 nm: 25.23 ps rise, 25.79 ps fall |

</details>

### Why widening the PMOS mainly slows the falling edge

Intuition suggests that a wider PMOS should speed up the rising edge. In this sweep the rise time barely moves, and balance is reached because the **fall** time grows from 19.47 ps to 25.79 ps. The absence of a load capacitor explains this. The output capacitance is self-loading, with a part that scales with each device:

$$
C_{out} \approx c_n W_n + c_p W_p
$$

where $c_n$ and $c_p$ are the parasitic capacitances per unit width. Substituting into the RC expressions:

$$
t_f \propto R_n \left( c_n W_n + c_p W_p \right), \qquad
t_r \propto \frac{c_n W_n + c_p W_p}{W_p} = c_p + \frac{c_n W_n}{W_p}
$$

- The **fall time** rises linearly with $W_p$, since $R_n$ is fixed and only the capacitance grows. The data agree: the endpoints give a slope of about 2.5 ps per µm, and the intermediate points lie close to that line.
- The **rise time** approaches a constant, since added PMOS drive is spent charging the PMOS's own parasitic capacitance.

The 100 ps input ramp also contributes. It is several times longer than the output edge, so both transistors conduct for part of the transition and the opposing device slows the edge.

The resulting ratio of 7.676 is therefore specific to an unloaded inverter with a 100 ps input ramp. With a large external load the capacitance would no longer track $W_p$, the rise time would respond more strongly to PMOS width, and the model predicts balance at a smaller ratio. That case was not simulated.

---

## 6. Logic Gate Sizing

### Derived widths

The balanced inverter sets the target resistance: Wn = 500 nm and Wp = 3838 nm.

![Transistor networks of the reference inverter, NAND2, and NOR2 with target widths and the resulting worst-case resistances](diagrams/series_stack_sizing.svg)

*Conceptual illustration of the sizing rule. NAND2 stacks its NMOS devices, so they double to 1000 nm. NOR2 stacks its PMOS devices, so they double to 7676 nm.*

| Cell | Series network | Wn (nm) | Wp (nm) | Basis |
|---|---|---|---|---|
| Inverter | None | 500 | 3838 | Simulated balance point |
| NAND2 | Pull-down (NMOS) | 1000 | 3838 | NMOS doubled |
| NOR2 | Pull-up (PMOS) | 500 | 7676 | PMOS doubled |
| AND2, NAND2 stage | Pull-down (NMOS) | 1000 | 3838 | NAND2 cell |
| AND2, output stage | None | 500 | 3838 | Reference inverter |
| XOR2, as built | Inside each NAND2 | 1000 | 3838 | Four NAND2 cells |

A static CMOS XOR2 with two series devices in each worst-case path was also estimated, giving starting widths of Wn = 1000 nm and Wp = 7676 nm. The implemented XOR2 uses four NAND2 cells instead, so it keeps the NAND2 widths.

The NAND2 and NOR2 schematics display `w=3.84u` and `w=7.675u`. These are consistent with the calculated 3838 nm and 7676 nm rounded to a 5 nm increment, a change of less than 0.1%.

### Worst-case transitions

Resistance is only part of the picture. The node between two stacked transistors also stores charge, so the slowest transition is the one that moves both the output and that internal node.

| Cell | Worst-case rising output (AB) | Worst-case falling output (AB) |
|---|---|---|
| Inverter | Input 1 → 0 | Input 0 → 1 |
| NAND2 | 11 → 10 | 10 → 11 |
| NOR2 | 10 → 00 | 00 → 10 |
| AND2 | 10 → 11 | 11 → 10 |
| XOR2 | Inputs change from equal to unequal | Inputs change from unequal to equal |

These follow from the transistor ordering in the schematics:

- **NAND2.** Input A drives the NMOS next to the output and B drives the one next to ground. With A held at 1 the internal node stays connected to the output, so switching B forces both nodes to move. The falling edge is generally slower because it discharges through two series devices.
- **NOR2.** Input A drives the PMOS next to VDD and B drives the one next to the output. With B held at 0 the internal node again follows the output, so switching A is the worst case. The rising edge is generally slower because it charges through two series PMOS devices.
- **AND2.** The NAND2 worst cases apply with inverted polarity, and the inverter adds its own transition.
- **XOR2.** The exact worst-case vector depends on the gate-level implementation and was not resolved further.

This is an analytical result. Rise and fall times were measured for the inverter only; the gate simulations in the next section verify logic function.

---

## 7. Logic Gate Implementation and Verification

All two-input gates use the same stimulus: pulses on A and B that step through 11, 10, 01, and 00 at 1 ns per state.

![Ideal timing diagram of inputs A and B and the expected NAND2, NOR2, AND2, and XOR2 outputs](diagrams/two_input_gate_timing.svg)

*Conceptual timing diagram of the stimulus and the expected outputs.*

| Interval (ns) | A | B | NAND2 | NOR2 | AND2 | XOR2 |
|---|---|---|---|---|---|---|
| 0 to 1 | 1 | 1 | 0 | 0 | 1 | 0 |
| 1 to 2 | 1 | 0 | 1 | 0 | 0 | 1 |
| 2 to 3 | 0 | 1 | 1 | 0 | 0 | 1 |
| 3 to 4 | 0 | 0 | 1 | 1 | 0 | 0 |

*Settled output levels from the simulations below. All sixteen entries match the truth tables.*

### NAND2

| Schematic | Testbench |
|---|---|
| ![NAND2 schematic with two parallel 3.84 um PMOS and two series 1 um NMOS transistors](images/logic-gates/nand2_schematic.png) | ![NAND2 testbench with two pulse sources and a 1.8 V supply](images/logic-gates/nand2_testbench.png) |

*Two parallel PMOS devices (3.84 µm) pull the output up when either input is low. Two series NMOS devices (1 µm) pull it down only when both inputs are high.*

| Input A highlighted | Input B highlighted |
|---|---|
| ![NAND2 transient with input A highlighted](images/logic-gates/nand2_transient_input_a.png) | ![NAND2 transient with input B highlighted](images/logic-gates/nand2_transient_input_b.png) |

*The simulated stimulus. A is high for the first 2 ns; B alternates every 1 ns.*

![NAND2 transient with the output highlighted, low only during the first nanosecond](images/logic-gates/nand2_transient_output.png)

*The output is low only while A = B = 1. Brief spikes, the largest reaching about 2.4 V at the start of the run, coincide with the 10 ps input edges and decay to the rail.*

### NOR2

| Schematic | Testbench |
|---|---|
| ![NOR2 schematic with two series 7.675 um PMOS and two parallel 500 nm NMOS transistors](images/logic-gates/nor2_schematic.png) | ![NOR2 testbench with two pulse sources and a 1.8 V supply](images/logic-gates/nor2_testbench.png) |

*The dual of the NAND2: two series PMOS devices (7.675 µm) and two parallel NMOS devices (500 nm).*

![NOR2 transient with the output highlighted, high only during the last nanosecond](images/logic-gates/nor2_transient_output.png)

*The output is high only while A = B = 0. The pulse of about 0.7 V just after 1 ns occurs when B falls while A is still high. It is consistent with charge sharing: B turns on the lower PMOS and connects the internal node, which can still hold charge, to the output until the single conducting 500 nm NMOS drains it. The settled level remains a valid logic 0.*

### AND2

| Schematic | Testbench |
|---|---|
| ![AND2 schematic built from the NAND2 and inverter symbols](images/logic-gates/and2_schematic.png) | ![AND2 testbench with two pulse sources and a 1.8 V supply](images/logic-gates/and2_testbench.png) |

*Single-stage static CMOS gates are inherently inverting, so a non-inverting AND needs a second stage. The inverter also isolates the NAND2 output from whatever the cell drives.*

![AND2 transient with the output highlighted, high only during the first nanosecond](images/logic-gates/and2_transient_output.png)

*The output is high only while A = B = 1. The disturbances at 2 ns and 3 ns are much smaller than in the NAND2 result because the inverter stage restores the level.*

### XOR2

![XOR2 schematic built from four NAND2 instances](images/logic-gates/xor2_schematic.png)

*Four NAND2 instances, 16 transistors in total. Instance I0 forms an intermediate term shared by I1 and I2, and I3 combines them.*

With $N_0 = \overline{A \cdot B}$ from instance I0, the output is

$$
Y = \overline{\overline{A \cdot N_0} \cdot \overline{B \cdot N_0}} = A \cdot N_0 + B \cdot N_0 = A\overline{B} + \overline{A}B = A \oplus B
$$

| Testbench | Output transient |
|---|---|
| ![XOR2 testbench with two pulse sources and a 1.8 V supply](images/logic-gates/xor2_testbench.png) | ![XOR2 transient with the output highlighted, high from 1 ns to 3 ns with a pulse near the start](images/logic-gates/xor2_transient_output.png) |

*The output is high from 1 ns to 3 ns, when the inputs differ.*

The output also shows a pulse of about 1.5 V within the first 0.2 ns, when A and B rise together from 0 to 1. The ideal output is 0 in both states. The behavior matches a hazard created by unequal path depth: I1 and I2 see the new inputs while $N_0$ is still high from the old state, so they switch low and briefly drive the output high. Once $N_0$ falls, I1 and I2 return high and the output settles to 0.

---

## 8. 2:1 Multiplexer

### Architecture

The multiplexer passes IN0 when SEL = 0 and IN1 when SEL = 1. Writing the inputs as $D_0$ and $D_1$ and the select as $S$:

$$
Y = D_0 \overline{S} + D_1 S = \overline{\overline{D_0 \cdot \overline{S}} \cdot \overline{D_1 \cdot S}}
$$

De Morgan's theorem turns the AND-OR form into NAND gates only, which suits an inverting logic family. The result needs three NAND2 cells and one inverter, 14 transistors in total.

| Schematic | Testbench |
|---|---|
| ![MUX2 schematic with three NAND2 instances and one inverter generating the complement of SEL](images/multiplexer/mux2_schematic.png) | ![MUX2 testbench with three pulse sources and a 1.8 V supply](images/multiplexer/mux2_testbench.png) |

*Left: I3 generates the complement of SEL, I0 gates IN0, I1 gates IN1, and I2 merges the two paths. Right: three pulse sources exercise all eight input combinations.*

### Verification

![Ideal timing diagram of IN0, IN1, SEL, and the expected multiplexer output](diagrams/mux2_timing.svg)

*Conceptual timing diagram of the stimulus and the expected output.*

| IN0 highlighted | IN1 highlighted |
|---|---|
| ![MUX2 transient with IN0 highlighted](images/multiplexer/mux2_transient_in0.png) | ![MUX2 transient with IN1 highlighted](images/multiplexer/mux2_transient_in1.png) |
| **SEL highlighted** | **Output highlighted** |
| ![MUX2 transient with SEL highlighted](images/multiplexer/mux2_transient_sel.png) | ![MUX2 transient with the output highlighted](images/multiplexer/mux2_transient_output.png) |

*One 8 ns simulation viewed with each signal highlighted in turn.*

| Interval (ns) | IN0 | IN1 | SEL | Selected input | Simulated output |
|---|---|---|---|---|---|
| 0 to 1 | 1 | 1 | 1 | IN1 | 1 |
| 1 to 2 | 1 | 1 | 0 | IN0 | 1 |
| 2 to 3 | 1 | 0 | 1 | IN1 | 0 |
| 3 to 4 | 1 | 0 | 0 | IN0 | 1 |
| 4 to 5 | 0 | 1 | 1 | IN1 | 1 |
| 5 to 6 | 0 | 1 | 0 | IN0 | 0 |
| 6 to 7 | 0 | 0 | 1 | IN1 | 0 |
| 7 to 8 | 0 | 0 | 0 | IN0 | 0 |

All eight settled output levels match the expected function.

### Output dip during select transitions

At 1 ns the output should stay high, because both data inputs are 1 and only SEL changes. The simulation instead shows a dip to about 1.05 V before the output recovers.

![Illustration of the static-1 hazard: the IN1 path releases the output before the IN0 path takes over](diagrams/mux2_static_hazard.svg)

*Conceptual illustration of the mechanism, not simulator output.*

This is the signature of a static-1 hazard. SEL reaches I1 directly but reaches I0 only after the inverter, so for roughly one inverter delay neither path holds the output high. In this run the interval is too short for the output to reach 0 V. A second dip, to about 1.5 V just after 4 ns, occurs when all three inputs switch at once.

The hazard does not affect settled logic values, but it matters if the output drives an edge-sensitive node such as a clock. The standard remedy is the redundant consensus term $D_0 D_1$, which holds the output while SEL changes at the cost of extra gates. It was not implemented here.

---

## 9. Physical Layout and Verification

### Layout structure

| Final inverter schematic | Initial layout |
|---|---|
| ![Final inverter schematic with a 3.84 um PMOS and a 500 nm NMOS](images/inverter-sizing/inverter_schematic_final.png) | ![Initial inverter layout before design rule checking, metal 1 and local interconnect layers visible](images/physical-verification/inverter_layout_initial.png) |

*Left: the schematic with Wp at the balanced value. Right: the first layout, showing only the metal 1 and local interconnect layers.*

Horizontal metal 1 rails carry VDD at the top and GND at the bottom, with the PMOS above and to the left of the NMOS. The PMOS is drawn with two gate fingers: its contacts run source, drain, source, so both fingers share a single drain strip. Sharing the drain keeps the switching junction small for a device this wide. Metal 1 joins the two gates to form IN and the two drains to form OUT.

### Design rule checking

DRC compares the drawn shapes with the dimensions and spacings that the process can manufacture. Each run evaluated 279 rules.

```mermaid
flowchart LR
    R1["Run 1<br/>2 violations<br/>m1.1, nwell.4"] --> R2["Run 2<br/>1 violation<br/>nwell.4"]
    R2 -- "add N-well tap" --> R3["Run 3<br/>2 violations<br/>m1.6, nwell.1"]
    R3 -- "extend N-well" --> R4["Run 4<br/>5 violations<br/>m1.6, nwell.1 x4"]
    R4 -- "use one N-well" --> R5["Run 5<br/>1 violation<br/>m1.6"]
    R5 -- "connect tap to VDD" --> R6["Run 6<br/>0 violations"]
```

| Rule | Requirement | Cause in this layout | Resolution |
|---|---|---|---|
| `m1.1` | Minimum metal 1 width | Reported once in the first run; the narrow stub on the OUT strap is the likely source | Cleared by the second run, where a wider pin shape replaces the stub |
| `nwell.4` | Every N-well contains a metal-contacted tap | The PMOS well had no recognized metal-contacted tap | N-well tap added beside the PMOS |
| `nwell.1` | N-well width of at least 0.840 µm | The well drawn around the new tap was too narrow | Tap and PMOS covered by a single 2.84 µm by 2.645 µm N-well rectangle |
| `m1.6` | Metal 1 area of at least 0.083 µm² | The metal over the tap was an isolated square below the minimum area | Metal extended up to the VDD rail, which also biases the well |

| Missing well tap (`nwell.4`) | Narrow N-well (`nwell.1`) |
|---|---|
| ![Layout with the untapped N-well outlined by the DRC marker](images/physical-verification/drc_nwell_tap_violation_layout.png) | ![Layout with purple DRC markers on the edges of the narrow N-well extension](images/physical-verification/drc_nwell_width_violation_layout.png) |
| **Small metal 1 area (`m1.6`)** | **Final layout, DRC clean** |
| ![Layout with the isolated metal 1 square over the tap highlighted](images/physical-verification/drc_metal1_area_violation_layout.png) | ![Final inverter layout with a single N-well and the tap strapped to VDD](images/physical-verification/inverter_layout_final.png) |

*DRC markers on successive revisions: the untapped well (cyan outline), the narrow well extension (purple edges), and the undersized metal square (cyan box). In the final layout the tap, shown in yellow, connects to the VDD rail.*

| First run | Final run |
|---|---|
| ![DRC results of the first run listing m1.1 and nwell.4](images/physical-verification/drc_run_1_results.png) | ![DRC results of the final run reporting 0 results in 0 of 279 checks](images/physical-verification/drc_run_6_results_clean.png) |

*PVS results viewer at the start and end of the sequence.*

<details>
<summary>DRC results for runs 2 to 5</summary>

| | |
|---|---|
| ![DRC run 2 results listing one nwell.4 violation](images/physical-verification/drc_run_2_results.png) | ![DRC run 3 results listing m1.6 and nwell.1 violations](images/physical-verification/drc_run_3_results.png) |
| Run 2: `nwell.4` remains | Run 3: tap added, `m1.6` and `nwell.1` appear |
| ![DRC run 4 results listing one m1.6 and four nwell.1 violations](images/physical-verification/drc_run_4_results.png) | ![DRC run 5 results listing one m1.6 violation](images/physical-verification/drc_run_5_results.png) |
| Run 4: four `nwell.1` edges on the extended well | Run 5: single N-well, only `m1.6` remains |

</details>

| DRC metric | Final result |
|---|---|
| Total rule checks | 279 |
| Total violations | 0 |
| Rules with violations | 0 |
| Status | Pass |

The sequence shows why DRC is iterative. Adding the tap resolved one violation and introduced two others, because the new geometry had to satisfy well-width and metal-area rules of its own.

### Layout versus schematic

LVS extracts a transistor netlist from the layout and compares it with the schematic netlist. DRC shows that the drawn geometry is manufacturable; LVS shows that it is the intended circuit.

![LVS comparison report listing three layout devices and zero schematic devices](images/physical-verification/lvs_comparison_report.png)

*The PVS comparison statistics for the inverter.*

| Device | Layout count | Schematic count | Unmatched, layout : schematic |
|---|---|---|---|
| `PFET_01V8` | 2 | 0 | 2 : 0 |
| `NFET_01V8` | 1 | 0 | 1 : 0 |
| Total | 3 | 0 | 3 : 0 |

**LVS did not pass.** Extraction found the expected layout devices, with the two-finger PMOS counted as two transistors. The schematic side contributed no devices, so there was nothing to compare against. The tool also reported extra pins on the top cell. The zero count points to schematic netlisting as the blocking issue: either a device view was not netlisted correctly, or the transistor instances lack the required CDL netlisting information. The root cause was not confirmed, and layout-to-schematic equivalence remains unverified.

### Multiplexer layout

No layout, DRC, or LVS result exists for the multiplexer. The intended cell template was:

| Parameter | Target |
|---|---|
| Metal 1 power rail width | 0.4 µm |
| Cell pitch, VDD rail center to GND rail center | 4.14 µm |
| Cell contents | Three NAND2 cells and one inverter |
| Body connections | Well and substrate taps |
| Routing | Local interconnect and metal layers |

A fixed rail width and pitch let neighboring cells abut so that their power rails connect directly.

---

## 10. Design Trade-offs

Total gate width is a useful first-order indicator of both active area and input capacitance. The values below are calculated from the target widths in [Section 6](#6-logic-gate-sizing); they are not layout or simulation measurements.

| Cell | Transistors | Total gate width (nm) | Gate width per input pin (nm) | Relative to inverter input |
|---|---|---|---|---|
| Inverter | 2 | 4338 | 4338 | 1.00 |
| NAND2 | 4 | 9676 | 4838 | 1.12 |
| NOR2 | 4 | 16352 | 8176 | 1.88 |
| AND2 | 6 | 14014 | 4838 | 1.12 |
| XOR2 | 16 | 38704 | 9676 | 2.23 |
| MUX2, data inputs | 14 | 33366 | 4838 | 1.12 |
| MUX2, SEL input | 14 | 33366 | 9176 | 2.12 |

- **Symmetry against area.** Moving from Wp/Wn = 3 to 7.676 cuts the mismatch from 6.53 ps to 0.10 ps, but raises total inverter gate width from 2000 nm to 4338 nm. The rise time changes by only about half a picosecond, within the resolution of the first measurement, while the fall time degrades by 5.91 ps. Balance is gained by slowing the faster edge.
- **NAND against NOR.** At equal worst-case resistance the NOR2 presents about 1.7 times the input gate width of the NAND2, because its stack uses the weaker PMOS devices. This is why NAND-based logic is usually preferred in static CMOS, and it supports building the XOR2 and MUX2 from NAND2 cells.
- **Reuse against transistor count.** A NAND-only XOR2 requires a single verified cell, at the cost of 16 transistors, multiple logic levels, and the output pulse shown in [Section 7](#7-logic-gate-implementation-and-verification).
- **Hazard suppression against area.** The multiplexer dip can be removed with a redundant product term, which adds transistors and input load.

---

## 11. Key Results

| Result | Value | Source |
|---|---|---|
| Balanced inverter dimensions | Wn = 500 nm, Wp = 3838 nm, L = 150 nm | Interpolation, confirmed by simulation |
| Wp/Wn at balance | 7.676 | Interpolation, confirmed by simulation |
| Rise time, 10% to 90% | 25.48 ps | Simulation |
| Fall time, 90% to 10% | 25.38 ps | Simulation |
| Rise/fall difference | 0.10 ps (0.39%) | Simulation |
| NAND2 widths | Wn = 1000 nm, Wp = 3838 nm | Equal-resistance calculation |
| NOR2 widths | Wn = 500 nm, Wp = 7676 nm | Equal-resistance calculation |
| NAND2, NOR2, AND2, XOR2 function | 4 of 4 input combinations correct for each | Simulation |
| MUX2 function | 8 of 8 input combinations correct | Simulation |
| Inverter DRC | 0 violations in 279 checks | Cadence PVS |
| Inverter LVS | Not passed; schematic devices missing from comparison | Cadence PVS |

---

## 12. Engineering Insights

- **A sizing ratio belongs to its test conditions.** The 7.676 ratio reflects self-loading and a slow input edge as well as carrier mobility. It should be re-derived under a representative load before it is used as a library-wide rule.
- **Self-loading limits what width can buy.** Once a transistor mostly drives its own parasitics, widening it adds area and input capacitance with little gain in speed.
- **Correct logic does not mean a clean waveform.** Every truth table passed, yet the XOR2 and MUX2 outputs contain transient errors that a settled-level check would miss.
- **Fast edges couple through the gate.** Output overshoot reaches about 2.4 V on the NAND2 with 10 ps inputs, against about 1.9 V on the inverter with 100 ps inputs. The trend is expected, since the coupled current scales with $C_{gd}\ dV/dt$, and the unloaded outputs exaggerate it.
- **Measurement resolution needs checking.** Any rise-time trend at the smaller widths is hidden by 1 ps rounding, not by circuit behavior.
- **DRC and LVS answer different questions.** A clean DRC establishes manufacturability under the checked rules. It says nothing about whether the circuit is correct.

---

## 13. Project Status

| Item | Status |
|---|---|
| Inverter sizing and timing characterization | Completed |
| NAND2, NOR2, AND2, XOR2 schematics and functional simulation | Completed |
| MUX2 schematic and functional simulation | Completed |
| Inverter layout and DRC | Completed, zero violations |
| Inverter LVS | Run, not passed |
| MUX2 layout | Not completed |
| Rise and fall times of the NAND2, NOR2, AND2, XOR2, and MUX2 | Not recorded |
| Simulation with an output load or extracted parasitics | Not recorded |
| DC transfer characteristics | No results recorded |

The logical next steps are to restore schematic netlisting so that LVS can complete, measure the worst-case transitions of Section 6 to test the sizing estimates, and repeat the inverter sweep with a realistic load.

---

## 14. Repository Structure and Reproducibility

```text
Project_02/
|-- README.md
|-- diagrams/
|   |-- inverter_rc_model.svg
|   |-- mux2_static_hazard.svg
|   |-- mux2_timing.svg
|   |-- rise_fall_time_vs_pmos_width.svg
|   |-- series_stack_sizing.svg
|   `-- two_input_gate_timing.svg
`-- images/
    |-- inverter-sizing/          schematics, testbench, and transient sweep
    |-- logic-gates/              NAND2, NOR2, AND2, and XOR2
    |-- multiplexer/              MUX2 schematic, testbench, and waveforms
    `-- physical-verification/    layout revisions, DRC, and LVS
```

The original Cadence Virtuoso design database is no longer available, so this directory contains no schematic, layout, or netlist source files. It documents the design through captured schematics, waveforms, and verification reports. There are no analysis scripts; the calculations are given in full in the text.

| Analysis | Reproducible from this directory? |
|---|---|
| Balance-point interpolation and mismatch calculation | Yes, from the Section 5 tables |
| Equal-resistance sizing and gate width comparison | Yes, from Sections 6 and 10 |
| Circuit simulations | Only by rebuilding the cells from the documented schematics, dimensions, and stimulus in a SKY130 environment |
| Layout, DRC, and LVS | No; the layout would need to be redrawn |

---

## 15. Conclusion

The inverter was balanced at Wn = 500 nm and Wp = 3838 nm, with a 25.48 ps rise and a 25.38 ps fall. That reference gave the NAND2 and NOR2 dimensions through an equal-resistance argument, and all four logic gates and the 2:1 multiplexer produced the correct settled output for every input combination. The inverter layout reached zero DRC violations after well, tap, and metal corrections.

The main limits are equally clear: the width ratio applies to an unloaded cell, the gate widths are estimates whose timing was not measured, and LVS did not pass, so full physical verification has not been established.

---

[Back to the repository overview](../README.md)
