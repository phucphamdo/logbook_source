# Electronic Device Components & PCB Design — Six-Volume Laboratory Monograph Series

[![University](https://img.shields.io/badge/HCMUT_(VNU--HCM)-Computer_Engineering-0284C7?style=flat-square)](https://cse.hcmut.edu.vn)
[![EDA](https://img.shields.io/badge/EDA_Tools-Cadence_PSpice_%26_Altium_Designer-A5915F?style=flat-square&logo=altiumdesigner&logoColor=white)](./Logbook4.pdf)
[![Typesetting](https://img.shields.io/badge/Typesetting-XeLaTeX_%2F_LuaLaTeX_(Custom_Utopia_Class)-008080?style=flat-square&logo=latex&logoColor=white)](./logbook_common.tex)

## Overview

This repository houses a **six-volume technical laboratory logbook series** documenting analytical circuit derivations, **Cadence PSpice** semiconductor simulations, and **Altium Designer** printed circuit board (PCB) design workflows for the **Electronic Device Components** curriculum in **Computer Engineering** at **Ho Chi Minh City University of Technology (HCMUT – VNU-HCM)**.

Each volume pairs closed-form hand calculations (operating points, small-signal gains, transfer characteristics, and conduction region proofs) with simulated waveform measurements and schematic/layout verification.

---

## Volume Summary

| Volume | Compiled PDF | Subject Area | Key Technical Topics & Verification Methods |
| :---: | :--- | :--- | :--- |
| **Vol. 1** | [`Logbook1.pdf`](./Logbook1.pdf) | **DC Networks & PSpice Foundations** | Nodal/Mesh Analysis, Kirchhoff's Laws, Dependent Sources, Thévenin/Norton Equivalents in PSpice |
| **Vol. 2** | [`Logbook2.pdf`](./Logbook2.pdf) | **Diode Circuits Analysis** | PN-Junction $I\text{--}V$ Characteristics, Half/Full-Wave Bridge Rectifiers, Clippers/Clampers, Zener Regulation |
| **Vol. 3** | [`Logbook3.pdf`](./Logbook3.pdf) | **Bipolar Junction Transistors (BJT)** | NPN/PNP Operating Regions, DC Bias Stability, Common-Emitter / Follower Stages, Transistor Switching |
| **Vol. 4** | [`Logbook4.pdf`](./Logbook4.pdf) | **Circuit & PCB Design (Altium Designer)** | Schematic Capture, Component Footprint Mapping, DRC Verification, Copper Routing & Manufacturing Outputs |
| **Vol. 5** | [`Logbook5.pdf`](./Logbook5.pdf) | **Operational Amplifiers (Op-Amp)** | Virtual-Short Analysis, Inverting/Non-Inverting/Differential Amplifiers, Integrators/Differentiators, Comparators |
| **Vol. 6** | [`Logbook6.pdf`](./Logbook6.pdf) | **Field-Effect Transistors (FET)** | JFET & MOSFET Transfer/Output Curves, Triode vs. Saturation Biasing, High-Impedance Amplification & Switching |

---

## Document Engineering & Directory Layout

The typesetting engine (`Book.cls` + `logbook_common.tex`) implements a custom **0.92-scaled Utopia (`pus`) mathematical & serif font architecture** compatible out-of-the-box with both **XeLaTeX** and **LuaLaTeX** without external font package discrepancies:

```text
logbook_source/
├── Book.cls                  # Custom academic monograph document class
├── logbook_common.tex        # Shared typography, Utopia math bindings & cover layout macros
├── latexmkrc                 # Automated multi-pass XeLaTeX build configuration
├── Logbook1.tex .. 6.tex     # Entry-point manuscripts for Volumes 1–6
├── Logbook1.pdf .. 6.pdf     # Pre-compiled publication-ready PDFs
└── source/
    ├── content/              # Modular chapter manuscripts (bai_1.tex .. bai_6.tex)
    └── picture/              # Circuit schematics, PSpice waveforms & Altium PCB captures
```

---

## Compilation Instructions

```bash
# Build any individual volume (e.g., Volume 4 — Altium Designer)
latexmk -xelatex Logbook4.tex

# Or compile all 6 volumes
for i in 1 2 3 4 5 6; do latexmk -xelatex Logbook${i}.tex; done
```

---

## Authors

- **Group 9 — Computer Engineering, HCMUT (VNU-HCM):**
  - **Phạm Đỗ Hồng Phúc**
  - **Lê Lương Vỹ**
  - **Nguyễn Bảo Duy Thành**

