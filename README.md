# Adjustable Linear Power Supply (LM317T)

A bench-style adjustable DC power supply built around the **LM317T** linear regulator. This repository contains the KiCad project (schematic and PCB) and the original lab report with the full design, assembly process and bench measurements (load regulation and ripple).

Developed for the *Electronics Laboratory 2* course (LEL2, 4th semester) of the Bachelor's program in Control and Automation Engineering at **IFSP – Campus São Paulo**, Brazil.

![Finished enclosure](images/enclosure-front.jpg)

---

## Table of contents

1. [Overview](#overview)
2. [Theory in brief](#theory-in-brief)
3. [Bill of materials](#bill-of-materials)
4. [Design](#design)
5. [PCB layout](#pcb-layout)
6. [Fabrication and assembly](#fabrication-and-assembly)
7. [Bench results](#bench-results)
8. [Analysis and known limitations](#analysis-and-known-limitations)
9. [Future work](#future-work)
10. [Repository structure](#repository-structure)
11. [Tools used](#tools-used)
12. [Safety](#safety)
13. [Authors](#authors)
14. [License](#license)

---

## Overview

| Item | Value |
|---|---|
| Regulator | LM317T (TO-220) with aluminium heatsink |
| Transformer | Step-down, 0 V + 20 V (center tap), 1.5 A |
| Rectifier | W01G bridge (round WOB package) |
| Main filter capacitor (C2) | 4700 µF |
| Output adjustment | 220 Ω fixed resistor + 2 kΩ linear potentiometer |
| Power tracks | 1.5 mm (rated for up to 2 A) |
| Signal tracks (ADJ loop) | 0.5 mm |
| Enclosure | Laser-cut MDF, painted blue |
| Estimated cost | R$ 113.80 |

**Goals**

- Design the schematic and PCB in KiCad, sizing the power tracks for up to 2 A and using a ground plane to help with heat spreading.
- Produce the board, solder the components and assemble everything in a custom laser-cut enclosure.
- Characterize load regulation and output ripple on the bench.

---

## Theory in brief

A classic linear regulated supply has four stages: **transformation → rectification → filtering → regulation**.

```mermaid
flowchart LR
    A[Mains AC] --> B[Transformer]
    B --> C[Bridge rectifier]
    C --> D[Capacitor filter]
    D --> E[LM317T regulator]
    E --> F[Adjustable DC output]
```

1. **Transformer** – steps the mains voltage down and provides galvanic isolation.
2. **Full-wave rectifier** – a four-diode bridge converts AC into a pulsating unidirectional voltage.
3. **Capacitive filter** – the capacitor charges to the peak and discharges slowly into the load, leaving a residual ripple (ΔV<sub>ripple</sub>).
4. **Regulator** – the LM317T keeps a fixed reference of V<sub>ref</sub> ≈ 1.25 V between its OUT and ADJ pins. An external divider (R1 and the potentiometer R2) sets the output voltage:

```
Vout = 1.25 · (1 + R2 / R1) + I_ADJ · R2
```

See the [LM317 datasheet](https://www.ti.com/lit/ds/symlink/lm317.pdf) (Texas Instruments) for the pinout and the basic application circuit.

---

## Bill of materials

| Qty | Component | Specification | Unit (R$) | Subtotal (R$) |
|---:|---|---|---:|---:|
| 1 | Step-down transformer | 0 V + 20 V (center tap), 1.5 A | 48.00 | 48.00 |
| 1 | Phenolic (fenolite) board | 100 × 100 mm, 1.6 mm thick | 8.50 | 8.50 |
| 1 | LM317T | TO-220 | 4.50 | 4.50 |
| 1 | W01G bridge rectifier | Round WOB package | 3.50 | 3.50 |
| 1 | Electrolytic capacitor (C2) | 4700 µF | 7.00 | 7.00 |
| 1 | Electrolytic capacitor (C3) | 100 µF | 1.50 | 1.50 |
| 1 | Electrolytic capacitor (C1) | 10 µF | 1.00 | 1.00 |
| 2 | Rectifier diodes (D1, D2) | 1N4007 | 0.50 | 1.00 |
| 1 | Potentiometer (R2) | Linear, 2 kΩ | 4.00 | 4.00 |
| 1 | Resistor (R1) | 220 Ω, 1/4 W | 0.30 | 0.30 |
| 1 | Heatsink | Aluminium (< 30 × 15 × 11 mm) | 6.00 | 6.00 |
| 2 | Terminal blocks | KRE, 2 positions | 2.00 | 4.00 |
| 1 | Banana jack (red, +) | Female binding post | 3.50 | 3.50 |
| 1 | Banana jack (black, −) | Female binding post | 3.50 | 3.50 |
| 1 | Fuse | Glass, with fuse holder | 2.50 | 2.50 |
| 1 | MDF sheet and paint | Laser-cut enclosure (blue) | 15.00 | 15.00 |
| | | **Estimated total** | | **R$ 113.80** |

> Prices are average market estimates in Brazilian reais. The mains switch, hook-up wire and mains cable are not itemised in this estimate.

---

## Design

### Schematic

The schematic is in the [`kicad/`](kicad/) folder (open the `.kicad_pro` file with KiCad 10).

![Schematic](images/schematic.png)

- **Transformation and protection** – the primary of T1 is wired in series with a fuse and an on/off switch. The secondary delivers 20 V<sub>AC</sub>.
- **Rectification and main filtering** – the integrated bridge D3 (W01G) rectifies the secondary voltage (the four diodes in the schematic symbol are only a graphical representation of the single W01G package). C2 (4700 µF) is the main filter capacitor.
- **Regulation** – U1 (LM317T) holds 1.25 V between OUT and ADJ. R1 (220 Ω) and the potentiometer R2 (2 kΩ) set the output voltage.
- **Stability and protection** – C1 (10 µF) improves ripple rejection at the ADJ pin. D1 and D2 (1N4007) protect the regulator against reverse currents from the discharge of C1 and C3 if the input is shorted. After the design review with the instructors, the output capacitor C3 was resized to **100 µF** to improve the transient response and output stability.

### Transformer

The transformer is an off-the-shelf step-down part: **0 V + 20 V (center tap), 1.5 A**. Its primary is connected to the mains through the fuse and the on/off switch; the secondary feeds the W01G bridge through a 2-way terminal block on the PCB.

---

## PCB layout

![PCB layout](images/pcb-layout.png)

- **Track width** – the main power path (AC input, filtered DC bus and regulated output) uses **1.5 mm** tracks, sized to carry up to 2 A with thermal margin. The ADJ control loop uses **0.5 mm** tracks.
- **Ground plane** – all free copper on the bottom layer is filled with a polygon connected to GND. This shortens return paths, reduces electromagnetic noise and acts as an auxiliary heat-spreading surface.

---

## Fabrication and assembly

The whole project was built by the team. The PCB was produced from the KiCad design on a **Due Ultra UV** prototyping machine (IF Maker Lab), defining the tracks on a phenolic board. The components were then hand-soldered, and an aluminium heatsink was attached to the TO-220 package of the LM317T.

| Top view | Bottom view |
|---|---|
| ![Assembled PCB, top](images/pcb-top.jpg) | ![Machined PCB, bottom](images/pcb-bottom.jpg) |

- The potentiometer is mounted on the front panel and connected to the board by three wires soldered directly to its pads.
- The transformer input and the DC output (J2) are connected through two 2-way terminal blocks.
- The enclosure was drawn in AutoCAD, laser-cut in MDF, painted blue and engraved with the project title, the team members' names and the Instituto Federal logo. The banana jacks and the potentiometer are on the front face; the mains input goes through the fuse before reaching the transformer.

| Internal layout | Front panel | Engraving |
|---|---|---|
| ![Inside](images/internal-layout.jpg) | ![Front](images/enclosure-front.jpg) | ![Side](images/engraving.jpg) |

> At the time of the report, the PCB sat on an internal support without permanent fixing, and the on/off switch was also not yet fixed, pending final inspection by the instructors.

---

## Bench results

**Adjustment range:** continuous adjustment between approximately **2 V and 16 V** (no load).

**Load test:** output set to 10 V with no load, then increasing resistive loads were applied:

| Step | Load current | Observation |
|---|---:|---|
| 1 | 0.3 A | Slight drop from load regulation; 10 V could be restored with the potentiometer. |
| 2 | 0.5 A | Voltage dropped again and the potentiometer reached its end of travel; 10 V could no longer be restored. |
| 3 | 1 A | With the potentiometer at maximum, the output settled at about **8.7 V**, with a maximum ripple of **700 mV<sub>pp</sub>**. |

---

## Analysis and known limitations

At 1 A, the 4700 µF filter capacitor discharges more deeply between mains half-cycles. Using the usual approximation

```
ΔV_ripple ≈ I / (2 · f · C)
```

the ripple at the regulator input grows considerably. When the valleys of this ripple fall below the minimum headroom required by the LM317T (V<sub>in</sub> − V<sub>out</sub> ≥ V<sub>dropout</sub> ≈ 2 V to 2.5 V), the IC leaves the linear regulation region. Part of the ripple then reaches the output and the maximum available voltage is limited, here to ~8.7 V, in addition to the voltage drop in the windings of the 1.5 A transformer.

The measured 700 mV<sub>pp</sub> at 1 A is functional, but high for a precision regulated supply.

**Summary of limitations**

- Full regulation at 10 V is only maintained up to about 0.3 A with the current transformer and filter capacitor.
- Output ripple rises sharply once the regulator enters dropout.
- The prototype is considered safe up to 1 A.

---

## Future work

- Permanently fix the PCB and the on/off switch inside the enclosure.
- Increase the input filter capacitance, or use a higher-power transformer, to keep voltages above 10 V at a continuous 1 A.

---

## Repository structure

```
.
├── README.md
├── LICENSE
├── kicad/        # KiCad 10 project: schematic, PCB and project libraries
├── docs/
│   └── report-pt-br.pdf   # original lab report (in Portuguese)
```

To open the design, clone the repository and open `kicad/*.kicad_pro` with KiCad 10.

---

## Tools used

- **KiCad EDA 10.0.0** – schematic capture and PCB routing
- **AutoCAD** – 2D technical drawing of the enclosure
- **Due Ultra UV** – PCB prototyping machine (IF Maker Lab)
- Laser cutter for the MDF parts
- Soldering iron, digital multimeter, oscilloscope and resistive load bank

---

## Safety

This project is connected to **mains voltage** through the transformer primary. Always use the fuse and keep the primary wiring insulated and enclosed. Never open or probe the unit while it is plugged in. Build and use it at your own risk.

---

## Authors

- Daniella Libanio Ferreira Paoli
- Gabriel Henrique Oliveira da Silva
- Letícia Filipini da Silva
- Luis Henrique da Silva Santos

Instituto Federal de Educação, Ciência e Tecnologia de São Paulo – Campus São Paulo, 2026.

---

## License

<!-- TODO: choose a license, e.g. CERN-OHL-P for the hardware files and MIT/CC BY 4.0 for the docs -->

---

## References

- BOYLESTAD, R. L.; NASHELSKY, L. *Dispositivos Eletrônicos e Teoria de Circuitos*. 11. ed. Pearson, 2013.
- MALVINO, A. P.; BATES, D. J. *Eletrônica*. 8. ed. AMGH, 2016. v. 1.
- NILSSON, J. W.; RIEDEL, S. A. *Circuitos Elétricos*. 10. ed. Pearson, 2016.
- Texas Instruments. [*LM317 3-Terminal Adjustable Regulator Datasheet*](https://www.ti.com/lit/ds/symlink/lm317.pdf), 2020.
