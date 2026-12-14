# Transmission-Gate Flip-Flop Design with Data-Driven Clock Gating in ASAP7

Transistor-level design, debugging, and characterization of two positive-edge-triggered flip-flops in the ASAP7 7 nm predictive FinFET process at 0.7 V and 5 GHz: a conventional transmission-gate flip-flop (TGFF) and a clock-gated version (TGFF_CG) that compares its input with its stored output and suppresses clock pulses that would not change the state.

Under the tested input pattern the clock-gated design reduced average power from 3.053 µW to 2.326 µW, a 23.8% saving. That saving has a price in timing: a data change that arrives up to 90 ps after the clock edge can still overwrite the stored value, while the conventional design showed no such failure at any tested delay.

<p align="center">
  <img src="diagrams/tgff_cg_architecture.svg"
       alt="Block diagram of TGFF_CG: an XOR2 compares Data_in with Data_out and an AND2 gates the clock of the TGFF"
       width="850">
</p>

<p align="center">
  <em>Figure 1. The clock-gated flip-flop. The XOR2 enables the clock only when the input differs from the stored output.</em>
</p>

## Contents

1. [Project Overview](#1-project-overview)
2. [Tools and Technologies](#2-tools-and-technologies)
3. [Design Methodology](#3-design-methodology)
4. [Transmission-Gate Flip-Flop](#4-transmission-gate-flip-flop)
5. [Clock-Gated Flip-Flop](#5-clock-gated-flip-flop)
6. [Hold-Time Characterization](#6-hold-time-characterization)
7. [Power Analysis](#7-power-analysis)
8. [Engineering Discussion](#8-engineering-discussion)
9. [Results Summary](#9-results-summary)
10. [Key Takeaways](#10-key-takeaways)
11. [Repository Structure and Available Design Files](#11-repository-structure-and-available-design-files)
12. [Conclusion](#12-conclusion)

---

## 1. Project Overview

A flip-flop dissipates clock power on every cycle, even when its data does not change. Clock gating removes that activity, but it inserts logic into the most timing-sensitive path in the circuit. This project builds both sides of that trade-off from individual transistors and measures them under the same conditions.

| # | Investigation | Question answered |
|---|---|---|
| 1 | TGFF design and debug | Does a transmission-gate master-slave structure capture D on the rising edge and hold it between edges? |
| 2 | Clock-gated design | Can comparing D with Q remove the unnecessary internal clock pulses? |
| 3 | Hold-time characterization | How long after the clock edge can a change on D still corrupt the stored value? |
| 4 | Power measurement | Does the saved clock activity outweigh the added logic? |

### Design objectives

- Implement both flip-flops hierarchically from single-fin FinFET cells
- Verify edge-triggered capture, data retention, and complementary outputs in transient simulation
- Locate the hold-time boundary to 1 ps resolution using an explicit pass/fail threshold
- Measure supply and clock source energy separately over ten clock cycles

### Cell hierarchy

```mermaid
flowchart LR
    INV["Inverter<br/>2 transistors"]
    TINV["Tri-state inverter<br/>4 transistors"]
    TG["Transmission gate<br/>2 transistors"]
    NAND["NAND2<br/>4 transistors"]
    XOR["XOR2<br/>16 transistors"]
    AND["AND2<br/>6 transistors"]
    TGFF["TGFF<br/>28 transistors"]
    CG["TGFF_CG<br/>50 transistors"]
    INV -- "x8" --> TGFF
    TINV -- "x2" --> TGFF
    TG -- "x2" --> TGFF
    NAND -- "x4" --> XOR
    NAND -- "x1" --> AND
    INV -- "x1" --> AND
    TGFF -- "x1" --> CG
    XOR -- "x1" --> CG
    AND -- "x1" --> CG
```

*Arrows show cell instances. Transistor counts are derived from the schematics.*

---

## 2. Tools and Technologies

| Parameter | Value |
|---|---|
| Technology | ASAP7 7 nm predictive FinFET process |
| Devices | `nmos_rvt` and `pmos_rvt` (regular threshold voltage) |
| Channel length | 20 nm drawn |
| Fin count | 1 fin for every transistor |
| Schematic editor | Cadence Virtuoso |
| Simulation environment | Cadence ADE Explorer |
| Circuit simulator | HSPICE (`hspiceD` interface) |
| Waveform analysis | Cadence ViVA and the Virtuoso Calculator |

### Common operating conditions

| Parameter | Value |
|---|---|
| Supply voltage | 0.7 V |
| Process corner | TT |
| Temperature | 25 °C |
| Clock period and frequency | 200 ps, 5 GHz |
| Clock high time | 100 ps at full level |
| Clock and data rise/fall times | 10 ps |
| Output load | 1 fF on each of Q and Q_bar |
| Logic threshold for timing decisions | 0.35 V (50% of VDD) |

### Transient analysis setup

| Experiment | Time step | Stop time | Stimulus |
|---|---|---|---|
| TGFF function | 1 ps | 2 ns | D toggles with an 800 ps period, changing while CLK is low |
| TGFF_CG function | 1 ps | 1.6 ns | Same pattern |
| TGFF hold time | 0.5 ps | 600 ps | Single D pulse, delay set by `delta_t` |
| Power, both designs | 1 ps | 2 ns (10 cycles) | Single rising D transition |

The pulse sources hold the full level for the stated high time, and the 10 ps ramps add to it. Measured at 50% of the swing, the 100 ps clock pulse is therefore 110 ps wide and the 50 ps data pulse used for hold testing is 60 ps wide. This matters in [Section 6](#6-hold-time-characterization), where results depend on when the clock falls.

---

## 3. Design Methodology

```mermaid
flowchart TD
    A["Draw leaf cells: inverter, tri-state inverter, transmission gate"] --> B["Assemble TGFF"]
    B --> C["Transient simulation"]
    C --> D{"Q follows D on rising edges?"}
    D -- "No" --> E["Probe internal nodes and trace clock phases"]
    E --> F["Correct TG and feedback clock connections"]
    F --> C
    D -- "Yes" --> G["Build NAND2, XOR2, AND2"]
    G --> H["Assemble and verify TGFF_CG"]
    H --> I["Hold-time sweep: 10 ps steps, then 1 ps steps"]
    H --> J["Energy integration over 10 cycles"]
    I --> K["Compare timing robustness and power"]
    J --> K
```

1. **Leaf cells first.** Each primitive was drawn and given a symbol, so the flip-flops are wired from cells with known pins instead of from bare transistors.
2. **Probe, then fix.** When the first TGFF did not toggle, the internal nodes were labeled and plotted to locate the stage that failed before the schematic was changed.
3. **Reuse the verified core.** TGFF_CG instantiates the corrected TGFF unchanged. Any difference in behavior comes from the gating logic.
4. **Coarse, then fine.** The hold sweep used 10 ps steps to find the interval containing the boundary and 1 ps steps inside it.
5. **Same conditions for both designs.** Supply, corner, temperature, clock, and loads are identical, so the comparison isolates the architecture.

---

## 4. Transmission-Gate Flip-Flop

### Leaf cells

| Inverter | Tri-state inverter | Transmission gate |
|---|---|---|
| ![Inverter schematic with one-fin PMOS and NMOS](images/tgff-design/inverter_schematic.png) | ![Tri-state inverter schematic with two series PMOS and two series NMOS transistors](images/tgff-design/tristate_inverter_schematic.png) | ![Transmission gate schematic with parallel PMOS and NMOS](images/tgff-design/transmission_gate_schematic.png) |
| ![Inverter symbol](images/tgff-design/inverter_symbol.png) | ![Tri-state inverter symbol with EN and EN_bar pins](images/tgff-design/tristate_inverter_symbol.png) | ![Transmission gate symbol with EN and EN_bar pins](images/tgff-design/transmission_gate_symbol.png) |

<p align="center">
  <em>Figure 2. Leaf cell schematics (top) and symbols (bottom). Every device uses nfin = 1 and l = 20 nm.</em>
</p>

| Cell | Structure | Role in the flip-flop |
|---|---|---|
| Inverter | One PMOS pull-up, one NMOS pull-down | Data buffering, latch forward path, clock phase generation |
| Tri-state inverter | Two PMOS and two NMOS in series. The outer pair is driven by EN_bar and EN, the inner pair by IN | Latch feedback that can be disconnected |
| Transmission gate | NMOS and PMOS in parallel with complementary gates | Latch input switch |

The transmission gate needs both device types. An NMOS alone passes a strong 0 but stops near $V_{DD} - V_{tn}$ when passing a 1, and a PMOS alone has the opposite limit. In parallel, at least one of the two conducts well across the full swing, which matters at a 0.7 V supply where a lost threshold would consume much of the noise margin.

The feedback uses a tri-state inverter for a related reason. With a plain inverter in the feedback path, the transmission gate would have to overpower it on every write. Disabling the feedback while the input switch is on removes that contention.

### Master-slave architecture

<p align="center">
  <img src="diagrams/tgff_architecture.svg"
       alt="Gate-level TGFF diagram with master latch I1, I2, I3 and slave latch I4, I5, I9"
       width="850">
</p>

<p align="center">
  <em>Figure 3. Gate-level architecture. Blue elements belong to the master latch and orange elements to the slave latch.</em>
</p>

The flip-flop is two level-sensitive latches in series, clocked on opposite phases. `I10` and `I11` derive C_bar and C from the external clock.

<p align="center">
  <img src="diagrams/tgff_clock_phases.svg"
       alt="Conduction state of the TGFF when the clock is low and when it is high"
       width="850">
</p>

<p align="center">
  <em>Figure 4. Conduction state in each clock phase. The sampled value is the one present when I1 opens at the rising edge.</em>
</p>

| Clock phase | I1 | I3 (master feedback) | I4 | I9 (slave feedback) | Behavior |
|---|---|---|---|---|---|
| CLK = 0 | On | Off | Off | On | Master tracks D, slave holds Q |
| CLK = 1 | Off | On | On | Off | Master holds, slave passes the value to Q |

No direct path from D to Q exists in either phase, and this is what makes the cell edge-triggered. The path from D to Q contains four inverters (`I0`, `I2`, `I5`, `I6`), so Q has the polarity of D. The Q_bar branch takes the output of `I5` through two more inverters. These output inverters keep both 1 fF loads off the slave latch.

### First implementation and debug

<p align="center">
  <img src="images/tgff-design/tgff_schematic_initial.png"
       alt="Initial TGFF schematic in which both transmission gates share the same clock polarity"
       width="850">
</p>

<p align="center">
  <em>Figure 5. Initial TGFF schematic. The EN pins of all four clocked cells share one clock net and the EN_bar pins share the other.</em>
</p>

<p align="center">
  <img src="images/tgff-design/tgff_transient_initial_fault.png"
       alt="Transient response of the initial TGFF with Q fixed at 0 V and Q_bar fixed at 0.7 V"
       width="850">
</p>

<p align="center">
  <em>Figure 6. First transient run. D (red) and CLK (green) toggle, but Q stays at 0 V and Q_bar at 0.7 V for the full 2 ns.</em>
</p>

Plotting the internal nodes showed that the signal was lost at the output of `I4`, the slave input switch:

<p align="center">
  <img src="images/tgff-design/tgff_transient_fault_debug.png"
       alt="Internal node waveforms with the I4 output highlighted, settling near 0.29 V instead of a logic level"
       width="850">
</p>

<p align="center">
  <em>Figure 7. Internal node voltages during debug. The highlighted I4 output settles near 0.29 V during two clock-high phases instead of reaching a valid logic level.</em>
</p>

Tracing the clock nets explains the waveform. In the first schematic all four clocked cells conducted during the same phase:

| Cell | Conducts when, initial | Conducts when, corrected |
|---|---|---|
| I1, master input switch | CLK = 1 | CLK = 0 |
| I3, master feedback | CLK = 1 | CLK = 1 |
| I4, slave input switch | CLK = 1 | CLK = 1 |
| I9, slave feedback | CLK = 1 | CLK = 0 |

While CLK was high, each input switch drove its storage node against an active feedback inverter built from the same one-fin devices. The result was contention, with the `I2` output near 0.53 V and the `I4` output near 0.29 V, neither of them a valid level. While CLK was low, every clocked cell was off, so nothing held the storage nodes. There was also no master-slave separation at all.

The correction swaps the clock phases of `I1` and `I9`:

<p align="center">
  <img src="images/tgff-design/tgff_schematic_corrected.png"
       alt="Corrected TGFF schematic with opposite clock phases on the master and slave switches"
       width="850">
</p>

<p align="center">
  <em>Figure 8. Corrected TGFF schematic, with the internal nodes labeled for probing.</em>
</p>

### Functional verification

| Symbol | Testbench |
|---|---|
| ![TGFF symbol with D, CLK, Q and Q_bar pins](images/tgff-design/tgff_symbol.png) | ![TGFF testbench with a 0.7 V supply, D and CLK pulse sources and two 1 fF load capacitors](images/tgff-design/tgff_testbench.png) |

<p align="center">
  <em>Figure 9. TGFF symbol and testbench. Two pulse sources drive D and CLK, and each output drives 1 fF.</em>
</p>

| Input D | Clock |
|---|---|
| ![TGFF transient with D highlighted](images/tgff-design/tgff_transient_input_d.png) | ![TGFF transient with CLK highlighted](images/tgff-design/tgff_transient_clk.png) |
| **Output Q** | **Output Q_bar** |
| ![TGFF transient with Q highlighted](images/tgff-design/tgff_transient_q.png) | ![TGFF transient with Q_bar highlighted](images/tgff-design/tgff_transient_q_bar.png) |

<p align="center">
  <em>Figure 10. One transient run of the corrected TGFF, with each signal highlighted in turn.</em>
</p>

| Event | D | Expected Q | Observed Q |
|---|---|---|---|
| D rises at 155 ps, CLK low | 0 → 1 | No change until the next rising edge | Stays at 0 V |
| CLK rises at 205 ps | 1 | Captures 1 | Rises to 0.7 V |
| CLK falls at 315 ps, rises at 405 ps | 1 | Holds 1 | Stays at 0.7 V |
| D falls at 565 ps, CLK low | 1 → 0 | No change until the next rising edge | Stays at 0.7 V |
| CLK rises at 605 ps | 0 | Captures 0 | Falls to 0 V |

Q changes only after rising clock edges. It ignores the falling edge and the D transitions between edges, and Q_bar stays complementary apart from the crossover during switching. The excursions of roughly 10 mV just before each output transition are consistent with capacitive coupling through the output inverters.

---

## 5. Clock-Gated Flip-Flop

### Gating principle

If D already equals Q, clocking the flip-flop cannot change its state. An XOR2 detects when they differ, and an AND2 uses that result to pass or block the clock:

$$
CLK_G = CLK \cdot (D \oplus Q)
$$

where

- $CLK$ = external clock
- $D \oplus Q$ = 1 only when the input differs from the stored output
- $CLK_G$ = clock delivered to the internal TGFF

| D | Q | D ⊕ Q | Clock to the TGFF |
|---|---|---|---|
| 0 | 0 | 0 | Blocked, state kept |
| 0 | 1 | 1 | Passed, 0 captured |
| 1 | 0 | 1 | Passed, 1 captured |
| 1 | 1 | 0 | Blocked, state kept |

### Gating cells

| NAND2 | XOR2 | AND2 |
|---|---|---|
| ![NAND2 schematic with two parallel PMOS and two series NMOS transistors](images/clock-gated-design/nand2_schematic.png) | ![XOR2 schematic built from four NAND2 cells](images/clock-gated-design/xor2_schematic.png) | ![AND2 schematic built from a NAND2 and an inverter](images/clock-gated-design/and2_schematic.png) |
| ![NAND2 symbol](images/clock-gated-design/nand2_symbol.png) | ![XOR2 symbol](images/clock-gated-design/xor2_symbol.png) | ![AND2 symbol](images/clock-gated-design/and2_symbol.png) |

<p align="center">
  <em>Figure 11. Gating cell schematics (top) and symbols (bottom).</em>
</p>

- **NAND2** uses two parallel PMOS pull-ups and two series NMOS pull-downs, all with one fin.
- **XOR2** uses four NAND2 cells. With $N = \overline{A B}$, its output is $\overline{\overline{A N} \cdot \overline{B N}} = A \oplus B$.
- **AND2** is a NAND2 followed by an inverter. The inverter restores polarity and drives the clock input of the TGFF.

<p align="center">
  <img src="images/clock-gated-design/tgff_cg_schematic.png"
       alt="TGFF_CG schematic with XOR2, AND2 and TGFF symbols and feedback from Data_out to the XOR2"
       width="850">
</p>

<p align="center">
  <em>Figure 12. TGFF_CG schematic. Data_out returns to the second XOR2 input, so the circuit that gates the clock also depends on the state the clock changes.</em>
</p>

| Property | TGFF | TGFF_CG | Change |
|---|---|---|---|
| Transistors (one fin each) | 28 | 50 | +22 (+79%) |
| Transistor gates on the CLK pin | 2 | 2 | None |
| Transistor gates on the data input pin | 2 | 6 | +4 |
| Logic between CLK and the internal clock buffers | None | NAND2 + inverter | Added clock delay |

*Derived from the schematics. Transistor count is only an indicator of area, since no layout was drawn.*

The CLK pin drives one PMOS and one NMOS gate in both designs: the input of `I10` in the TGFF, and one NAND2 input inside the AND2 in the TGFF_CG. What changes is the activity behind that pin. The internal nets C and C_bar drive ten transistor gates, which toggle on every cycle in the TGFF but only on data changes in the TGFF_CG.

### Functional verification

| Symbol | Testbench |
|---|---|
| ![TGFF_CG symbol with Data_in, CLK, Data_out and Q_bar pins](images/clock-gated-design/tgff_cg_symbol.png) | ![TGFF_CG testbench with a 0.7 V supply, two pulse sources and two 1 fF loads](images/clock-gated-design/tgff_cg_testbench.png) |

<p align="center">
  <em>Figure 13. TGFF_CG symbol and testbench, with the same sources and loads as the TGFF.</em>
</p>

<p align="center">
  <img src="diagrams/tgff_cg_timing.svg"
       alt="Conceptual timing diagram of CLK, Data_in, the XOR output, CLK_G and Data_out"
       width="850">
</p>

<p align="center">
  <em>Figure 14. Expected gating sequence. This is a conceptual illustration; the simulated waveforms follow.</em>
</p>

| Data_in | CLK |
|---|---|
| ![TGFF_CG transient with Data_in highlighted](images/clock-gated-design/tgff_cg_transient_data_in.png) | ![TGFF_CG transient with the external clock highlighted](images/clock-gated-design/tgff_cg_transient_clk.png) |
| **Data_out** | **Q_bar** |
| ![TGFF_CG transient with Data_out highlighted](images/clock-gated-design/tgff_cg_transient_data_out.png) | ![TGFF_CG transient with Q_bar highlighted](images/clock-gated-design/tgff_cg_transient_q_bar.png) |

<p align="center">
  <em>Figure 15. One transient run of TGFF_CG. Data_out follows Data_in on the rising clock edge after each data change.</em>
</p>

<p align="center">
  <img src="images/clock-gated-design/tgff_cg_transient_clk_g.png"
       alt="Internal gated clock with four narrow pulses in 1.6 ns"
       width="850">
</p>

<p align="center">
  <em>Figure 16. Internal gated clock CLK_G. Only four of the eight external clock pulses reach the TGFF, one for each change of Data_in.</em>
</p>

Two features of CLK_G stand out:

- **The gating works.** Each of the four data changes produces one internal pulse. The other four clock pulses, at which Data_in already equals Data_out, are removed.
- **The gated pulse ends itself.** The external clock is 110 ps wide at 50%, but CLK_G is only about 55 to 60 ps wide. Once Data_out reaches the new value the XOR2 output falls and the AND2 closes while CLK is still high. The pulse width is therefore set by the loop delay through the TGFF, XOR2, and AND2, not by the clock source.

The self-timed pulse was wide enough here to complete every capture. It leaves less margin than a full clock phase, and its width should be expected to move with process, voltage, temperature, and output load. CLK_G also overshoots to about 0.77 V and undershoots to about -45 mV at its edges, consistent with capacitive coupling within the gating cells.

### Clock-to-output delay

No delay was recorded with the Calculator, so the values below were read from the plotted waveforms by locating the 0.35 V crossings and scaling them to the known stimulus edges. They are estimates, not simulator measurements.

| Transition | TGFF | TGFF_CG |
|---|---|---|
| CLK rising to Q rising | ≈ 35 ps | ≈ 44 ps |
| CLK rising to Q falling | ≈ 35 ps | ≈ 44 ps |
| Plot resolution | about 1 ps | about 2 to 3 ps |

The gated design is slower by roughly 9 ps. That agrees with the delay of about 9 ps visible between the CLK and CLK_G rising edges in the same plot, which is the AND2.

---

## 6. Hold-Time Characterization

### Test method

Hold time is the interval after the active clock edge during which D must keep its pre-edge value. The test looks for the earliest safe moment to disturb D:

1. Hold D = 0 and Q = 0 until the second rising clock edge, which crosses 50% at 305 ps.
2. Apply a single 0 → 1 → 0 pulse on D whose rising edge crosses 50% at

$$
t_{D} = 305\ \text{ps} + \Delta t
$$

3. Record a failure if Q crosses 0.35 V between the measured edge and the next one. The flip-flop should have stored the old value, 0.
4. Sweep $\Delta t$ from 0 to 100 ps in 10 ps steps, then refine any transition in 1 ps steps.

The testbenches have the same topology as in the functional tests. Only the source delays and widths change, driven by the design variable `delta_t`.

### TGFF

| Δt = 0 ps | Full D sweep overlaid |
|---|---|
| ![TGFF with the D pulse rising together with the clock while Q stays at 0 V](images/hold-time/tgff_post_edge_pulse_0ps.png) | ![TGFF sweep of eleven D pulse positions with Q at 0 V in every run](images/hold-time/tgff_post_edge_pulse_sweep.png) |

<p align="center">
  <em>Figure 17. TGFF post-edge pulse test. Left: D (green) rises at the same time as CLK. Right: all D pulses from 0 to 100 ps. Q stays at 0 V throughout.</em>
</p>

All eleven runs are safe, including the one where D rises exactly with the clock. Because a Q that never moves could also indicate a broken test, two control experiments confirm that the same setup does capture a 1 when it should.

| D pulse before the edge | Captured output |
|---|---|
| ![D pulse rising at 285 ps, 20 ps before the clock edge](images/hold-time/tgff_early_pulse_input_d.png) | ![Q rising after the 305 ps clock edge and falling after the 505 ps edge](images/hold-time/tgff_early_pulse_output_q.png) |

<p align="center">
  <em>Figure 18. First control. With D high 20 ps before the edge, Q captures 1, then returns to 0 at the next rising edge because D is low again.</em>
</p>

<p align="center">
  <img src="images/hold-time/tgff_pulse_ending_at_clock_edge.png"
       alt="D pulse falling exactly at the rising clock edge while Q still goes high"
       width="850">
</p>

<p align="center">
  <em>Figure 19. Second control. D (orange) falls through 50% at 305 ps, exactly at the rising clock edge, and Q still captures 1. The pulse is 40 ps wide at full level, the narrowest of a 40 to 80 ps sweep.</em>
</p>

Together, these runs test both data polarities at zero delay. A 0 is kept when D rises at the edge, and a 1 is kept when D falls at the edge. Within this test the hold requirement is

$$
t_{hold,TGFF} \le 0\ \text{ps}
$$

The exact value was not located, since that would require moving the D transition further ahead of the clock edge. A non-positive hold time is plausible for this structure: a new D value must pass through `I0` and `I1` before it can disturb the master, while the same clock edge is already turning `I1` off.

### TGFF_CG

<p align="center">
  <img src="images/hold-time/tgff_cg_post_edge_pulse_sweep.png"
       alt="TGFF_CG sweep with Q rising in a staggered family of curves"
       width="850">
</p>

<p align="center">
  <em>Figure 20. TGFF_CG coarse sweep. The family of slower rising curves is Data_out: each later D pulse produces a correspondingly later, incorrect capture.</em>
</p>

| Δt = 0 ps: failure | Δt = 50 ps: failure |
|---|---|
| ![TGFF_CG at a delay of 0 ps with Q going high](images/hold-time/tgff_cg_delta_0ps.png) | ![TGFF_CG at a delay of 50 ps with Q going high](images/hold-time/tgff_cg_delta_50ps.png) |
| **Δt = 90 ps: failure** | **Δt = 91 ps: safe** |
| ![TGFF_CG at a delay of 90 ps with Q going high](images/hold-time/tgff_cg_delta_90ps.png) | ![TGFF_CG at a delay of 91 ps with Q staying low](images/hold-time/tgff_cg_delta_91ps.png) |

<p align="center">
  <em>Figure 21. Representative TGFF_CG runs. The highlighted trace is Data_in. In the failing runs, the thin trace that rises after it is Data_out.</em>
</p>

<p align="center">
  <img src="images/hold-time/tgff_cg_delta_100ps.png"
       alt="TGFF_CG at a delay of 100 ps with Q staying low"
       width="850">
</p>

<p align="center">
  <em>Figure 22. Δt = 100 ps, the only safe point of the coarse sweep. Data_out stays at 0 V.</em>
</p>

### Sweep summary

<p align="center">
  <img src="diagrams/hold_sweep_outcome.svg"
       alt="Dot chart of pass and fail outcomes for both designs from 0 to 100 ps"
       width="850">
</p>

<p align="center">
  <em>Figure 23. Coarse-sweep outcomes for both designs, with the boundary found by the 1 ps refinement.</em>
</p>

| Δt (ps) | D rising crossing (ps) | TGFF | TGFF_CG |
|---|---|---|---|
| 0 to 80, in 10 ps steps | 305 to 385 | Safe | Failure |
| 90 | 395 | Safe | Failure |
| 91 | 396 | Not simulated | **Safe** |
| 100 | 405 | Safe | Safe |

The minimum safe delay observed for TGFF_CG is 91 ps. This number describes the specific pulse test above. It is not a library-style hold time, which would be extracted for both data polarities with a delay-degradation criterion.

### Why the boundary sits near the falling clock edge

In the TGFF, the opportunity to change state ends as soon as the master closes after the rising edge. In TGFF_CG the internal clock depends on D. With D = Q the XOR2 output is 0, so CLK_G is low even though CLK is high, and a low CLK_G leaves the master latch **transparent**. If D then changes while CLK is still high, the XOR2 output rises, CLK_G rises late, and the TGFF captures the new value.

The plotted delays support this. The time from the D edge to the resulting Q edge is nearly constant, so D, not CLK, is launching the output:

| Δt (ps) | D edge to Q edge, estimated from the plots |
|---|---|
| 0 | ≈ 52 ps |
| 50 | ≈ 52 ps |
| 90 | ≈ 56 ps |

False captures should then stop when too little of the clock pulse remains to form a usable CLK_G pulse. With the clock falling through 50% at 415 ps, the remaining overlap is

$$
t_{overlap} = 415 - (305 + \Delta t) = 110 - \Delta t
$$

which gives 20 ps at the last failure and 19 ps at the first safe point.

<p align="center">
  <img src="diagrams/hold_boundary_mechanism.svg"
       alt="Overlap of D and CLK at delays of 90 and 91 ps"
       width="850">
</p>

<p align="center">
  <em>Figure 24. Overlap between D and the remaining clock pulse on either side of the boundary.</em>
</p>

If this explanation is right, the boundary is tied to the clock high time instead of a fixed gate delay, and a slower clock with the same duty cycle would have a longer vulnerable window. CLK_G was saved in these runs but is not displayed in the captured plots, so the mechanism is inferred from the schematic and the D-to-Q timing.

---

## 7. Power Analysis

### Measurement setup

| TGFF | TGFF_CG |
|---|---|
| ![TGFF power testbench with an inverter driving the clock input](images/power-analysis/tgff_power_testbench.png) | ![TGFF_CG power testbench with an inverter driving the clock input](images/power-analysis/tgff_cg_power_testbench.png) |

<p align="center">
  <em>Figure 25. Power testbenches. An inverter buffers the clock source and shares the 0.7 V supply with the flip-flop.</em>
</p>

Placing an inverter between the ideal source and the clock pin gives the flip-flop a realistic clock edge. It also determines what each measurement contains:

| Measured quantity | Includes |
|---|---|
| VDD source power | The flip-flop **and** the clock driver inverter, including the charge that inverter delivers to the CLK pin |
| CLK source power | Only the input of the driver inverter, including coupling through it |

| Signal | TGFF | TGFF_CG |
|---|---|---|
| CLK | ![TGFF power run with the clock highlighted](images/power-analysis/tgff_power_clk.png) | ![TGFF_CG power run with the clock highlighted](images/power-analysis/tgff_cg_power_clk.png) |
| D | ![TGFF power run with D highlighted](images/power-analysis/tgff_power_input_d.png) | ![TGFF_CG power run with D highlighted](images/power-analysis/tgff_cg_power_input_d.png) |
| Q | ![TGFF power run with Q highlighted](images/power-analysis/tgff_power_output_q.png) | ![TGFF_CG power run with Q highlighted](images/power-analysis/tgff_cg_power_output_q.png) |

<p align="center">
  <em>Figure 26. Power measurement waveforms. D crosses 50% at 705 ps, about 14 ps before the clock at the flip-flop pin, and both designs capture it on that edge. The plots are zoomed into part of the 2 ns window.</em>
</p>

The activity strip above each plot shows that Q starts high and falls early in the window in both runs. The ten-cycle window therefore contains that initialization transition as well as the intended D-driven one. It affects both designs, so the comparison remains like for like, but neither absolute number represents exactly one output transition.

### Energy extraction

Average power is the integral of the instantaneous source power divided by the measurement window:

$$
P_{avg} = \frac{1}{10T} \int_{0}^{10T} \left| V(t)\ I(t) \right| dt = \frac{E}{2\ \text{ns}}
$$

where

- $T$ = 200 ps, the clock period, so $10T$ = 2 ns
- $V(t)$, $I(t)$ = voltage and current of the source being measured
- $E$ = the energy value returned by the Calculator `integ` function

| Source | TGFF | TGFF_CG |
|---|---|---|
| VDD | ![Calculator result of 5.538E-15 for the TGFF supply](images/power-analysis/tgff_vdd_energy_integral.png) | ![Calculator result of 4.104E-15 for the TGFF_CG supply](images/power-analysis/tgff_cg_vdd_energy_integral.png) |
| CLK | ![Calculator result of 567.0E-18 for the TGFF clock source](images/power-analysis/tgff_clk_energy_integral.png) | ![Calculator result of 548.7E-18 for the TGFF_CG clock source](images/power-analysis/tgff_cg_clk_energy_integral.png) |

<p align="center">
  <em>Figure 27. Integrated energies in joules. The supply is source V2 in the TGFF testbench and V0 in the TGFF_CG testbench; the clock source is V1 and V2 respectively.</em>
</p>

The absolute value also counts charge returned to a source as positive. The method is the same for both designs, but the results are an upper bound on the net energy delivered. The effect matters most for the CLK source, which both charges and discharges a capacitive input.

### Results

For the TGFF supply:

$$
P_{VDD} = \frac{5.538 \times 10^{-15}\ \text{J}}{2 \times 10^{-9}\ \text{s}} = 2.769\ \mu\text{W}
$$

The other three values follow the same way.

| Quantity | TGFF | TGFF_CG | Change |
|---|---|---|---|
| VDD energy, 10 cycles | 5.538 fJ | 4.104 fJ | -1.434 fJ |
| CLK energy, 10 cycles | 0.5670 fJ | 0.5487 fJ | -0.0183 fJ |
| VDD power | 2.76900 µW | 2.05200 µW | -25.89% |
| CLK power | 0.28350 µW | 0.27435 µW | -3.23% |
| **Total power** | **3.05250 µW** | **2.32635 µW** | **-23.79%** |
| Average energy per cycle | 0.611 fJ | 0.465 fJ | -23.79% |

<p align="center">
  <img src="diagrams/power_comparison.svg"
       alt="Stacked bar chart of VDD and CLK source power for both designs"
       width="850">
</p>

<p align="center">
  <em>Figure 28. Average power by source, plotted from the table above.</em>
</p>

The total saving is

$$
\frac{3.05250 - 2.32635}{3.05250} \times 100 = 23.79\ \text{percent}
$$

Two observations follow:

- **The saving comes from the supply.** VDD accounts for 0.717 µW of the 0.726 µW total reduction, or about 99%. The main contributor is the internal clock network, which no longer toggles when D equals Q.
- **CLK source power is nearly unchanged, as expected.** That source drives an identical inverter in both testbenches and toggles every cycle. The small difference most likely reflects coupling back through the inverter from different conditions at its output.

Both sources have to be counted. Leaving out the CLK source would understate total power by about 9% for the TGFF and 12% for TGFF_CG.

---

## 8. Engineering Discussion

### When clock gating pays off

To first order, dynamic power is

$$
P_{dyn} = \alpha\ C\ V_{DD}^{2}\ f
$$

where $\alpha$ is the switching activity of a node, $C$ its capacitance, $V_{DD}$ the supply, and $f$ the clock frequency. Gating lowers $\alpha$ on the internal clock nets and raises $C$ by adding the XOR2 and AND2. The benefit depends on how often D changes.

The power run uses a slowly changing input, which favors gating. At higher data activity fewer clock pulses can be removed while the XOR2 and AND2 switch more often, so the advantage should shrink and could reverse. The break-even activity was not measured, and the 23.8% figure should not be applied to other input patterns.

### Consequence for connected flip-flops

The hold result is more than a local margin issue. In a shift register or any short path, the receiving flip-flop sees new data one clock-to-output delay after the edge, and the standard hold condition is

$$
t_{cq} + t_{logic} \ge t_{hold}
$$

where $t_{cq}$ is the clock-to-output delay of the sending flip-flop, $t_{logic}$ the shortest logic delay between the two, and $t_{hold}$ the hold requirement of the receiver. Using the estimated $t_{cq}$ of about 44 ps and the 91 ps observed boundary, two directly connected TGFF_CG cells would miss the condition by about 47 ps, and data could pass through two stages in one cycle. The conventional TGFF, with a non-positive hold requirement and $t_{cq}$ near 35 ps, satisfies it directly. This is a calculation from the observed boundary, not a simulated shift register.

In effect, TGFF_CG gives up strict edge triggering. For most of the high clock phase it behaves like a pulsed latch triggered by its own data.

### Proposed improvement

The weakness comes from evaluating the enable while CLK is high. A standard integrated clock-gating structure avoids this by sampling the enable in a latch that is transparent only when CLK is low:

```mermaid
flowchart LR
    D["D"] --> XOR["XOR2"]
    Q["Q"] --> XOR
    XOR --> LAT["Low-transparent latch"]
    CLK["CLK"] --> LAT
    LAT -- "enable, frozen while CLK = 1" --> AND["AND2"]
    CLK --> AND
    AND -- "CLK_G" --> FF["TGFF clock"]
```

*Proposed architecture, not implemented or simulated in this project.*

With the enable frozen during the high phase, a late D change could not create a new CLK_G edge, and the gated pulse would keep the full width of the clock. The costs are more transistors, a latch clock that toggles every cycle, and a setup requirement on the enable path. Sharing one gating cell across a multi-bit register would spread that overhead, which is why clock gating is normally applied per register bank instead of per bit.

### Design trade-offs

| Criterion | TGFF | TGFF_CG | Better choice |
|---|---|---|---|
| Total power, tested pattern | 3.053 µW | 2.326 µW | TGFF_CG |
| Transistor count | 28 | 50 | TGFF |
| Clock-to-output delay, estimated | ≈ 35 ps | ≈ 44 ps | TGFF |
| Post-edge disturbance immunity | Safe at every tested delay | Safe from 91 ps | TGFF |
| Internal clock pulse | Full clock phase | Self-timed, about 55 to 60 ps | TGFF |

---

## 9. Results Summary

| Result | Value | Source |
|---|---|---|
| TGFF function | Captures on rising edges, holds between edges | Simulation |
| TGFF_CG function | Captures on rising edges after a data change | Simulation |
| Gated clock activity | 4 of 8 clock pulses passed, for 4 data changes | Simulation |
| TGFF post-edge test, Δt = 0 to 100 ps | No failures in 11 runs | Simulation |
| TGFF hold time | ≤ 0 ps for both data polarities in this test | Simulation |
| TGFF_CG hold boundary | Fails at 90 ps, safe at 91 ps | Simulation, 1 ps steps |
| TGFF total power | 3.05250 µW | Simulation and integration |
| TGFF_CG total power | 2.32635 µW | Simulation and integration |
| Power reduction | 23.79% | Calculation |
| Clock-to-output delay, TGFF and TGFF_CG | ≈ 35 ps and ≈ 44 ps | Estimated from plotted waveforms |
| Transistor count, TGFF and TGFF_CG | 28 and 50 | Derived from schematics |

### Scope of verification

| Item | Status |
|---|---|
| Transistor-level schematics and functional simulation, both designs | Completed |
| Hold test with a 0 → 1 → 0 data pulse, both designs | Completed |
| Average power, both designs | Completed for one input pattern |
| Setup time | Not characterized |
| TGFF_CG hold test with a stored 1 | Not characterized |
| SS and FF corners, voltage and temperature variation | Not simulated |
| Physical layout, DRC, LVS, and parasitic extraction | Not performed |

All results are schematic-level. Wire parasitics would slow both designs and would also change the self-timed CLK_G pulse width.

---

## 10. Key Takeaways

- **Clock phase assignment defines a flip-flop.** The first TGFF had every cell and data connection it needed. Wrong phases on two cells turned it into a circuit that never toggled.
- **Intermediate voltages point to contention.** A node resting at 0.29 V on a 0.7 V supply indicated that two drivers were fighting, and it led to the clock nets.
- **A passing result needs a control.** The flat Q in the TGFF hold sweep became meaningful only after the same testbench was shown to capture a 1.
- **Logic in the clock path changes timing behavior, not just delay.** Adding two gates cost about 9 ps of clock-to-output delay, but it also moved the first safe data change to 91 ps after the edge.
- **Know what each source measures.** With a clock driver on the shared supply, the CLK source power describes the driver input and not the flip-flop clock pin.
- **Power numbers belong to their activity.** The saving applies to a slowly changing input and should be re-measured for any other workload.

---

## 11. Repository Structure and Available Design Files

```text
Project_03/
|-- README.md
|-- diagrams/
|   |-- hold_boundary_mechanism.svg
|   |-- hold_sweep_outcome.svg
|   |-- power_comparison.svg
|   |-- tgff_architecture.svg
|   |-- tgff_cg_architecture.svg
|   |-- tgff_cg_timing.svg
|   `-- tgff_clock_phases.svg
`-- images/
    |-- clock-gated-design/    gating cells, TGFF_CG schematic, testbench, and waveforms
    |-- hold-time/             post-edge pulse sweeps and control runs
    |-- power-analysis/        power testbenches, waveforms, and energy integrals
    `-- tgff-design/           leaf cells, TGFF revisions, testbench, and waveforms
```

The available design artifacts are the circuit schematics, symbols, testbenches, simulation waveforms, and Calculator results shown above. The original Cadence Virtuoso design database, simulation netlists, and raw waveform data are not included. The files in `diagrams/` were created for this documentation. There are no analysis scripts: energies were extracted in the Virtuoso Calculator, and the remaining arithmetic is given in full in the text.

| Analysis | Reproducible from this directory? |
|---|---|
| Power, percentage, and overlap calculations | Yes, from the values in Sections 6 and 7 |
| Transistor and gate-load counts | Yes, from the schematics |
| Circuit simulations | Only by rebuilding the cells from the documented schematics, dimensions, and stimulus in an ASAP7 environment |

---

## 12. Conclusion

Two flip-flops were built from single-fin ASAP7 cells and compared at 0.7 V and 5 GHz. After a clock-phase error was traced and corrected, the 28-transistor TGFF captured data correctly and showed no hold failure at any tested delay. Adding an XOR2 and an AND2 removed half of the internal clock pulses in the functional test and lowered average power by 23.79% in the power test.

The same gating logic lets data influence the clock while the clock is high, which moved the first safe post-edge data change to 91 ps. The comparison favors TGFF_CG where data changes rarely and paths are long enough to meet that constraint, and the conventional TGFF elsewhere. Latching the enable is the natural next step for combining the power saving with edge-triggered timing.

---

[Back to the repository overview](../README.md)
