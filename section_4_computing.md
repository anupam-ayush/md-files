# Section 4: Computing & EDA — Design, Simulation, and Smart Manufacturing

> **Scope**: This section covers the complete digital design ecosystem powering modern PCB and semiconductor manufacturing — from schematic capture and physical design to AI-driven optimisation, embedded firmware, factory infrastructure, environmental compliance, financial modelling, and cutting-edge innovations through 2026.

---

## 1. EDA Tools & PCB Design — Software the Industry Runs On

Electronic Design Automation (EDA) tools form the indispensable software backbone of every PCB and IC design flow. Without EDA, the complexity of modern electronics — boards with 20+ layers, 5,000+ nets, and sub-25 µm features — would be utterly unmanageable. The global EDA market reached approximately **$16.5 billion in 2024** (source: SEMI/ESD Alliance) and is projected to exceed **$23 billion by 2028**, driven by AI chip demand, advanced packaging, and automotive electrification.

### 1.1 Altium Designer — Unified Design Environment

**Altium Designer** (Altium Limited, Sydney, Australia) is the dominant mid-range PCB design tool, commanding roughly 25–30% of the professional PCB design software market. Its strength lies in a **unified design environment** — schematic capture, PCB layout, 3D visualisation, BOM management, and manufacturing output generation all reside in a single application, eliminating the data-translation errors inherent in multi-tool flows.

#### 1.1.1 Schematic Capture

Altium's schematic editor operates on a **hierarchical, multi-sheet architecture**:

| Feature | Specification |
|---|---|
| Sheet types | Flat, hierarchical (top-down), multi-channel |
| Symbol libraries | 500,000+ components (Manufacturer Part Search), user-extensible |
| Net assignment | Automatic net labelling, power port objects, net ties |
| Bus support | Bus definitions, bus-to-wire breakout |
| Cross-probing | Bi-directional schematic ↔ PCB cross-probing in real time |
| Harness design | Cable and harness schematic support (since AD21) |
| Annotation | Automatic, manual, and positional re-annotation |
| ERC | Electrical Rules Check — connection matrix, pin-type validation |

Schematic capture begins with placing component symbols from Altium's **Manufacturer Part Search** or user libraries. Each symbol carries:

- **Designator** (e.g., R1, U3, C12)
- **Pin electrical types** (input, output, bidirectional, passive, power, open-collector, etc.)
- **Parametric data** (value, tolerance, footprint link, supplier part number, datasheet URL)
- **Simulation models** (SPICE subcircuit or IBIS model linkage)

The **Electrical Rules Check (ERC)** validates connectivity using a configurable **connection matrix** — a grid defining which pin types may legally connect. For instance, an output-to-output connection triggers a fatal error (short-circuit risk), while a passive-to-passive connection is permitted.

#### 1.1.2 PCB Layout Engine

The PCB editor is where physical realisation occurs:

- **Layer stack manager**: Define up to **64 copper layers** with configurable dielectric materials (FR-4, Rogers, Megtron-6), thickness, and Dk/Df values for impedance calculation.
- **Interactive routing**: Real-time DRC enforcement during routing; the router pushes, hugs, or walkaround obstacles based on user-selected mode.
- **Differential pair routing**: Phase-matched, length-matched differential pair routing with configurable gap and impedance targets (e.g., 100 Ω differential for USB 2.0/3.x, 85 Ω for PCIe).
- **Length tuning**: Serpentine/accordion tuning patterns for groups of signals requiring matched propagation delay (DDR4/5 data groups, PCIe lanes).
- **Copper pour**: Polygonal pour with configurable clearances, thermal relief patterns (spoke width, spoke count), and pour priority ordering.
- **Via types**: Through-hole, blind, buried, micro-via (laser-drilled), via-in-pad (IPC-4761 Type VII), back-drilled via stubs.

**ActiveRoute** (introduced in AD19) provides a semi-automated routing engine that routes busses and groups of signals simultaneously while respecting design rules — a significant time-saver for DDR memory and FPGA I/O buses.

#### 1.1.3 Design Rule Check (DRC)

Altium's DRC engine enforces manufacturing and electrical constraints:

| Rule Category | Examples |
|---|---|
| **Clearance** | Copper-to-copper, copper-to-edge, solder mask expansion |
| **Width** | Minimum/maximum trace width, preferred width per net class |
| **Via** | Minimum drill size, annular ring, via-in-pad restrictions |
| **Plane** | Plane clearance, plane connection (thermal relief or direct) |
| **Manufacturing** | Solder mask sliver, paste mask expansion, silk-to-pad clearance |
| **High Speed** | Matched length (absolute and relative), differential pair gap, max via count |
| **Signal Integrity** | Impedance, overshoot/undershoot/ringing (if SI analysis enabled) |
| **Testability** | Test point size, minimum probe-to-probe distance |

DRC runs both **online** (real-time, during editing) and **batch** (complete audit before output generation). Violations are displayed in the **Messages** panel with severity levels: fatal error, error, warning, and informational.

#### 1.1.4 Manufacturing Output — Gerber & ODB++

Altium supports two primary manufacturing output formats:

**Gerber (RS-274X extended)**:
- Individual files per layer (e.g., `.GTL` for top copper, `.GBL` for bottom copper, `.GTO` for top overlay, `.GTP` for top paste, `.GTS` for top solder mask)
- Aperture list embedded in each file (extended format)
- Excellon drill files (`.DRL`) for through-hole, blind, and buried vias
- IPC-D-356 netlists for electrical test
- Pick-and-place files (centroid data) for SMT assembly

**ODB++** (Valor/Mentor, now Siemens):
- Single archive (`.tgz`) containing all manufacturing data
- Intelligent format: includes netlist, component data, layer stackup, drill data
- Eliminates the need for separate Gerber + drill + netlist + BOM files
- Preferred by high-volume manufacturers for automated data import
- **IPC-2581** is the open standard alternative to ODB++ — Altium supports both

#### 1.1.5 3D PCB Viewer and MCAD Integration

Altium embeds a **full 3D rendering engine** based on Direct3D:

- STEP/IGES model import for component 3D bodies
- Real-time 3D board view with transparency, section cuts, and measurement
- **3D clearance checking** — detects collisions between components, between components and enclosures, and verifies keep-out zone compliance
- **MCAD co-design**: Bi-directional STEP exchange with SolidWorks, PTC Creo, and Autodesk Fusion via ECAD-MCAD collaboration (IDF/IDX or native STEP push/pull)
- Board shape, mounting hole, and component height constraints synchronised between ECAD and MCAD in real time via Altium 365

#### 1.1.6 Active BOM & Supply Chain Integration

**Active BOM** connects the design to real-time component availability:

- Live pricing from Digi-Key, Mouser, Arrow, Farnell, LCSC, and other distributors
- Stock level checking during design (flag sole-source or end-of-life components)
- Alternative/substitute component suggestion based on parametric matching
- **Lifecycle status** indicators: active, NRND (not recommended for new design), obsolete, EOL
- BOM costing at various quantities (1, 100, 1,000, 10,000 units)

#### 1.1.7 Altium 365 Cloud Platform

**Altium 365** is the cloud-based collaboration platform:

- **Cloud workspace**: Store designs, libraries, and manufacturing data in the cloud
- **Web viewer**: Browser-based schematic and PCB viewer (no Altium installation needed) — enables review by mechanical engineers, procurement, and management
- **Version control**: Git-based design versioning with visual diff (compare two revisions, highlight copper changes)
- **Commenting**: Annotation threads pinned to specific locations on the PCB or schematic
- **Manufacturing portal**: Share fabrication and assembly data directly with contract manufacturers (CM); supported CMs include MacroFab, PCBWay, and JLCPCB
- **Project sharing**: Role-based access (owner, editor, viewer) for team collaboration

#### 1.1.8 Licensing, Scripting & Variant Management

| Aspect | Details |
|---|---|
| **License cost** | ~$9,000–$12,000 per seat (perpetual); ~$3,500–$4,500/year subscription (Altium Designer); Altium 365 workspace tiers from free to enterprise |
| **Scripting API** | DelphiScript (native), JavaScript, VBScript — access to schematic, PCB, library, and output APIs; custom menu commands, batch processing, design audits |
| **Variant management** | Define product variants (e.g., "Basic", "Pro", "Industrial") within a single project; vary component fitted/not-fitted status, parameter values, and alternate parts per variant; generate variant-specific BOMs and assembly drawings |
| **Licensing model** | Perpetual + annual maintenance (Altium Designer), subscription-only (Altium Designer Cloud), node-locked or on-premise license server |

---

### 1.2 KiCad 8 — The Open-Source Powerhouse

**KiCad** (pronounced "key-cad") is the leading **free and open-source** EDA tool, developed originally by Jean-Pierre Charras at Université de Grenoble and now stewarded by the **KiCad project** with significant funding and development contributions from **CERN** (Geneva, Switzerland), the **Linux Foundation**, and corporate sponsors including Digi-Key and Altium.

KiCad 8.0 was released in **February 2024**, marking a transformation from an educational curiosity into a **production-grade tool** capable of designing boards that rival those produced in Altium or OrCAD.

#### 1.2.1 Architecture and Modules

KiCad is a **modular suite** rather than a monolithic application:

| Module | Function |
|---|---|
| **KiCad (project manager)** | Manage project files, launch editors |
| **Eeschema** | Schematic editor, ERC, symbol libraries |
| **PCBnew** | PCB layout editor, DRC, interactive router |
| **3D Viewer** | OpenGL/raytracing 3D board viewer |
| **GerbView** | Gerber file viewer |
| **Simulator** | Integrated SPICE simulator (ngspice backend) |
| **Symbol Editor** | Create/edit schematic symbols |
| **Footprint Editor** | Create/edit PCB footprints |
| **Calculator Tools** | Trace width, via current, impedance, S-parameter conversions |

#### 1.2.2 Full HDI Support (KiCad 7+)

Starting with KiCad 7 and enhanced in KiCad 8:

- **Blind and buried vias** with per-via layer span definition
- **Micro-vias** (laser-drilled) with configurable diameter and layer span
- **Via-in-pad** support
- **Custom layer stackup** with dielectric material properties
- **Impedance-controlled routing** using integrated impedance calculator (supports stripline and microstrip)
- **Teardrop** generation for via-to-trace and pad-to-trace junctions (improves manufacturing yield)

#### 1.2.3 Python Scripting — pcbnew API

KiCad exposes a comprehensive **Python API** (`pcbnew` module) enabling:

```python
import pcbnew

# Load board
board = pcbnew.LoadBoard("my_design.kicad_pcb")

# Iterate all footprints
for footprint in board.GetFootprints():
    ref = footprint.GetReference()
    pos = footprint.GetPosition()
    print(f"{ref}: X={pcbnew.ToMM(pos.x):.2f} mm, Y={pcbnew.ToMM(pos.y):.2f} mm")

# Access nets
netinfo = board.GetNetInfo()
for net in netinfo.NetsByName():
    print(f"Net: {net}")

# Programmatic DRC
drc = pcbnew.DRC_ENGINE(board)
drc.RunTests()
violations = drc.GetViolations()
```

**Use cases for scripting**:
- Automated BOM generation with custom formatting
- Design rule auditing beyond DRC (e.g., verify all decoupling capacitors are within 3 mm of IC power pins)
- Batch export (Gerber, STEP, PDF) for CI/CD pipelines
- Footprint generation from parametric data (e.g., auto-generate QFP footprints from JEDEC dimensions)
- Net length reporting and analysis
- Custom DFM checks

#### 1.2.4 Plugin Ecosystem

KiCad 8 supports a **Plugin and Content Manager (PCM)**:

| Plugin | Function |
|---|---|
| **KiBuzzard** | Generate text-based artwork labels |
| **Interactive HTML BOM** | Web-based BOM with board visualisation for assembly |
| **KiCost** | Multi-distributor BOM pricing |
| **KiKit** | Panelisation, production file automation |
| **Replicate Layout** | Copy placement/routing of repeated circuit blocks |
| **RF Tools** | Microstrip, coplanar waveguide, and RF structure generation |

#### 1.2.5 SPICE Simulation Integration

KiCad 8 integrates **ngspice** as its simulation backend:

- **DC operating point** analysis
- **AC sweep** (frequency response, Bode plots)
- **Transient** analysis (time-domain waveforms)
- **Noise** analysis
- **Monte Carlo** analysis (parameter sweep with tolerances)
- Supports SPICE models from component manufacturers (TI, Analog Devices, Infineon)
- Simulation results displayed inline with the schematic (voltage/current probes, waveform viewer)

#### 1.2.6 Comparison: KiCad vs. Commercial Tools

| Feature | KiCad 8 | Altium Designer | Cadence Allegro |
|---|---|---|---|
| **Cost** | Free (GPL v3) | $9,000–$12,000/seat | $15,000–$50,000+/seat |
| **Max layers** | Unlimited | 64 | Unlimited |
| **HDI support** | Full (blind/buried/µvia) | Full | Full |
| **Interactive router** | Push & shove | Push, hug, walkaround | Push, hug, walkaround, auto-interactive |
| **Auto-router** | FreeRouting (external) | ActiveRoute (semi-auto) | Fully integrated, constraint-driven |
| **3D viewer** | Yes (OpenGL + raytracing) | Yes (DirectX) | Yes (Allegro Viewer) |
| **SI/PI analysis** | No (external tools) | Add-on | Integrated (Sigrity) |
| **Cloud collaboration** | No (file-based + Git) | Altium 365 | Cadence Cloud |
| **Library size** | ~20,000 symbols/footprints + community | 500,000+ (Manufacturer Part Search) | Varies (OrCAD CIS) |
| **Scripting** | Python (pcbnew) | DelphiScript, JS, VBS | SKILL language |
| **Learning curve** | Moderate | Moderate | Steep |

#### 1.2.7 CERN Development and Community

CERN's involvement in KiCad is driven by the **physics experiment electronics** needs of the Large Hadron Collider (LHC) and its detectors:

- CERN engineers contributed the **push-and-shove interactive router** (based on libFreeRoute algorithm), the **differential pair router**, the **length tuning** tool, and significant DRC improvements
- The KiCad project receives annual funding from CERN, enabling dedicated developers
- **Community**: >5,000 stars on GitLab, active forums (forum.kicad.info), 100+ contributors per release cycle
- Used by CERN for detector readout PCBs, power supply boards, and radiation-hardened designs for the LHC upgrade (HL-LHC)

---

### 1.3 Cadence Allegro / OrCAD — Enterprise PCB Design

**Cadence Design Systems** (San Jose, CA) offers a tiered PCB design portfolio:

| Tool | Target Market | Layer Complexity | Typical Cost |
|---|---|---|---|
| **OrCAD PCB Designer Standard** | Entry/mid-range, students | Up to 16 layers | $4,000–$8,000/seat |
| **OrCAD PCB Designer Professional** | Mid-range professional | Up to 28 layers | $10,000–$18,000/seat |
| **Allegro PCB Designer** | Enterprise, high-complexity | Unlimited layers (20–60+ typical) | $25,000–$50,000+/seat |
| **Allegro PCB Designer XL** | Highest complexity, SiP, module | Unlimited | $50,000–$80,000+/seat |

#### 1.3.1 Constraint-Driven Routing

Allegro's defining feature is its **constraint manager** — a spreadsheet-like interface where engineers define electrical and physical rules that the router enforces in real time:

- **Net classes**: Group nets by function (DDR4_DQ, PCIe_TX, GPIO) and assign rules per class
- **Electrical constraints**: Impedance (single-ended, differential), propagation delay, max frequency
- **Physical constraints**: Trace width, spacing, via padstack, layer assignment, maximum via count
- **Spacing rules by class-to-class**: e.g., DDR_CLK must maintain ≥20 mil clearance from all other nets
- **Region-based rules**: Different constraints for different board areas (e.g., BGA breakout region vs. general routing area)
- **Timing constraints**: Min/max propagation delay, matched length groups (absolute and relative tolerance, e.g., ±25 ps within a DDR byte lane)

#### 1.3.2 High-Pin-Count BGA Routing

Allegro excels at **BGA escape routing**, a critical challenge for modern processors and FPGAs:

- **0.8 mm and 0.65 mm pitch BGAs** with 2,000–5,000+ pins require systematic escape patterns
- **Dog-bone via pattern**: Fan-out via placed adjacent to each BGA pad, enabling signal escape to inner layers
- **Via-in-pad (VIP)**: Via placed directly in the BGA pad (requires via fill — IPC-4761 Type VII) — reduces routing density requirement
- **Micro-via stacking**: Sequential laser-drilled vias (e.g., L1→L2, L2→L3) for high-density escape under ≤0.5 mm pitch BGAs
- Allegro provides **BGA escape wizards** and **auto-interactive routing** modes optimised for BGA breakout

#### 1.3.3 Signal Integrity Simulation Integration

Allegro integrates with the **Cadence Sigrity** tool suite:

- **In-design SI analysis**: Run reflection and crosstalk analysis directly from the Allegro canvas
- **IBIS model support**: Import component I/O buffer models (IBIS v6.x, IBIS-AMI for SerDes)
- **What-if analysis**: Vary trace length, termination value, or stackup — observe eye diagram impact in real time
- **Power-aware SI**: Simultaneous signal and power integrity analysis (SSN — simultaneous switching noise)

#### 1.3.4 Licensing Model

Cadence employs **token-based licensing**:
- A pool of tokens is purchased; different tools consume different numbers of tokens
- Users "check out" tokens when launching a tool; tokens return to the pool on exit
- Enables flexible access to multiple tools without buying dedicated licenses for each
- Minimum annual commitment typically **$50,000–$200,000** for a small design team
- Enterprise agreements: custom pricing, often bundled with Sigrity, Clarity, and verification tools

---

### 1.4 Mentor/Siemens Xpedition / PADS — Automotive-Grade Design

**Siemens Digital Industries Software** (formerly Mentor Graphics, acquired by Siemens in 2017 for $4.5B) offers:

| Tool | Tier | Key Strength |
|---|---|---|
| **PADS Standard / Plus** | Mainstream | Cost-effective, intuitive, small-team workflows |
| **Xpedition Enterprise** | High-end | Automotive, aerospace, complex HDI, multi-discipline collaboration |
| **HyperLynx** | Simulation | SI/PI/EMC analysis suite |

#### 1.4.1 Automotive-Grade Design (IATF 16949)

Xpedition is the dominant tool in **automotive electronics** design due to:

- **IATF 16949 compliant workflows**: Traceability, audit trails, design change management, and formal review processes built into the tool
- **Integrated DFM analysis** via **Valor NPI (New Product Introduction)**: Analyses the PCB design against thousands of manufacturing rules before sending to fabrication
- **Variant management**: Critical for automotive (base model, luxury model, left-hand drive, right-hand drive — all sharing 80% of the PCB design)
- **Wire harness integration**: Xpedition interfaces with Capital (Siemens' wire harness design tool) for vehicle-level electrical architecture
- **Functional safety (ISO 26262)**: Creepage and clearance rules for different voltage classes, safety-critical net identification, redundancy verification

#### 1.4.2 HyperLynx SI/PI/EMC Suite

**HyperLynx** provides accessible signal and power integrity analysis:

| Module | Function |
|---|---|
| **HyperLynx SI** | Transmission line analysis, IBIS simulation, eye diagram, crosstalk |
| **HyperLynx PI** | PDN impedance, decoupling capacitor optimisation, plane resonance |
| **HyperLynx DRC** | EMC rule checking (trace near board edge, return path gaps, split plane crossing) |
| **HyperLynx Thermal** | PCB thermal analysis (copper spreading, component junction temperature estimation) |
| **HyperLynx LineSim** | Pre-layout topology exploration (schematic-level what-if SI analysis) |
| **HyperLynx BoardSim** | Post-layout batch simulation of entire boards |

**Key differentiator**: HyperLynx is significantly **less expensive** than Ansys HFSS or Cadence Sigrity (typically **$10,000–$30,000/year** vs. $50,000–$100,000+), making it accessible to mid-size design teams.

---

### 1.5 Ansys SIwave + HFSS — Full-Wave Electromagnetic Simulation

**Ansys** (Canonsburg, PA) provides the gold standard for **electromagnetic (EM) simulation** in electronics design.

#### 1.5.1 HFSS — High Frequency Structure Simulator

HFSS is a **3D full-wave EM solver** based on the **Finite Element Method (FEM)**:

**Physics fundamentals**: HFSS solves Maxwell's equations in their full 3D vector form:

$$\nabla \times \vec{H} = \vec{J} + \frac{\partial \vec{D}}{\partial t}$$

$$\nabla \times \vec{E} = -\frac{\partial \vec{B}}{\partial t}$$

The FEM discretises the geometry into **tetrahedral mesh elements**, solves for the electric and magnetic field at each node, and iteratively refines the mesh until convergence (typically ΔS < 0.01 for S-parameter accuracy).

| Parameter | Specification |
|---|---|
| **Solver type** | FEM (primary), integral equation (IE-FDTD hybrid available) |
| **Frequency range** | DC to THz (typically used 1 MHz – 100 GHz for PCB/package) |
| **Mesh type** | Adaptive tetrahedral (automatic refinement) |
| **Excitations** | Wave port, lumped port, Floquet port, incident plane wave |
| **Outputs** | S-parameters, Z/Y-parameters, radiation patterns, near/far fields, SAR |
| **Domain decomposition** | MPI-based distributed solve across multiple compute nodes |
| **GPU acceleration** | NVIDIA GPU solver for 10–50× speedup on large models |
| **Typical problem sizes** | 1M – 500M+ mesh elements (with HPC) |

**Applications in PCB/package design**:
- Connector modelling (SMA, USB-C, PCIe CEM) — full 3D model including housing, contacts, and PCB launch
- Via transition analysis (impedance discontinuity of via stub, anti-pad size optimisation)
- Package modelling (wire bond, flip-chip BGA, QFN, wafer-level CSP)
- Antenna design (patch, PIFA, monopole for IoT/wireless devices on PCB)
- EMI shielding effectiveness analysis

#### 1.5.2 SIwave — Planar EM Solver

**SIwave** is optimised for **planar structures** (PCBs and IC packages):

- **Hybrid FEM + Method of Moments (MoM)** solver — much faster than full 3D HFSS for planar geometries
- **PDN (Power Distribution Network) analysis**: Impedance vs. frequency (Z11), current density, voltage drop
- **S-parameter extraction**: Extract multi-port S-parameter models for traces, vias, and connectors — export as Touchstone (`.snp`) files for circuit simulation
- **Resonance analysis**: Identify plane-pair resonance frequencies (cavity resonance between power/ground planes)
- **Near-field radiation**: Identify potential EMI radiation points on the PCB

**PDN analysis workflow**:
1. Import PCB layout (Allegro, Altium, or Xpedition format)
2. Define voltage regulator module (VRM) output impedance model and capacitor SPICE models
3. Run impedance sweep (typically 1 kHz – 10 GHz)
4. Verify Z_target < V_ripple / I_transient at all frequencies
5. Optimise: add/remove/relocate decoupling capacitors, adjust plane geometry

#### 1.5.3 Thermal Co-Simulation

Ansys enables **electro-thermal co-simulation**:
- HFSS/SIwave computes power dissipation in conductors (I²R losses, dielectric losses)
- Results feed into **Ansys Icepak** (CFD thermal solver) for temperature distribution
- Temperature-dependent material properties (resistivity increases ~0.39%/°C for copper) feed back to EM solver
- Critical for high-current designs (EV inverter bus bars, 5G antenna arrays, power converters)

#### 1.5.4 Licensing and Cost

| License Type | Approximate Cost (USD/year) |
|---|---|
| HFSS (single seat) | $50,000–$80,000 |
| SIwave (single seat) | $30,000–$50,000 |
| Ansys Electronics Desktop bundle (HFSS + SIwave + Q3D + Circuit) | $80,000–$120,000 |
| HPC packs (additional solve cores) | $10,000–$30,000 per pack |
| Enterprise agreement (unlimited users) | $500,000–$2M+ |

---

### 1.6 Cadence Clarity / Sigrity — SI/PI Ecosystem

#### 1.6.1 Clarity 3D Solver

**Cadence Clarity 3D Solver** uses a **distributed finite element method**:

- **Near-linear scalability** across compute cores (unlike traditional FEM, which scales sub-linearly)
- 10× faster than HFSS for comparable accuracy on PCB/package structures (Cadence benchmark claims)
- Directly invoked from within Allegro or Sigrity — no geometry export/import needed
- **Applications**: High-speed connector modelling, via array analysis, package co-simulation

#### 1.6.2 Sigrity Tool Suite

| Tool | Function | Key Metric |
|---|---|---|
| **PowerDC** | DC IR drop analysis | Voltage drop (mV), current density (A/mm²) |
| **PowerSI** | AC impedance analysis (frequency domain) | Z11 (Ω) vs. frequency (Hz) |
| **SystemSI** | Multi-board, multi-chip SI co-simulation | Channel eye diagram (dB, ps) |
| **XtractIM** | Interconnect model extraction (RLCG matrices) | Resistance (Ω), inductance (nH), capacitance (pF) |
| **OptimizePI** | Automated decoupling capacitor optimisation | Number, value, and placement of capacitors |
| **Broadband SPICE** | Convert S-parameters to broadband SPICE models | SPICE-compatible subcircuit netlist |

**PowerDC** is essential for modern PCBs with **sub-1V core voltages** (e.g., 0.75V for mobile processors):
- At 0.75V core and 50A peak current, even **10 mΩ of trace resistance** causes 500 mV drop — 67% of the supply!
- PowerDC maps current density across the PCB plane, identifies hot spots, and guides copper thickening or plane shape optimisation

**SystemSI** is critical for **SerDes link analysis**:
- Models the entire channel: TX die → package → PCB trace → connector → backplane trace → connector → PCB trace → package → RX die
- Supports IBIS-AMI models for TX equalisation (FFE) and RX equalisation (CTLE, DFE)
- Generates eye diagrams with BER contours (e.g., 10⁻¹² BER eye for PCIe Gen5 at 32 GT/s)

---

### 1.7 LTspice / ngspice — Free Circuit Simulation

#### 1.7.1 LTspice (Analog Devices)

**LTspice** (formerly Linear Technology SPICE) is the most widely used **free SPICE simulator**:

- **Developer**: Analog Devices (acquired Linear Technology in 2017 for $14.8B)
- **Platforms**: Windows, macOS
- **Core engine**: Proprietary modified SPICE3, optimised for switching regulator simulation
- **Key strengths**:
  - Extensive library of Analog Devices/Linear Technology component models (op-amps, voltage regulators, switches, diodes)
  - Extremely fast transient simulation (custom sparse matrix solver)
  - Waveform viewer with FFT, parametric sweep, Monte Carlo analysis
  - No node count or component limits
  - `.meas` directives for automated measurement extraction

**Typical use case**: Validate power supply design before PCB layout — simulate a buck converter (e.g., LT8610) with realistic input/output capacitors, inductor DCR, PCB trace resistance, and load step transient.

#### 1.7.2 ngspice (Open Source)

**ngspice** is the open-source successor to Berkeley SPICE:

- **Core**: SPICE3f5 + XSPICE (mixed-signal, behavioural modelling) + CIDER (device-level simulation)
- **Platforms**: Windows, Linux, macOS (command-line + GUI via external frontends)
- **Features**:
  - Berkeley SPICE3f5 compatibility (`.dc`, `.ac`, `.tran`, `.noise`, `.op`)
  - XSPICE code models: digital logic gates, A/D and D/A converters, arbitrary behavioural blocks
  - CIDER: Numerical device simulation (solve Poisson + drift-diffusion equations for custom devices)
  - PSS (Periodic Steady-State) analysis for oscillator and PLL design
  - Scripting via `nutmeg` language or external Python control

- **KiCad integration**: ngspice serves as the simulation engine for KiCad's built-in simulator, with schematic annotation directly driving the netlist

**IBIS Model Simulation**: Both LTspice and ngspice can import **IBIS (Input/Output Buffer Information Specification)** models to simulate I/O driver and receiver behaviour for signal integrity validation at the circuit level, complementing full-wave EM analysis.

---

## 2. VLSI Design & HDL — Chip Design Methodology

Very Large Scale Integration (VLSI) design transforms algorithmic descriptions of digital functions into physical silicon. This section covers the complete **RTL-to-GDSII** flow — the industry-standard methodology for designing chips containing billions of transistors.

### 2.1 RTL Design — Register Transfer Level

#### 2.1.1 Hardware Description Languages

**RTL (Register Transfer Level)** is the abstraction layer where designers describe hardware behaviour in terms of registers, combinational logic, and clock-driven state machines.

| Language | Standard | Key Features | Primary Use |
|---|---|---|---|
| **Verilog** | IEEE 1364-2005 | C-like syntax, widely used in industry | ASIC & FPGA design |
| **SystemVerilog** | IEEE 1800-2017 | Superset of Verilog: classes, interfaces, assertions, constrained random, coverage | Design + Verification |
| **VHDL** | IEEE 1076-2019 | Ada-like syntax, strong typing, concurrent & sequential statements | Aerospace, defence, European ASIC |

**SystemVerilog** has become the dominant language, combining design (synthesisable RTL) and verification (testbench, UVM methodology) in a single language:

```systemverilog
// Example: Parameterised FIFO in SystemVerilog
module sync_fifo #(
    parameter int DATA_WIDTH = 8,
    parameter int DEPTH      = 16,
    parameter int ADDR_WIDTH = $clog2(DEPTH)
)(
    input  logic                  clk, rst_n,
    input  logic                  wr_en, rd_en,
    input  logic [DATA_WIDTH-1:0] wr_data,
    output logic [DATA_WIDTH-1:0] rd_data,
    output logic                  full, empty
);
    logic [DATA_WIDTH-1:0] mem [0:DEPTH-1];
    logic [ADDR_WIDTH:0]   wr_ptr, rd_ptr; // Extra bit for full/empty detection

    assign full  = (wr_ptr[ADDR_WIDTH] != rd_ptr[ADDR_WIDTH]) &&
                   (wr_ptr[ADDR_WIDTH-1:0] == rd_ptr[ADDR_WIDTH-1:0]);
    assign empty = (wr_ptr == rd_ptr);

    always_ff @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            wr_ptr <= '0;
            rd_ptr <= '0;
        end else begin
            if (wr_en && !full) begin
                mem[wr_ptr[ADDR_WIDTH-1:0]] <= wr_data;
                wr_ptr <= wr_ptr + 1;
            end
            if (rd_en && !empty) begin
                rd_data <= mem[rd_ptr[ADDR_WIDTH-1:0]];
                rd_ptr <= rd_ptr + 1;
            end
        end
    end
endmodule
```

#### 2.1.2 Synthesis Flow

Synthesis converts RTL into a **gate-level netlist** using a target technology library:

```
RTL (Verilog/SystemVerilog/VHDL)
        │
        ▼
┌─────────────────┐
│   Elaboration    │  ← Parse HDL, resolve parameters, generate hierarchy
└────────┬────────┘
         ▼
┌─────────────────┐
│ Logic Synthesis  │  ← Convert RTL to generic logic gates (AND, OR, MUX, FF)
└────────┬────────┘
         ▼
┌─────────────────┐
│ Logic            │  ← Boolean optimisation, common sub-expression elimination,
│ Optimisation     │    resource sharing, retiming, register balancing
└────────┬────────┘
         ▼
┌──────────────────┐
│ Technology        │  ← Map generic gates to standard cells from the PDK
│ Mapping          │     (e.g., NAND2X1, DFFQX2, BUFX4 from TSMC 5nm library)
└────────┬─────────┘
         ▼
┌─────────────────┐
│ Gate-Level       │  ← Optimised netlist of standard cells + timing/area/power
│ Netlist          │     reports
└─────────────────┘
```

**Synthesis tools**:

| Tool | Vendor | Notes |
|---|---|---|
| **Design Compiler (DC)** | Synopsys | Industry standard for ASIC synthesis; DC Ultra for advanced optimisation; DC Graphical (DCG) for physical-aware synthesis |
| **Genus** | Cadence | Competitor to DC; strong in low-power synthesis (multi-Vth, power gating) |
| **Yosys** | Open source | Free synthesis tool supporting Verilog; used in OpenLane flow; targets both ASIC (via ABC) and FPGA |

#### 2.1.3 Timing Constraints — SDC Format

**SDC (Synopsys Design Constraints)** is the industry-standard format for timing constraints:

```tcl
# Clock definition
create_clock -name sys_clk -period 2.0 [get_ports clk]   ;# 500 MHz clock, 2 ns period

# Clock uncertainty (jitter + skew)
set_clock_uncertainty -setup 0.15 [get_clocks sys_clk]
set_clock_uncertainty -hold  0.05 [get_clocks sys_clk]

# Input delay (time from clock edge to valid data at input port)
set_input_delay -clock sys_clk -max 0.8 [get_ports data_in*]
set_input_delay -clock sys_clk -min 0.2 [get_ports data_in*]

# Output delay
set_output_delay -clock sys_clk -max 0.6 [get_ports data_out*]

# False paths (paths that don't need timing)
set_false_path -from [get_clocks clk_a] -to [get_clocks clk_b]

# Multi-cycle paths
set_multicycle_path 2 -setup -from [get_pins mul_reg/Q] -to [get_pins result_reg/D]
```

#### 2.1.4 Clock Domain Crossing (CDC) Analysis

**CDC** is one of the most critical and bug-prone aspects of digital design. When a signal crosses from one clock domain to another, metastability can occur:

**Metastability physics**: When a flip-flop samples a signal near its setup/hold window, the output can enter a metastable state — a voltage between logic 0 and logic 1 — that persists for a random time before resolving. The probability of remaining metastable for time t is:

$$P(t_{resolve} > t) = \frac{T_0}{T_{clk}} \cdot e^{-t/\tau}$$

where T₀ is the metastability window, T_clk is the clock period, and τ is the resolution time constant (technology-dependent, typically 20–50 ps for modern processes).

**CDC synchronisation techniques**:

| Technique | Use Case | Latency |
|---|---|---|
| **2-FF synchroniser** | Single-bit signals (level or pulse) | 2 clock cycles |
| **3-FF synchroniser** | Very high clock frequencies (>1 GHz) | 3 clock cycles |
| **Gray-code FIFO** | Multi-bit data transfer, different frequencies | Depth-dependent |
| **Handshake (req/ack)** | Infrequent multi-bit transfers | 4–6 clock cycles |
| **MUX-based synchroniser** | Multi-bit control registers | 2–3 clock cycles |

**CDC verification tools**: Synopsys **SpyGlass CDC**, Cadence **Conformal CDC**, Siemens **Questa CDC** — these perform structural analysis of the RTL to identify unsynchronised domain crossings, missing synchronisers, and data coherency violations.

---

### 2.2 Physical Design Flow — From Netlist to Silicon

Physical design transforms the gate-level netlist into a **GDSII** (or OASIS) layout file that defines the exact geometric shapes to be fabricated on silicon. This is the most complex and compute-intensive phase of chip design.

#### 2.2.1 Floorplanning

**Floorplanning** defines the chip's spatial organisation:

- **Die size estimation**: Total standard cell area (from synthesis) × utilisation factor (typically 60–80%) + macro area + I/O ring area
- **Macro placement**: Position hard macros (SRAM, ROM, analog blocks, PLLs) — driven by data flow, timing, and power grid topology
- **I/O planning**: Assign I/O pads to the die periphery (wire-bond) or bump map (flip-chip); must match package substrate routing
- **Power grid planning**: Define VDD/VSS ring (around die periphery), VDD/VSS stripes (vertical and horizontal mesh), and via stacks connecting all metal layers
- **Blockage placement**: Define routing and placement blockages around macros (halo/keep-out regions)

**Power grid design** is critical for IR drop performance:

```
Top Metal (e.g., M12, M13)  ←  Thick metal for low-resistance global distribution
         │ vias
Middle Metals (M6–M11)      ←  Mesh of horizontal and vertical stripes
         │ vias  
Lower Metals (M1–M5)        ←  Rails (VDD/VSS) in standard cell rows
         │ contacts
Standard Cells              ←  Connect to rail taps
```

#### 2.2.2 Placement

**Standard cell placement** positions millions to billions of cells:

1. **Global placement**: Coarse placement using analytical methods (quadratic wirelength minimisation) — cells may overlap
2. **Legalisation**: Snap cells to the placement grid (row-based, aligned to standard cell height), resolve overlaps
3. **Detailed placement**: Local optimisation — swap adjacent cells, mirror cells, insert buffers — to minimise wirelength and improve timing

**Placement objectives** (multi-objective optimisation):
- **Wirelength** (half-perimeter wirelength, HPWL): shorter wires → less delay, less power
- **Timing**: Place cells on critical paths closer together
- **Congestion**: Avoid over-concentrating cells in regions with limited routing resources
- **Power**: Place high-switching cells near power stripes; cluster related cells to reduce dynamic power

**Tools**: Synopsys **IC Compiler II (ICC2)**, Cadence **Innovus Implementation System**

#### 2.2.3 Clock Tree Synthesis (CTS)

CTS builds a balanced distribution network to deliver the clock signal to all sequential elements with minimum skew:

| Topology | Description | Skew | Power | Use Case |
|---|---|---|---|---|
| **H-tree** | Balanced binary tree, symmetric branching | Excellent (< 50 ps) | Moderate | ASIC, structured designs |
| **Mesh** | Grid of clock lines, multiple driver points | Very low (< 20 ps) | High | High-performance processors |
| **Fishbone** | Trunk + ribs structure | Good | Lower than mesh | Moderate-performance designs |
| **Useful skew** | Intentionally unbalanced — borrow time from slack-rich paths to help timing-critical paths | Controlled | N/A | Timing closure optimisation |

**CTS steps**:
1. Identify clock sinks (clock pins of all flip-flops, latches, clock gating cells)
2. Build balanced tree using buffer/inverter insertion
3. Add clock gating cells (ICG — Integrated Clock Gating) to reduce dynamic power
4. Optimise for skew target (typically < 100 ps for multi-GHz designs)
5. Verify clock tree: skew report, transition time (slew), insertion delay, clock tree DRC

#### 2.2.4 Routing

Routing creates the physical metal connections between cells:

**Global routing**: Divide the chip into rectangular tiles (GCells); assign each net to a sequence of GCells, forming a coarse route
**Detailed routing**: Within each GCell, assign exact metal tracks and vias for each net segment

| Routing Aspect | Details |
|---|---|
| **Metal layers** | Modern chips use 10–17 metal layers (e.g., TSMC N5: 13 metal layers) |
| **Preferred direction** | Alternating H/V per metal layer (M1 vertical, M2 horizontal, M3 vertical, ...) |
| **Track pitch** | TSMC N5: M1 pitch = 28 nm, M2 pitch = 36 nm |
| **Via types** | Single-cut and multi-cut vias (redundant vias for yield improvement) |
| **Timing-driven** | Router prioritises critical nets, may detour non-critical nets |
| **DRC-clean** | Router ensures all metal shapes meet design rules (width, spacing, enclosure) |
| **Antenna fixing** | Insert diode cells or route jumpers to fix antenna rule violations |
| **Shielding** | Critical signals (e.g., clock, analog) may be routed with ground shields on adjacent tracks |

#### 2.2.5 Signoff Checks

Before tapeout (sending GDSII to the foundry), extensive signoff is required:

| Check | Tool | What It Verifies |
|---|---|---|
| **Static Timing Analysis (STA)** | PrimeTime, Tempus | All paths meet setup/hold timing |
| **Design Rule Check (DRC)** | Calibre, IC Validator, Pegasus | All shapes meet foundry manufacturing rules |
| **Layout vs. Schematic (LVS)** | Calibre, IC Validator, Pegasus | Physical layout matches the netlist |
| **Antenna Check** | Calibre, IC Validator | No antenna violations (charge build-up during plasma etch) |
| **IR Drop** | PrimePower, Voltus | Voltage drop within limits (< 5–10% of VDD) |
| **Electromigration (EM)** | PrimePower, Voltus | Current density within reliability limits |
| **Metal Density** | Calibre | Metal fill rules met (20–80% density per layer) |
| **Formal Equivalence** | Formality, Conformal | Gate netlist functionally matches RTL |

---

### 2.3 Static Timing Analysis (STA) — In Depth

STA is a **mathematical verification method** (not simulation-based) that checks whether all timing constraints are met for all paths in the design, across all operating conditions.

#### 2.3.1 Setup and Hold Time

**Setup time (T_setup)**: The minimum time before the clock edge that data must be stable at the flip-flop input.

**Hold time (T_hold)**: The minimum time after the clock edge that data must remain stable.

**Setup slack**:
```
Slack_setup = T_clk + T_skew - T_comb - T_setup - T_uncertainty
```
where:
- T_clk = clock period
- T_skew = clock skew (positive if capture clock arrives later)
- T_comb = combinational delay (launch FF → capture FF)
- T_setup = capture FF setup requirement
- T_uncertainty = clock uncertainty (jitter + margin)

**Setup slack must be ≥ 0** (positive slack = timing met; negative slack = timing violation).

**Hold slack**:
```
Slack_hold = T_comb + T_hold_margin - T_hold - T_skew_hold
```

**Hold slack must also be ≥ 0**.

#### 2.3.2 Multi-Corner Multi-Mode (MCMM)

Real chips operate across a range of conditions. STA must verify timing at **all relevant corners**:

| Corner | Voltage | Temperature | Process | Purpose |
|---|---|---|---|---|
| **SS (Slow-Slow)** | Low (e.g., 0.72V) | High (125°C) | Slow transistors | Setup (worst-case delay) |
| **FF (Fast-Fast)** | High (e.g., 0.88V) | Low (-40°C) | Fast transistors | Hold (best-case delay) |
| **TT (Typical-Typical)** | Nominal (0.80V) | 25°C | Typical | Nominal performance |
| **SF (Slow-Fast)** | Low | Low | Slow NMOS, Fast PMOS | Skew-sensitive paths |
| **FS (Fast-Slow)** | High | High | Fast NMOS, Slow PMOS | Skew-sensitive paths |

**Modes**: Different functional modes (e.g., normal operation, test mode, low-power mode) may have different clock frequencies and active paths. MCMM analyses all combinations.

A modern SoC signoff may involve **100+ corner-mode combinations**.

#### 2.3.3 On-Chip Variation (OCV, AOCV, POCV)

Manufacturing variation causes transistors on the **same die** to have different delays:

| Model | Description | Accuracy | Runtime |
|---|---|---|---|
| **OCV (flat derate)** | Apply fixed ±X% derate to all cells (e.g., +10% for data path, -10% for clock path in setup analysis) | Conservative (pessimistic) | Fast |
| **AOCV (Advanced OCV)** | Derate depends on path depth (longer paths → more averaging → less variation) and distance | Moderate | Moderate |
| **POCV (Parametric OCV)** | Statistical: each cell has a mean delay and σ; path delay variance = sum of cell variances (RSS) | High accuracy | Slower |

**POCV** is now standard for advanced nodes (7nm and below), as flat OCV margins become prohibitively pessimistic, leaving too much performance on the table.

**Tools**: Synopsys **PrimeTime** (industry standard STA), Cadence **Tempus Timing Signoff Solution**

---

### 2.4 Power Analysis — Dynamic, Static, and Reliability

#### 2.4.1 Dynamic Power

Dynamic power has two components:

**Switching power**:
$$P_{switch} = \alpha \cdot C_L \cdot V_{DD}^2 \cdot f_{clk}$$

where:
- α = switching activity factor (probability of 0→1 or 1→0 transition per clock cycle, typically 0.1–0.3)
- C_L = load capacitance (wire + gate input capacitance)
- V_DD = supply voltage
- f_clk = clock frequency

**Short-circuit power**: During switching, both PMOS and NMOS are momentarily ON, creating a direct path from VDD to VSS. This contributes 10–15% of total dynamic power.

**Clock power**: The clock tree toggles every cycle (α = 1.0), making it the single largest consumer of dynamic power — typically **30–50% of total chip dynamic power**. Hence the importance of clock gating.

#### 2.4.2 Static Power (Leakage)

At advanced nodes (≤14nm), leakage power equals or exceeds dynamic power:

| Leakage Mechanism | Description | Dependence |
|---|---|---|
| **Sub-threshold leakage** | Current flowing when V_GS < V_th (transistor "off" but not perfectly) | Exponential with V_th and temperature |
| **Gate tunnelling leakage** | Quantum-mechanical tunnelling through the ultra-thin gate oxide (< 2 nm SiO₂ equivalent) | Exponential with oxide thickness |
| **GIDL (Gate-Induced Drain Leakage)** | Band-to-band tunnelling at gate-drain overlap | Significant at low V_th |
| **Junction leakage** | Reverse-biased p-n junction current | Temperature-dependent |

**Multi-Vth design**: Foundries offer cells in multiple threshold voltages:

| Cell Type | V_th | Speed | Leakage | Usage |
|---|---|---|---|---|
| **LVT (Low-Vth)** | Low | Fast | High | Critical timing paths (5–15% of cells) |
| **SVT (Standard-Vth)** | Medium | Medium | Medium | General logic (50–70% of cells) |
| **HVT (High-Vth)** | High | Slow | Low | Non-critical paths, always-on logic (20–40% of cells) |
| **ULVT (Ultra-Low-Vth)** | Very low | Very fast | Very high | Most critical paths (< 5%) |

#### 2.4.3 IR Drop Analysis

**Static IR drop**: Resistive voltage drop in the power grid under average current draw.
$$\Delta V = I_{avg} \times R_{grid}$$

**Dynamic IR drop**: Transient voltage drop caused by sudden current surges (e.g., large block switching simultaneously). Much worse than static — can cause **5–15% VDD droop** for tens of nanoseconds.

**Impact**: IR drop reduces the effective VDD at the standard cell, slowing it down. If VDD drops below the critical threshold, the cell may malfunction (setup violation or even functional failure).

#### 2.4.4 Electromigration (EM)

EM is the gradual displacement of metal atoms due to momentum transfer from conducting electrons. At high current densities, this causes **void formation** (open circuit) or **hillock formation** (short circuit).

**Black's Equation** (predicting Mean Time To Failure):
$$MTTF = A \cdot J^{-n} \cdot e^{E_a / kT}$$

where:
- A = empirical constant
- J = current density (A/cm²)
- n = current density exponent (typically 1–2)
- E_a = activation energy (0.7–0.9 eV for Cu, ~0.5 eV for Al)
- k = Boltzmann constant (8.617 × 10⁻⁵ eV/K)
- T = absolute temperature (K)

**EM limits** (foundry-specified):

| Metal Layer | Typical EM Limit (DC) | Typical EM Limit (AC, bipolar) |
|---|---|---|
| M1 (thin) | 1–2 MA/cm² | 5–10 MA/cm² |
| Upper metals (thick) | 2–5 MA/cm² | 10–20 MA/cm² |
| Via | 0.5–1 MA/cm² | 2–5 MA/cm² |

AC (bidirectional) current has a higher EM limit than DC because reverse current partially heals void formation.

#### 2.4.5 Power Reduction Techniques

| Technique | Power Reduction | Implementation |
|---|---|---|
| **Clock gating** | 20–40% dynamic | AND/OR/latch-based gating cells (ICG) |
| **Multi-Vth** | 30–50% leakage | Synthesis-driven Vth assignment |
| **Power gating** | 80–95% leakage (gated blocks) | Header/footer MTCMOS switches, isolation cells, retention registers |
| **DVFS** | 50–80% dynamic + leakage | Multiple voltage/frequency operating points, software-controlled |
| **Operand isolation** | 10–20% dynamic | Gate off inputs to idle functional units |
| **Memory shutdown** | 70–90% memory leakage | SRAM periphery power gating + data retention or save/restore |
| **Substrate biasing** | 20–40% leakage | Reverse body bias (RBB) to increase V_th in idle mode |

**Tools**: Synopsys **PrimePower** (sign-off dynamic and leakage power analysis), Cadence **Voltus** (IR drop, EM, power analysis)

---

### 2.5 DRC / LVS — Physical Verification

#### 2.5.1 Design Rule Check (DRC)

DRC verifies that the physical layout complies with the foundry's manufacturing rules:

| Rule Category | Examples | Typical Value (5nm) |
|---|---|---|
| **Minimum width** | Metal line minimum width | 14–20 nm |
| **Minimum spacing** | Metal-to-metal spacing (same layer) | 14–22 nm |
| **Enclosure** | Via must be enclosed by metal on all sides | 5–10 nm |
| **End-of-line (EOL)** | Extra spacing at line ends (pattern collapse risk) | 20–40 nm |
| **Density** | Minimum and maximum metal density per defined window | 20–80% |
| **Antenna ratio** | Max (metal area / gate oxide area) connected to a gate during fabrication | 400:1 typical |
| **Via enclosure** | Metal must extend beyond via edge | 5–15 nm per side |
| **Cut (via) spacing** | Minimum distance between vias on the same layer | 25–50 nm |

At advanced nodes, the number of DRC rules exceeds **10,000** (TSMC N5 DRC rule deck contains ~15,000 rules).

#### 2.5.2 Layout vs. Schematic (LVS)

LVS extracts a netlist from the physical layout and compares it to the schematic (or gate-level netlist):

1. **Device extraction**: Identify transistors (NMOS, PMOS), resistors, capacitors from the layout geometry
2. **Net extraction**: Trace connectivity through metal layers and vias
3. **Comparison**: Match extracted devices and nets against the reference netlist
4. **Report**: Mismatches (extra devices, missing devices, shorted nets, open nets) flagged for correction

#### 2.5.3 Antenna Check

During plasma-based etch steps, metal interconnects act as antennas, collecting charge. If a long metal line is connected to a gate oxide (before the full circuit is connected), the accumulated charge can exceed the oxide breakdown voltage, **permanently damaging the transistor**.

**Mitigation**:
- Insert **protection diodes** (reverse-biased to substrate) near gate connections — they discharge accumulated charge
- Route **metal jumpers** (break long antenna on one layer, continue on another via an upper layer) to reduce the antenna ratio at each step
- Foundry provides **antenna ratio limits** for each metal and via layer

#### 2.5.4 Density Rules and Metal Fill

Foundries require metal density within **20–80%** per layer per window (typically 50 µm × 50 µm):

- **Minimum density**: Prevents dishing during CMP (Chemical Mechanical Polishing) — if a region has too little metal, the oxide polishes unevenly
- **Maximum density**: Prevents excessive pattern density that affects etch uniformity
- **Fill insertion**: Automated tools insert **dummy metal fill** (non-functional metal shapes) in empty regions to meet density targets
- Fill shapes must obey their own spacing rules (fill-to-signal, fill-to-fill)

**Tools**: Siemens **Calibre** (dominant market leader, ~70% market share for physical verification), Synopsys **IC Validator**, Cadence **Pegasus**

---

### 2.6 FPGA Prototyping — Hardware Validation Before Tapeout

#### 2.6.1 FPGA Design Flow

```
RTL (Verilog/SystemVerilog)
        │
        ▼
┌────────────────┐
│   Synthesis     │  ← Map RTL to FPGA primitives (LUTs, FFs, BRAMs, DSPs)
└───────┬────────┘
        ▼
┌─────────────────┐
│  Implementation  │  ← Place & Route on FPGA fabric
│  (Place & Route) │
└───────┬─────────┘
        ▼
┌─────────────────┐
│   Timing         │  ← Verify all paths meet timing at target frequency
│   Analysis       │
└───────┬─────────┘
        ▼
┌─────────────────┐
│   Bitstream      │  ← Generate configuration bitstream
│   Generation     │
└───────┬─────────┘
        ▼
┌─────────────────┐
│   FPGA           │  ← Download bitstream to FPGA device
│   Configuration  │
└─────────────────┘
```

#### 2.6.2 Tools and FPGA Families

| Vendor | Tool | Key FPGA Families (2025) | Max Logic Cells | Notable Features |
|---|---|---|---|---|
| **AMD (Xilinx)** | Vivado Design Suite | **Versal Premium/AI Core** | 4M+ LUTs | AI Engine (INT8/FP16), 400G Ethernet, PCIe Gen5, HBM2e |
| | | **UltraScale+** | 2.5M LUTs | High-performance, mature, widely available |
| | | **Artix/Kintex/Virtex** | Various | Cost-optimised to high-performance range |
| **Intel (Altera)** | Quartus Prime | **Agilex 7/Agilex 5** | 2.6M ALMs | CXL support, PCIe Gen5, HBM2e |
| | | **Stratix 10** | 5.5M LEs | Highest density (Intel 14nm tri-gate) |
| | | **Cyclone/MAX** | Low-mid | Cost-optimised, low power |
| **Lattice** | Lattice Radiant | **CertusPro-NX, CrossLink-NX** | 100K LUTs | Ultra-low power, small form factor |
| **Microchip** | Libero SoC | **PolarFire SoC** | 460K LEs | RISC-V hard processor, radiation-tolerant variants |

#### 2.6.3 FPGA-Based Emulation Platforms

For chips too large for a single FPGA (multi-billion gates), **emulation platforms** use arrays of FPGAs:

| Platform | Vendor | Capacity | Speed | Use Case |
|---|---|---|---|---|
| **ZeBu Server 5** | Synopsys | Up to 38B gates | ~10 MHz | Pre-silicon software development, SoC verification |
| **Palladium Z3** | Cadence | Up to 32B gates | ~10 MHz | Hardware/software co-verification, power estimation |
| **Veloce Strato V** | Siemens | Up to 15B gates | ~5 MHz | Automotive, networking SoC validation |
| **HAPS-100** | Synopsys | Up to 4B gates | ~30–100 MHz | FPGA prototyping (higher speed, smaller designs) |

**Cost**: Emulation platforms cost **$1M–$10M+** per system; emulation time is billed at **$50–$200/hour** internally at semiconductor companies.

---

### 2.7 Open-Source EDA — Democratising Chip Design

#### 2.7.1 OpenROAD — RTL to GDSII

**OpenROAD** (Open-source Real-time Optimised ASIC Design) is a DARPA-funded project providing a complete open-source physical design flow:

| Component | Function |
|---|---|
| **Yosys** | RTL synthesis (Verilog → netlist) |
| **ABC** | Logic optimisation and technology mapping |
| **OpenSTA** | Static timing analysis |
| **RePlAce** | Global placement (analytical placer) |
| **TritonCTS** | Clock tree synthesis |
| **FastRoute** | Global routing |
| **TritonRoute** | Detailed routing |
| **Magic** | DRC, LVS, extraction |
| **KLayout** | Layout viewer and DRC |

#### 2.7.2 OpenLane — Automated Flow

**OpenLane** (originally by efabless, now open community) wraps OpenROAD tools into an **automated, push-button RTL-to-GDSII flow**:

```bash
# Run OpenLane flow
flow.tcl -design my_design -tag run_001 \
  -config_file config.json
```

**Config example** (simplified):
```json
{
    "DESIGN_NAME": "my_soc",
    "VERILOG_FILES": "dir::src/*.v",
    "CLOCK_PORT": "clk",
    "CLOCK_PERIOD": 20.0,
    "FP_CORE_UTIL": 50,
    "PL_TARGET_DENSITY": 0.6,
    "PDK": "sky130A"
}
```

#### 2.7.3 Free PDKs (Process Design Kits)

| PDK | Node | Technology | Foundry | Availability |
|---|---|---|---|---|
| **SkyWater SKY130** | 130 nm | CMOS (5 metal) | SkyWater Technology | Free, open (Google partnership) |
| **GlobalFoundries GF180MCU** | 180 nm | CMOS (5 metal, MiM caps, MOS varactors) | GlobalFoundries | Free, open |
| **IHP SG13G2** | 130 nm | BiCMOS SiGe (fT = 350 GHz) | IHP Microelectronics | Free, open |
| **TSMC (via universities)** | 28 nm, 16 nm, 7 nm | CMOS | TSMC | NDA-restricted, university access |

#### 2.7.4 Tiny Tapeout Program

**Tiny Tapeout** (tinytapeout.com) democratises chip fabrication:

- **Cost**: ~$100–$300 per design slot (shared shuttle)
- **Process**: SkyWater 130nm or GF180nm via efabless/Chipignite
- **Design area**: Small tile (~160 µm × 100 µm, ~1,000 standard cells)
- **Flow**: Submit Verilog → OpenLane automated synthesis/PnR → GDSII → fabrication → receive packaged ICs in ~6 months
- **Educational impact**: Enables university courses where students design and receive their own silicon chips
- As of 2025, **thousands of designs** have been submitted across dozens of shuttle runs

---

## 3. AI/ML in PCB & Chip Manufacturing — 2025-26 Frontier

Artificial intelligence and machine learning are transforming electronics manufacturing from a rule-based, human-intensive process into a data-driven, increasingly autonomous one. This section surveys the cutting-edge applications as of 2025–2026.

### 3.1 AI-Powered Automated Optical Inspection (AOI)

#### 3.1.1 The Problem: False Calls

Traditional AOI uses **template matching** and **rule-based algorithms** (golden board comparison):
- Compare each inspected board image to a reference image
- Flag pixels/regions that differ beyond a threshold

This approach suffers from **high false-call rates** (15–30% of flagged "defects" are actually acceptable variations due to solder reflectivity, lighting angle, component colour variation). Each false call requires **manual review** by an operator, consuming 2–5 seconds per call — at 1,000+ false calls per hour on a high-volume line, this creates a massive productivity bottleneck.

#### 3.1.2 CNN-Based Defect Classification

Modern AI-AOI uses **Convolutional Neural Networks (CNNs)** to classify each flagged region:

| Architecture | Inference Speed | Accuracy | Deployment |
|---|---|---|---|
| **ResNet-50** | ~5 ms/image (GPU) | 98–99% | Server-side classification |
| **YOLOv8** | ~2 ms/image (GPU) | 97–98% | Real-time on-line detection |
| **EfficientNet-B4** | ~8 ms/image (GPU) | 99%+ | High-accuracy re-inspection |
| **MobileNetV3** | ~1 ms/image (edge NPU) | 95–97% | Edge deployment on inspection machine |

**Defect taxonomy** (IPC-A-610 based):

| Defect Class | Description | AI Detection Rate |
|---|---|---|
| **Solder bridge** | Unintended solder connection between adjacent pads | >99% |
| **Open joint** | Insufficient or missing solder on a pad | 97–99% |
| **Missing component** | Component absent from its designated location | >99.5% |
| **Wrong component** | Incorrect part placed (detected via marking/size) | 95–98% |
| **Tombstone** | Component stands up on one end (Manhattan effect) | >99% |
| **Insufficient solder** | Solder present but below minimum fillet criteria | 94–97% |
| **Excess solder** | Too much solder (potential bridging risk) | 96–98% |
| **Polarity reversal** | Component placed 180° rotated (capacitor, LED, diode) | 93–96% |
| **Component shift** | Component offset from ideal position beyond tolerance | 95–98% |

#### 3.1.3 Training Pipeline

```
Data Collection (millions of board images from AOI cameras)
        │
        ▼
Annotation (human experts label defect type and bounding box)
        │
        ▼
Data Augmentation (rotation, brightness, contrast, noise injection,
                    synthetic defect generation via GANs)
        │
        ▼
Model Training (transfer learning from ImageNet pre-trained weights,
                fine-tune on PCB defect dataset, ~50-200 epochs)
        │
        ▼
Validation (holdout test set, per-class precision/recall/F1)
        │
        ▼
Deployment (ONNX/TensorRT export, edge GPU or NPU on AOI machine)
        │
        ▼
Continuous Learning (new defect types, model retraining with production data)
```

**Transfer learning** is critical: a new product introduction (NPI) might have only 100–500 images initially. By starting from a model pre-trained on millions of images from similar products, acceptable accuracy (>95%) is achieved with minimal new data.

#### 3.1.4 Edge AI Deployment

Modern AOI machines embed **edge AI processors**:

| Platform | Provider | Performance | Power |
|---|---|---|---|
| NVIDIA Jetson AGX Orin | NVIDIA | 275 INT8 TOPS | 60W |
| Intel Movidius Myriad X | Intel | 4 TOPS | 2W |
| Google Coral Edge TPU | Google | 4 TOPS (INT8) | 2W |
| Hailo-8 | Hailo | 26 TOPS | 2.5W |
| Custom FPGA (Xilinx Kria) | AMD | Configurable | 5–15W |

**AOI equipment manufacturers** integrating AI: Koh Young (KSMART), CyberOptics, Viscom, Mirtec, OMRON, Saki

**Result**: False-call rate reduction from **15–30% to <5%**, operator review time reduced by **60–80%**, escape rate (missed real defects) reduced to **<50 ppm**.

---

### 3.2 Generative PCB Layout — AI-Assisted Design

#### 3.2.1 Reinforcement Learning for Auto-Routing

The PCB routing problem is a **constrained optimisation** challenge:
- **State**: Current board state (placed components, partial routes, obstacles)
- **Action**: Route a net segment (choose layer, direction, via placement)
- **Reward**: Positive for DRC-clean completion, impedance match, short wirelength; negative for DRC violations, long detours, crosstalk
- **Agent**: RL agent (typically PPO — Proximal Policy Optimisation) explores routing strategies

**Google DeepMind's chip layout research** (Nature, June 2021):
- Demonstrated RL for **chip floorplanning** (macro placement)
- Agent learned placement strategies that matched or exceeded human expert performance in 6 hours
- Evaluated on Google TPU (Tensor Processing Unit) blocks
- Generated layouts with comparable or better PPA (Performance, Power, Area) to manual human placement
- Sparked both excitement and debate in the EDA community

#### 3.2.2 Commercial AI-Assisted Tools (2025)

| Tool / Platform | Developer | Capability |
|---|---|---|
| **Allegro X AI** | Cadence | AI-assisted routing, auto-spacing, constraint inference from existing designs |
| **Supa PCB** | Supa (startup) | AI-powered auto-layout from schematic — generates initial placement and routing |
| **BetaLayout AI** | BetaLayout | Cloud-based AI routing service — upload netlist, receive routed PCB |
| **Quilter** | Quilter AI | Automated PCB layout from netlists using ML, targeting >90% auto-routing success |
| **Altium AI** | Altium | AI-powered schematic review, component selection, design rule suggestion |

**Current capabilities (2025)**:
- AI can auto-route **60–90%** of nets on moderate-complexity boards (4–8 layers, <1,000 components)
- Final **10–40% still requires human refinement** (especially high-speed differential pairs, power planes, critical analog sections)
- AI placement quality approaching human quality for **digital-dominant** boards
- **Analog and mixed-signal** layout remains predominantly human-driven (nuanced current flow, thermal, and noise considerations)

---

### 3.3 Predictive Yield Modelling

#### 3.3.1 ML Pipeline

```
Process Data Collection
├── Equipment sensors (temperature, pressure, flow rate, RPM, power)
├── Metrology data (film thickness, CD, overlay, defect density)
├── Environmental data (cleanroom particle count, humidity)
└── Electrical test data (probe test, parametric test)
        │
        ▼
Feature Engineering
├── Time-series features (rolling mean, std, trend, lag features)
├── Equipment state features (chamber condition, PM cycle count)
├── Recipe features (process parameters, sequence)
└── Wafer-level features (position, slot, cassette)
        │
        ▼
Model Training
├── Random Forest (good baseline, interpretable)
├── Gradient Boosted Trees (XGBoost, LightGBM — best tabular performance)
├── Neural Networks (LSTM for time-series, Transformer for attention)
└── Ensemble methods (stacking, blending)
        │
        ▼
Prediction & Alerting
├── Yield prediction (per-wafer, per-lot)
├── Early warning (flag potential yield excursion 4–6 hours ahead)
├── Root cause analysis (SHAP values, feature importance)
└── SPC integration (add ML predictions to existing SPC charts)
```

#### 3.3.2 Reported Results

| Application | ML Method | Improvement | Source |
|---|---|---|---|
| Etch yield prediction | XGBoost | 4–6 hour early warning, 15% scrap reduction | Samsung (IEEE ASMC 2023) |
| Lithography overlay | CNN on wafer maps | 30% reduction in overlay rework | ASML (SPIE 2024) |
| Wire bond defect | Random Forest | 40% reduction in bond failures | ASE Group |
| PCB drilling quality | Gradient Boosting | 25% reduction in drill breakage | Unimicron |
| Solder paste printing | LSTM time-series | 20% reduction in print defects | Koh Young (APEX 2024) |

---

### 3.4 AI Thermal Prediction

#### 3.4.1 CNN Surrogate Models

Traditional thermal simulation (FEM/CFD) of a PCB takes **2–30 hours** per design iteration. AI surrogate models provide **100–1,000× speedup**:

**Training approach**:
1. Generate **10,000–50,000 random PCB layouts** with varying component positions, power dissipation, copper distribution, and airflow conditions
2. Run full FEM simulation (e.g., Ansys Icepak) for each — extract temperature field
3. Train a U-Net (encoder-decoder CNN) to predict the 2D/3D temperature field from the input layout
4. Inference: new layout → CNN → temperature field in **<1 second** (vs. hours for FEM)

**Accuracy**: Typical mean absolute error **<2°C** for component junction temperatures; max error **<5°C** for well-trained models.

#### 3.4.2 Physics-Informed Neural Networks (PINNs)

PINNs embed the **heat equation** directly into the neural network loss function:

$$\frac{\partial T}{\partial t} = \alpha \nabla^2 T + \frac{Q}{\rho c_p}$$

- The network learns to predict temperature (T) while satisfying the PDE as a soft constraint
- **Advantage**: Requires less training data than pure data-driven models (physics provides regularisation)
- **Application**: Thermal management during PCB layout — designer gets instant feedback on thermal impact of component placement changes

---

### 3.5 Digital Twin Manufacturing

A **digital twin** is a virtual replica of the physical manufacturing facility, updated in real time with sensor data:

#### 3.5.1 Architecture

```
Physical Factory                          Digital Twin
┌─────────────────┐                    ┌──────────────────┐
│ Machines         │ ─── IoT sensors ──→ │ Virtual Models    │
│ (etch, drill,    │   (OPC UA, MQTT)    │ (physics-based +  │
│  plating, reflow)│                     │  ML surrogate)    │
│                  │ ←── control cmds ── │                    │
│ Quality          │                     │ Optimisation       │
│ (AOI, SPC,       │ ─── defect data ──→ │ Engine (RL, MPC)  │
│  metrology)      │                     │                    │
│                  │                     │ Predictive         │
│ Environment      │ ─── temp, humidity→ │ Maintenance        │
│ (HVAC, DI water) │                     │ Analytics          │
└─────────────────┘                    └──────────────────┘
```

#### 3.5.2 Platforms and Applications

| Platform | Provider | Key Feature |
|---|---|---|
| **Xcelerator** | Siemens | Integrated digital twin from design through manufacturing; includes Tecnomatix (factory simulation) and MindSphere (IoT) |
| **ThingWorx** | PTC | IoT platform for factory connectivity; AR-enhanced operator guidance |
| **Azure Digital Twins** | Microsoft | Cloud-based twin modelling; DTDL (Digital Twin Definition Language) |
| **AWS IoT TwinMaker** | Amazon | Integration with AWS ML/analytics services |
| **NVIDIA Omniverse** | NVIDIA | Physics-accurate 3D factory simulation; robot path planning |

**Applications in PCB manufacturing**:
- **Predictive maintenance**: Predict drill bit wear (based on spindle vibration spectrum) — replace before breakage (reducing scrap by 15–25%)
- **Process parameter drift detection**: Monitor etch rate, plating thickness, lamination pressure — alert before out-of-spec production
- **Recipe optimisation**: RL agent adjusts reflow oven zone temperatures in real time to minimise thermal excursion while maintaining solder joint quality
- **Capacity planning**: Simulate production scheduling, identify bottlenecks, optimise lot dispatching

---

### 3.6 Cadence Cerebrus — AI-Driven Chip Design

**Cadence Cerebrus** is a machine learning engine that automates chip physical design optimisation:

- **Input**: Design netlist, constraints, target PPA (Performance, Power, Area)
- **Method**: Autonomous exploration of thousands of design configurations (floorplan, placement, CTS, routing parameters) using ML-guided search
- **Key capabilities**:
  - Replaces manual engineering iteration (typically 4–12 weeks of human trial-and-error)
  - Explores a much larger design space than humans can cover
  - Learns from previous design runs (transfer learning across projects)
  - Operates on the Cadence digital full flow (Genus → Innovus → Tempus → Voltus)

- **Results (reported by Cadence and customers)**:
  - **10–20% improvement in PPA** compared to manual design
  - **5–10× reduction in design closure time** (from weeks to days)
  - Adopted by NVIDIA, Samsung, MediaTek, and other major semiconductor companies

**Synopsys DSO.ai** is the competing product:
- **Design Space Optimisation AI** — similar concept: ML-guided exploration of synthesis and PnR parameter space
- Integrated with Synopsys Fusion Compiler, ICC2, PrimeTime
- Reported **20–25% PPA improvement** on some production tapeouts
- Used by Samsung for **Exynos** SoC design (reported at DAC 2022)

---

### 3.7 NLP for DFM Rules

#### 3.7.1 LLM-Assisted Design Rule Checking

**Problem**: DFM rule documents are hundreds of pages of natural language text + tables + figures. Engineers spend hours interpreting rules and translating them to EDA tool constraints.

**Emerging solutions (2025–2026)**:
- **LLM parsing**: Fine-tuned language models (e.g., GPT-4 variant, Llama 3-based) parse fabricator DFM documents and **automatically generate constraint files** (e.g., Altium design rules, Allegro constraint manager settings)
- **Natural language violation explanation**: When DRC flags a violation, instead of a cryptic error code, the LLM generates: _"The trace on Layer 3 between pads U12.A4 and R27.1 has a width of 3.2 mil, which is below the 4.0 mil minimum required for this net class (DDR4_DQ) per IPC-2221B Section 6.2 for 1 oz copper at the expected current of 200 mA."_
- **Automated DFM report generation**: From DRC results + board data, generate a human-readable report summarising all manufacturing risks, suggested fixes, and estimated yield impact
- **Conversational DFM assistant**: Engineer asks: _"Can I route a 50 Ω microstrip on layer 1 with FR-4 at 3.5 mil width?"_ → LLM calculates impedance, checks against design rules, and responds with recommendation

#### 3.7.2 Current Limitations

- Hallucination risk: LLMs may generate plausible but incorrect engineering values — **always requires human verification**
- Context window limitations for very large DFM documents (some exceed 1,000 pages)
- Lack of fine-tuned models specifically for EDA (general-purpose LLMs lack deep PCB/IC domain knowledge)
- **No commercial tool** has yet shipped a fully autonomous LLM-DFM product (as of mid-2025) — all are augmentation tools requiring engineer oversight

---

## 4. Embedded Systems — Hardware-Software Interface

Embedded systems represent the **firmware and software** that bring PCB hardware to life. This section covers the programming paradigms, operating systems, communication protocols, and power management strategies essential for modern embedded electronics.

### 4.1 Bare-Metal Programming — Direct Hardware Control

#### 4.1.1 Memory-Mapped I/O (MMIO)

In most microcontrollers (ARM Cortex-M, RISC-V, MIPS), peripherals are accessed through **memory-mapped registers** — specific memory addresses that correspond to hardware control/status registers:

```c
// STM32F4 example: Toggle LED on GPIO Port D, Pin 12
// GPIOD base address: 0x40020C00
// ODR (Output Data Register) offset: 0x14

#define GPIOD_BASE    0x40020C00UL
#define GPIOD_ODR     (*(volatile uint32_t *)(GPIOD_BASE + 0x14))
#define GPIOD_MODER   (*(volatile uint32_t *)(GPIOD_BASE + 0x00))
#define RCC_AHB1ENR   (*(volatile uint32_t *)(0x40023830UL))

void main(void) {
    // Enable GPIOD clock (RCC AHB1 peripheral clock enable register)
    RCC_AHB1ENR |= (1 << 3);   // Bit 3 = GPIOD clock enable

    // Configure PD12 as output (MODER bits [25:24] = 01)
    GPIOD_MODER &= ~(3 << 24); // Clear
    GPIOD_MODER |=  (1 << 24); // Set to output mode

    // Toggle LED
    while(1) {
        GPIOD_ODR ^= (1 << 12);  // Toggle bit 12
        for(volatile int i = 0; i < 1000000; i++); // Crude delay
    }
}
```

The `volatile` keyword is **critical** — it prevents the compiler from optimising away repeated reads/writes to hardware registers.

#### 4.1.2 Startup Code and Linker Scripts

Before `main()` executes, the processor runs **startup code**:

```
1. Reset vector executed (address 0x0000_0000 or 0x0800_0000 for STM32)
2. Stack pointer (SP) initialised from first entry of vector table
3. Program counter (PC) set to Reset_Handler address
4. Reset_Handler:
   a. Initialise .data section (copy initialised global variables from Flash to RAM)
   b. Zero .bss section (uninitialised global variables)
   c. Initialise FPU (if present)
   d. Call SystemInit() — configure clock tree (PLL, prescalers)
   e. Call __libc_init_array() — C++ static constructors (if applicable)
   f. Call main()
```

**Linker script** (GNU LD `.ld` file) defines memory layout:

```ld
/* STM32F407 memory map */
MEMORY
{
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 1024K
    RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 128K
    CCMRAM(rwx) : ORIGIN = 0x10000000, LENGTH = 64K
}

SECTIONS
{
    .isr_vector : { KEEP(*(.isr_vector)) } > FLASH
    .text       : { *(.text*) *(.rodata*) } > FLASH
    .data       : { *(.data*) } > RAM AT > FLASH
    .bss        : { *(.bss*) *(COMMON) } > RAM
    ._stack     : { . = ALIGN(8); _estack = .; } > RAM
}
```

#### 4.1.3 ARM Cortex-M Development

The ARM Cortex-M family dominates 32-bit microcontrollers:

| Core | Typical MCU | Clock Speed | Pipeline | FPU | DSP | Use Case |
|---|---|---|---|---|---|---|
| **Cortex-M0+** | STM32L0, RP2040 | 48–133 MHz | 2-stage | No | No | Ultra-low-power IoT, wearables |
| **Cortex-M3** | STM32F1, LPC1768 | 72–120 MHz | 3-stage | No | Yes | General embedded, industrial |
| **Cortex-M4F** | STM32F4, nRF52840 | 80–180 MHz | 3-stage | SP FPU | Yes | Motor control, audio, BLE |
| **Cortex-M7** | STM32H7, i.MX RT | 400–600 MHz | 6-stage | DP FPU | Yes | High-performance embedded, graphics |
| **Cortex-M33** | STM32L5, LPC55S | 100–160 MHz | 3-stage | SP FPU | Yes | Secure IoT (TrustZone-M) |
| **Cortex-M55** | New (2024–25) | 200+ MHz | — | Yes | Helium MVE | Edge AI, ML inference |
| **Cortex-M85** | New (2024–25) | 300+ MHz | — | Yes | Helium MVE | Highest-performance M-class |

#### 4.1.4 RISC-V Development

RISC-V is the **open ISA** gaining rapid adoption:

- **Cores**: SiFive E/S/U series, Andes N25F/AX65, WCH CH32V, ESP32-C3/C6 (Espressif)
- **Development tools**: GCC (riscv64-unknown-elf-gcc), LLVM/Clang, PlatformIO
- **Debug**: JTAG via OpenOCD, Segger J-Link (RISC-V support)
- **Advantage**: No licensing fees (unlike ARM), fully open specification, customisable extensions
- **2025 status**: Widely adopted in microcontrollers, emerging in application processors (SiFive P670/P870)

---

### 4.2 RTOS Fundamentals — Real-Time Operating Systems

#### 4.2.1 FreeRTOS

**FreeRTOS** (Amazon/AWS) is the most deployed RTOS worldwide (used in >40% of embedded projects per Eclipse IoT survey):

| Feature | Specification |
|---|---|
| **Kernel size** | 6–12 KB Flash, 0.5–2 KB RAM (minimal configuration) |
| **Scheduler** | Priority-based preemptive + optional time-slicing (round-robin within equal priority) |
| **Max priorities** | Configurable (typically 5–56) |
| **Task states** | Running, Ready, Blocked, Suspended |
| **Synchronisation** | Binary semaphore, counting semaphore, mutex (with priority inheritance), recursive mutex |
| **Communication** | Queues (thread-safe FIFO), stream buffers, message buffers, task notifications |
| **Memory management** | 5 schemes (heap_1 through heap_5): static-only, simple malloc, best-fit, coalescence, multi-region |
| **Tickless idle** | Low-power mode — suppress tick interrupts during idle periods |
| **Supported architectures** | ARM Cortex-M/A/R, RISC-V, x86, Xtensa, MSP430, PIC32, AVR, and 40+ others |
| **License** | MIT (fully open source, commercial use free) |

```c
// FreeRTOS example: Two tasks communicating via a queue
#include "FreeRTOS.h"
#include "task.h"
#include "queue.h"

QueueHandle_t xQueue;

void vSensorTask(void *pvParameters) {
    uint16_t adc_value;
    while(1) {
        adc_value = HAL_ADC_Read(ADC_CHANNEL_0);
        xQueueSend(xQueue, &adc_value, portMAX_DELAY);
        vTaskDelay(pdMS_TO_TICKS(100)); // 100 ms sample period
    }
}

void vProcessTask(void *pvParameters) {
    uint16_t received_value;
    while(1) {
        if(xQueueReceive(xQueue, &received_value, portMAX_DELAY) == pdPASS) {
            // Process sensor data
            float voltage = received_value * 3.3f / 4096.0f;
            // ... control logic ...
        }
    }
}

int main(void) {
    HAL_Init();
    SystemClock_Config();

    xQueue = xQueueCreate(10, sizeof(uint16_t));

    xTaskCreate(vSensorTask, "Sensor", 256, NULL, 2, NULL);  // Priority 2
    xTaskCreate(vProcessTask, "Process", 512, NULL, 3, NULL); // Priority 3 (higher)

    vTaskStartScheduler();  // Never returns
    while(1);
}
```

#### 4.2.2 Zephyr RTOS

**Zephyr** (Linux Foundation) is the fastest-growing RTOS (2020–2025):

| Feature | Specification |
|---|---|
| **Architecture** | Monolithic kernel with compile-time configurability (Kconfig) |
| **Build system** | West + CMake |
| **Device tree** | Hardware description via device tree (`.dts` files), similar to Linux |
| **Networking** | Full TCP/IP stack, Bluetooth LE (Zephyr BLE stack), Thread, Matter/CHIP, LoRaWAN, Wi-Fi, LTE-M |
| **Security** | ARM TrustZone-M support, secure boot, PSA Certified |
| **Supported boards** | 500+ boards from 70+ vendors |
| **Contributors** | Intel, Nordic Semiconductor, NXP, Synopsys, Google, Meta |
| **License** | Apache 2.0 |

#### 4.2.3 ISR Design Best Practices

**Interrupt Service Routines (ISRs)** must be designed carefully in RTOS environments:

1. **Keep ISRs short** (<10 µs for hard real-time systems):
   - Read hardware register
   - Clear interrupt flag
   - Copy data to buffer or set a flag
   - Signal a task (via semaphore or task notification) for deferred processing

2. **Deferred processing pattern**:
   ```
   ISR fires → reads data → xSemaphoreGiveFromISR() → exits
   Handler task → xSemaphoreTake() unblocks → processes data at task priority
   ```

3. **FreeRTOS ISR rules**:
   - Only call `*FromISR()` variants of API functions inside ISRs
   - Never call blocking functions (`vTaskDelay`, `xQueueReceive` with timeout) from ISRs
   - Manage interrupt priority: interrupts above `configMAX_SYSCALL_INTERRUPT_PRIORITY` must NOT call FreeRTOS APIs

---

### 4.3 Hardware-Software Co-Design

#### 4.3.1 Partitioning Decisions

The fundamental co-design question: **what goes in hardware (FPGA/ASIC) vs. software (CPU)?**

| Criterion | Hardware (ASIC/FPGA) | Software (CPU) |
|---|---|---|
| **Throughput** | Very high (parallel, pipelined) | Lower (sequential) |
| **Latency** | Deterministic, ultra-low (ns) | Variable (µs–ms) |
| **Flexibility** | Fixed (ASIC) or reconfigurable (FPGA) | Fully flexible |
| **Development time** | Months (RTL design + verification) | Days–weeks |
| **Power efficiency** | 10–1000× better for fixed functions | General-purpose overhead |
| **Cost (per unit, high volume)** | Low (ASIC), medium (FPGA) | Low (commodity CPUs) |
| **NRE cost** | Very high (ASIC: $1M–$100M+) | Low |

**Decision framework**:
- **Hard real-time, deterministic latency**: → Hardware (e.g., ADC sampling, motor PWM, protocol PHY)
- **Complex decision-making, rarely changing logic**: → Software (e.g., state machines, calibration, UI)
- **Compute-intensive, parallelisable**: → Hardware accelerator (e.g., FFT, FIR filter, encryption)
- **Standard protocol handling**: → Dedicated hardware (e.g., Ethernet MAC, USB PHY)

#### 4.3.2 AMBA Interface Standards

ARM's **AMBA (Advanced Microcontroller Bus Architecture)** defines standard on-chip interconnects:

| Protocol | Type | Data Width | Burst | Pipeline | Use Case |
|---|---|---|---|---|---|
| **AXI4** | High-performance | 32–1024 bits | Up to 256 beats | Yes (outstanding transactions) | CPU ↔ memory, DMA, high-speed peripherals |
| **AXI4-Lite** | Simple register access | 32 or 64 bits | No burst | No | Peripheral control registers |
| **AXI4-Stream** | Streaming | Arbitrary | Continuous | Yes | Data flow (video, DSP, network) |
| **AHB-Lite** | Medium performance | 32–64 bits | Incr, wrap | Single outstanding | Legacy peripherals |
| **APB** | Low power, simple | 32 bits | No burst | No | Configuration registers, low-speed peripherals |

---

### 4.4 Communication Protocols

#### 4.4.1 I²C (Inter-Integrated Circuit)

| Parameter | Specification |
|---|---|
| **Type** | Synchronous, half-duplex, multi-master, multi-slave |
| **Lines** | 2 (SDA — data, SCL — clock), open-drain with pull-up resistors |
| **Speed modes** | Standard (100 kHz), Fast (400 kHz), Fast+ (1 MHz), High-Speed (3.4 MHz) |
| **Addressing** | 7-bit (128 addresses, 16 reserved → 112 usable), 10-bit (1,024 addresses) |
| **Data format** | START → Address (7 bits) + R/W (1 bit) → ACK → Data (8 bits) → ACK → ... → STOP |
| **Pull-up resistors** | Typically 2.2 kΩ–10 kΩ (depends on bus capacitance, max 400 pF for standard mode) |
| **Multi-master** | Clock synchronisation + arbitration (SDA wire-AND) |
| **Common devices** | EEPROM (24Cxx), temperature sensors (TMP102), accelerometers (MPU-6050), RTC (DS3231), I/O expanders (PCA9555) |

#### 4.4.2 SPI (Serial Peripheral Interface)

| Parameter | Specification |
|---|---|
| **Type** | Synchronous, full-duplex, single-master, multi-slave |
| **Lines** | 4 (MOSI, MISO, SCLK, CS/SS) — plus one CS per slave |
| **Speed** | Typically 1–80 MHz; some devices up to 200 MHz |
| **Clock polarity/phase** | CPOL (0 or 1), CPHA (0 or 1) → 4 modes (Mode 0 most common) |
| **Data format** | MSB-first or LSB-first, configurable word length (8, 16, 32 bits) |
| **Daisy-chain** | Slaves can be connected in series (MISO of one → MOSI of next), single CS |
| **Quad SPI (QSPI)** | 4 data lines for 4× throughput — used for flash memory (e.g., W25Q series) |
| **Common devices** | Flash memory (W25Q128), SD cards, ADCs (ADS8688), DACs (MCP4922), displays (ILI9341) |

#### 4.4.3 UART (Universal Asynchronous Receiver/Transmitter)

| Parameter | Specification |
|---|---|
| **Type** | Asynchronous, full-duplex, point-to-point |
| **Lines** | 2 (TX, RX) + optional (RTS, CTS for hardware flow control) |
| **Baud rates** | Standard: 9600, 19200, 38400, 57600, 115200, 230400, 460800, 921600, 1M, 2M, 3M |
| **Frame format** | START (1 bit, low) → Data (5–9 bits) → Parity (optional, even/odd/none) → STOP (1 or 2 bits, high) |
| **Physical layer** | TTL (3.3V/5V), RS-232 (±3V to ±15V, MAX232 transceiver), RS-485 (differential, multi-drop, up to 1200m, up to 32 nodes) |
| **RS-485 advantages** | Differential signalling (noise immunity), multi-drop (up to 256 nodes with repeaters), long distance, half-duplex (2-wire) or full-duplex (4-wire) |

#### 4.4.4 CAN (Controller Area Network)

| Parameter | Specification |
|---|---|
| **Type** | Asynchronous, differential, multi-master, message-based (not address-based) |
| **Lines** | 2 (CAN_H, CAN_L), differential pair, 120 Ω termination at each end |
| **Speeds** | Classical CAN: up to 1 Mbit/s; **CAN FD**: up to 5–8 Mbit/s (data phase) |
| **Arbitration** | Bitwise (non-destructive), lower ID wins — priority-based, deterministic |
| **Frame types** | Data frame (0–8 bytes CAN 2.0, 0–64 bytes CAN FD), remote frame, error frame, overload frame |
| **Error detection** | CRC (15-bit CAN 2.0, 17/21-bit CAN FD), bit stuffing, frame check, ACK check |
| **Fault confinement** | Transmit/Receive Error Counters (TEC/REC) → Error Active → Error Passive → Bus-Off |
| **Automotive use** | SAE J1939 (heavy vehicles), UDS (Unified Diagnostic Services), OBD-II |
| **Common transceivers** | MCP2551 (Microchip), TJA1050 (NXP), SN65HVD230 (TI) |

#### 4.4.5 Ethernet

| Layer | Component | Specification |
|---|---|---|
| **PHY (Physical)** | PHY transceiver chip | 10/100/1000 Mbps (e.g., KSZ9031, DP83867, RTL8211F) |
| **MAC** | Media Access Controller | Usually integrated in MCU/SoC (e.g., STM32H7 MAC) |
| **Interface (MAC↔PHY)** | MII / RMII / RGMII / SGMII | RGMII: 4-bit data, DDR, 125 MHz for Gigabit |
| **Management** | MDIO/MDC | PHY register configuration (clause 22/45) |
| **Time sync** | IEEE 1588 PTP | Sub-microsecond precision for industrial Ethernet |
| **Industrial** | EtherCAT, PROFINET, EtherNet/IP | Deterministic, hard real-time industrial protocols |

#### 4.4.6 PCIe (Peripheral Component Interconnect Express)

| Parameter | Gen3 | Gen4 | Gen5 | Gen6 |
|---|---|---|---|---|
| **Data rate (per lane)** | 8 GT/s | 16 GT/s | 32 GT/s | 64 GT/s |
| **Encoding** | 128b/130b | 128b/130b | 128b/130b | 1b/1b (PAM-4) |
| **Bandwidth (×16)** | ~32 GB/s | ~64 GB/s | ~128 GB/s | ~256 GB/s |
| **Signalling** | NRZ | NRZ | NRZ | PAM-4 |
| **Year introduced** | 2010 | 2017 | 2019 | 2022 |

**PCIe architecture layers**:
- **Transaction Layer**: TLP (Transaction Layer Packets) — memory read/write, I/O, config, message
- **Data Link Layer**: DLLP — flow control, CRC, retry, ACK/NAK
- **Physical Layer**: Electrical signalling (differential pairs), link training, lane reversal, polarity inversion

---

### 4.5 Boot Sequence — From Power-On to OS

#### 4.5.1 Boot Stages

```
┌──────────────────────────────────────────────────────┐
│ Stage 0: Hardware Initialisation                       │
│ • Power-on reset (POR) circuit asserts reset           │
│ • Voltage regulators stabilise (power sequencing)      │
│ • Clock source starts (crystal oscillator, PLL lock)   │
│ • CPU begins executing from reset vector               │
└────────────────────┬─────────────────────────────────┘
                     ▼
┌──────────────────────────────────────────────────────┐
│ Stage 1: ROM Boot / BIOS / UEFI                        │
│ • Immutable code in ROM/OTP (hardware root of trust)   │
│ • POST (Power-On Self Test) — memory, CPU, bus test    │
│ • Initialise DRAM controller, configure memory timing  │
│ • Load next stage bootloader from NOR/NAND/eMMC/SD     │
│ • UEFI: Secure Boot — verify next stage signature      │
└────────────────────┬─────────────────────────────────┘
                     ▼
┌──────────────────────────────────────────────────────┐
│ Stage 2: Bootloader (U-Boot / GRUB / UEFI boot mgr)   │
│ • Initialise remaining peripherals (Ethernet, USB)     │
│ • Load kernel image from storage (eMMC, NOR, network)  │
│ • Pass device tree (DTB) and kernel command line        │
│ • Optional: firmware update mode (DFU, TFTP, USB)      │
│ • Jump to kernel entry point                           │
└────────────────────┬─────────────────────────────────┘
                     ▼
┌──────────────────────────────────────────────────────┐
│ Stage 3: Kernel Initialisation                         │
│ • MMU setup, virtual memory initialisation             │
│ • Device driver probing (from device tree)             │
│ • Root filesystem mount                                │
│ • Init process (systemd, SysVinit, BusyBox init)      │
│ • User-space services start                            │
└──────────────────────────────────────────────────────┘
```

#### 4.5.2 Secure Boot — Chain of Trust

Secure boot ensures **only authenticated firmware** executes:

```
Hardware Root of Trust (ROM code + OTP keys)
    │ Verifies
    ▼
First-Stage Bootloader (SPL/BL1)
    │ Verifies
    ▼
Second-Stage Bootloader (U-Boot/BL2)
    │ Verifies
    ▼
Kernel + DTB
    │ Verifies
    ▼
Root Filesystem / Application
```

**Key technologies**:

| Technology | Function |
|---|---|
| **TPM 2.0** (Trusted Platform Module) | Dedicated security IC: stores keys, performs crypto, measured boot (PCR registers), attestation |
| **ARM TrustZone** | Hardware isolation: Secure World (trusted firmware) and Normal World (OS/apps) — memory, peripherals, and interrupts are partitioned |
| **DICE** (Device Identifier Composition Engine) | TCG standard for lightweight hardware root of trust — generates compound device identity from hardware unique key |
| **OP-TEE** | Open-source Trusted Execution Environment for ARM TrustZone |

#### 4.5.3 Firmware Update Mechanisms

| Method | Description | Use Case |
|---|---|---|
| **OTA (Over-the-Air)** | Update via Wi-Fi/cellular; A/B partition scheme for rollback safety | IoT devices, automotive |
| **DFU (Device Firmware Update)** | USB-based update protocol (USB DFU class) | Consumer electronics, development |
| **TFTP/DHCP** | Network boot — common with U-Boot in factory settings | Production line, data centres |
| **JTAG/SWD** | Direct debug probe connection — full flash reprogramming | Development, recovery |
| **SD card / USB drive** | Bootloader checks for update file on removable media at boot | Field update, simple devices |

---

### 4.6 Power Management — Hardware and Firmware

#### 4.6.1 DVFS (Dynamic Voltage and Frequency Scaling)

DVFS exploits the relationship **P ∝ V² × f** by reducing both voltage and frequency during low-demand periods:

| Operating Point | Voltage | Frequency | Relative Power |
|---|---|---|---|
| High Performance | 1.2 V | 2.0 GHz | 100% |
| Balanced | 1.0 V | 1.5 GHz | 52% |
| Low Power | 0.8 V | 800 MHz | 21% |
| Ultra Low Power | 0.65 V | 400 MHz | 7% |

**Implementation**: The firmware (or OS power governor) selects the OPP (Operating Performance Point) based on CPU load, thermal sensors, and battery state. The PMIC adjusts voltage, the clock controller adjusts PLL settings, and the transition occurs in <100 µs.

#### 4.6.2 Sleep Modes (ARM Cortex-M Example: STM32)

| Mode | CPU | RAM | Peripherals | Wakeup Time | Typical Current |
|---|---|---|---|---|---|
| **Run** | Active | Active | Active | N/A | 50–200 mA |
| **Sleep** | Stopped | Active | Active | ~1 µs | 10–50 mA |
| **Stop** | Stopped | Retained | Most stopped, RTC on | ~5 µs | 1–100 µA |
| **Standby** | Stopped | Lost | All stopped, RTC on, WKUP pins | ~50 µs | 1–5 µA |
| **Shutdown** | Off | Lost | All off except WKUP | ~200 µs | 0.1–1 µA |

#### 4.6.3 PMICs (Power Management ICs)

| PMIC Family | Manufacturer | Key Features | Target Application |
|---|---|---|---|
| **TPS65xxx** | Texas Instruments | Multi-rail (3–10 outputs), I²C control, OTP programmable | Industrial, consumer |
| **MAX77xxx** | Analog Devices (Maxim) | Battery charging + PMIC, USB-C PD | Mobile, wearables |
| **AXP2101** | X-Powers | Low-cost, multiple LDOs + bucks, I²C | IoT, single-board computers |
| **PM8xxx / PMR735** | Qualcomm | Tightly integrated with Snapdragon SoCs, dozens of rails | Smartphones |
| **DA9xxx** | Renesas (Dialog) | Ultra-low quiescent current (<1 µA), Bluetooth SoC companion | Wearables, hearables |

#### 4.6.4 Battery Charging Algorithms

**CC-CV (Constant Current — Constant Voltage)** for Li-ion/Li-polymer:

```
Phase 1: Preconditioning (if V_batt < 3.0V)
│  Charge at 0.1C until V_batt reaches 3.0V (prevents damage to deeply discharged cells)
│
Phase 2: Constant Current (CC)
│  Charge at rated current (typically 0.5C–2C)
│  V_batt rises from 3.0V toward 4.2V (or 4.35V for high-energy cells)
│
Phase 3: Constant Voltage (CV)
│  Hold V_batt at 4.2V
│  Current tapers exponentially as cell approaches full charge
│  Terminate when I_charge < 0.05C–0.1C (charge termination)
│
Phase 4: Maintenance (optional)
│  Top-off charging if V_batt drops below threshold (e.g., 4.05V)
│  Prevents overcharging (safety critical — Li-ion thermal runaway risk)
```

**Key ICs**: TI BQ25xxx series, Microchip MCP73xxx, Linear Technology (ADI) LTC4162, Maxim MAX77xxx

#### 4.6.5 Power Sequencing and Inrush Current

**Power sequencing** ensures voltage rails turn on (and off) in the correct order:

- **Typical sequence**: 3.3V I/O → 1.8V core → 1.2V PLL → 0.9V digital core → enable clocks → release reset
- **Why it matters**: If a 1.2V-powered input buffer is powered before the 3.3V I/O supply, latch-up can occur (parasitic thyristor turns on → destructive current → IC damage)
- **Implementation**: PMIC sequencer, dedicated sequencing ICs (TI TPS3808), or GPIO-controlled MOSFET switches with firmware timing

**Inrush current control**:
- Large bulk capacitors on power rails draw enormous current at power-up (I = C × dV/dt)
- **Soft-start circuits**: Ramp the output voltage over 1–10 ms, limiting inrush current
- **Hot-swap controllers**: TI TPS2490, ADI LTC4234 — monitor and limit inrush current for live-insertion boards (e.g., server blades, PCIe cards)

---

## 5. Factory Specifications & Conditions

Manufacturing electronics at the precision demanded by modern PCBs and semiconductors requires exacting environmental control. This section details the infrastructure requirements for both PCB fabrication facilities and semiconductor fabs.

### 5.1 Cleanroom Requirements

#### 5.1.1 ISO 14644-1 Classification

| ISO Class | Particles ≥0.1 µm per m³ | Particles ≥0.5 µm per m³ | Equivalent (US FED STD 209E) | Application |
|---|---|---|---|---|
| **ISO 1** | 10 | — | Class 1 | EUV lithography bay |
| **ISO 2** | 100 | — | Class 10 | Advanced litho (<7nm) |
| **ISO 3** | 1,000 | 35 | Class 100 | Photolithography (general IC fab) |
| **ISO 4** | 10,000 | 352 | Class 1,000 | Wafer processing (non-litho) |
| **ISO 5** | 100,000 | 3,520 | Class 10,000 | IC assembly, sensitive PCB processes |
| **ISO 6** | 1,000,000 | 35,200 | Class 100,000 | PCB inner layer lamination, HDI |
| **ISO 7** | — | 352,000 | — | PCB fabrication (general), SMT assembly |
| **ISO 8** | — | 3,520,000 | — | PCB drilling, mechanical processing |

#### 5.1.2 Filtration Systems

| System | Filter Type | Efficiency | Application |
|---|---|---|---|
| **HEPA** | High-Efficiency Particulate Air | 99.97% at 0.3 µm | PCB fab, ISO 5–7 |
| **ULPA** | Ultra-Low Penetration Air | 99.9995% at 0.12 µm | Semiconductor fab, ISO 1–4 |
| **Chemical filters** | Activated carbon / chemisorbent | Remove AMC (Airborne Molecular Contamination) — acids, bases, organics, dopants | Advanced litho bays |

**Air change rate**: 
- ISO 7 cleanroom: **20–60 air changes per hour (ACH)**
- ISO 5: **300–600 ACH** (laminar flow, 0.3–0.5 m/s face velocity)
- ISO 3 (mini-environment): **unidirectional laminar flow at 0.3 m/s** within SMIF/FOUP enclosures

#### 5.1.3 Gowning Protocol

| ISO Class | Gowning Level |
|---|---|
| ISO 7–8 (PCB fab) | Shoe covers, head cover (bouffant cap), lab coat or smock, nitrile gloves |
| ISO 5–6 (semiconductor) | Full bunny suit, hood, face mask, boot covers, double gloves, safety glasses |
| ISO 1–3 (litho bay) | Full bunny suit with integrated face shield, three pairs of gloves, chemical-resistant boot covers, air shower entry (30–60 seconds) |

---

### 5.2 Temperature and Humidity Control

| Environment | Temperature | Humidity (RH) | Tolerance | Reason |
|---|---|---|---|---|
| **PCB fabrication (general)** | 21 ± 2°C | 45 ± 10% | Moderate | Prevent copper oxidation, maintain photoresist stability |
| **PCB photolithography** | 21 ± 1°C | 45 ± 5% | Tight | Dimensional stability of film and laminate |
| **SMT assembly** | 23 ± 3°C | 40–60% | Moderate | Solder paste viscosity stability |
| **Semiconductor fab (general)** | 22 ± 0.5°C | 43 ± 2% | Very tight | Photoresist chemistry, metrology precision |
| **EUV lithography bay** | 22 ± 0.1°C | 43 ± 1% | Ultra-tight | Sub-nm overlay accuracy requires thermal stability |

**HVAC system sizing**: A typical 10,000 m² semiconductor fab requires:
- Cooling capacity: **10–30 MW** of chilled water
- Air handling: **500,000–2,000,000 CFM** of conditioned air
- Energy consumption: **50–100 MW** total facility power (including tools)

---

### 5.3 ESD (Electrostatic Discharge) Control

ESD damages sensitive components at voltages as low as **100V** (some advanced ICs are sensitive to <50V). Humans can generate **15,000–25,000V** by walking across a carpet.

#### 5.3.1 ANSI/ESD S20.20 Requirements

| Control Measure | Specification |
|---|---|
| **ESD-safe flooring** | Surface resistance: 1 × 10⁶ to 1 × 10⁹ Ω (static-dissipative) |
| **Wrist straps** | Resistance to ground: 1 MΩ (current-limiting resistor), continuous monitors |
| **ESD smocks** | Static-dissipative fabric (carbon-fibre grid), <100V body voltage generation |
| **Ionisers** | Pulsed DC or steady-state AC ionisers to neutralise charge on insulators |
| **ESD-safe packaging** | Pink poly (anti-static), black conductive foam, moisture barrier bags (MBB) with ESD shielding |
| **Grounding** | Common point ground (CPG) system, <1 Ω to facility ground |
| **Workstation verification** | Daily wrist strap test, quarterly surface resistance measurement |
| **EPA (ESD Protected Area)** | Defined boundary with ESD warning signage, entry control |

#### 5.3.2 ESD Damage Mechanisms

| Model | Mechanism | Typical Discharge Voltage | Rise Time |
|---|---|---|---|
| **HBM (Human Body Model)** | Charged human touches device | 500–4,000V | ~10 ns |
| **CDM (Charged Device Model)** | Charged device discharges through a pin | 200–1,000V | ~1 ns |
| **MM (Machine Model)** | Charged machine touches device | 100–400V | ~15 ns |

CDM is the **dominant failure mechanism** in modern manufacturing — devices become charged during handling (conveyor belts, tube feeders, tray transfers) and discharge when contacting a grounded surface.

---

### 5.4 Utilities

#### 5.4.1 DI (Deionised) Water

| Parameter | PCB Fab Requirement | Semiconductor Fab Requirement |
|---|---|---|
| **Resistivity** | ≥10 MΩ·cm | 18.2 MΩ·cm (theoretical maximum at 25°C) |
| **TOC (Total Organic Carbon)** | <500 ppb | <2 ppb |
| **Particles (>0.05 µm)** | <100/mL | <1/mL |
| **Dissolved oxygen** | <500 ppb | <2 ppb |
| **Bacteria** | <10 CFU/mL | <0.1 CFU/mL |
| **Silica** | <50 ppb | <0.5 ppb |
| **Consumption** | 50–200 m³/day (PCB fab) | 10,000–30,000 m³/day (large semiconductor fab) |

**DI water system**: Municipal water → multimedia filtration → activated carbon → reverse osmosis (RO) → electrodeionisation (EDI) → UV oxidation → ultra-filtration (UF) → polishing mixed-bed ion exchange → point-of-use (POU) filter (0.05 µm)

#### 5.4.2 Compressed Air and Gases

| Utility | Specification | Standard |
|---|---|---|
| **Clean Dry Air (CDA)** | Class 1.2.1 per ISO 8573 (particles ≤0.1 mg/m³, moisture -40°C dewpoint, oil ≤0.01 mg/m³) | ISO 8573-1:2010 |
| **Nitrogen (N₂)** | 99.999% (5N) purity for semiconductor; 99.99% (4N) for PCB | SEMI F5 |
| **Hydrogen (H₂)** | 99.999% purity, used in forming gas (N₂/H₂ mix) for reflow | SEMI F6 |
| **Argon (Ar)** | 99.999%, sputtering gas for PVD | — |
| **Helium (He)** | 99.999%, leak detection, lithography (EUV pellicle purge) | — |
| **Specialty gases** | SiH₄ (silane), NH₃, NF₃, WF₆, BCl₃, Cl₂, SF₆, CF₄ — CVD, etch, clean | SEMI C3.55 |

#### 5.4.3 Vacuum Systems

| Application | Vacuum Level | Pump Type |
|---|---|---|
| **PCB lamination** | 1–10 mbar | Rotary vane, diaphragm |
| **PCB dry film lamination** | <1 mbar | Rotary vane |
| **Sputtering (PVD)** | 10⁻³–10⁻² mbar | Turbomolecular + dry pump |
| **CVD** | 10⁻¹–10 mbar (LPCVD) | Dry pump |
| **Ion implantation** | 10⁻⁶–10⁻⁵ mbar | Cryopump + turbomolecular |
| **EUV lithography** | 10⁻⁸ mbar (near-UHV) | Ion pump + cryopump |

#### 5.4.4 Chemical Storage and Handling

- **Segregation**: Acids separated from bases, oxidisers from organics, flammables from all others (NFPA 30/45)
- **Secondary containment**: Chemical cabinets with 110% volume containment basin
- **Double-contained piping**: Outer pipe contains any inner pipe leak — common for HF, HNO₃, H₂SO₄
- **Automatic dispensing**: Chemical Management Systems (CMS) — e.g., Entegris IntelliGen, MEGA Fluid Handling — automatically blend, filter, monitor, and deliver chemicals to process tools at controlled concentration, temperature, and flow rate
- **SDS/MSDS management**: Electronic SDS database, accessible at every workstation, updated within 24 hours of any change, compliant with GHS (Globally Harmonized System)
- **Chemical lifetime/bath management**: Monitor chemical concentration (titration, densitometry, conductivity), replace/replenish at defined intervals or degradation thresholds

---

## 6. Environmental, Safety & Waste Management

Electronics manufacturing involves hazardous chemicals, heavy metals, and significant energy consumption. Responsible management is both an ethical imperative and a regulatory requirement.

### 6.1 Chemical Waste Treatment

#### 6.1.1 Liquid Waste Streams

| Waste Stream | Source | Key Contaminants | Treatment Method |
|---|---|---|---|
| **Acid waste** | Etching (FeCl₃, CuCl₂), cleaning (H₂SO₄, HCl) | Cu²⁺, Fe³⁺, Cl⁻, low pH | Neutralisation (NaOH/Ca(OH)₂), Cu precipitation, filtration |
| **Alkaline waste** | Developing (Na₂CO₃), stripping (NaOH), electroless plating | Cu²⁺, Sn²⁺, Pd²⁺, high pH | Acidification, metal precipitation, clarification |
| **Chelated metal waste** | EDTA/citrate-based plating baths | Cu-EDTA, Ni-EDTA | Electrolytic recovery, UV oxidation of chelant, then precipitation |
| **Chromium waste** | Hard chrome plating, passivation | Cr⁶⁺ (highly toxic) | Reduction (Na₂S₂O₅ at pH 2–3) → Cr³⁺ → precipitation at pH 8–9 |
| **Fluoride waste** | Glass etching (HF), semiconductor cleaning | F⁻ | CaCl₂ addition → CaF₂ precipitation → filtration |
| **Organic waste** | Photoresist stripper, cleaning solvents | NMP, DMSO, IPA, acetone | Solvent recovery (distillation) or incineration |
| **Rinse water** | All process steps | Low-concentration metals, acids, organics | Ion exchange, RO concentration, recycling |

#### 6.1.2 Heavy Metal Precipitation

The primary treatment for dissolved metals:

```
Cu²⁺ + 2 NaOH → Cu(OH)₂ ↓ + 2 Na⁺     (copper hydroxide precipitate)
Ni²⁺ + 2 NaOH → Ni(OH)₂ ↓ + 2 Na⁺     (nickel hydroxide precipitate)
Sn²⁺ + 2 NaOH → Sn(OH)₂ ↓ + 2 Na⁺     (tin hydroxide precipitate)
```

**Optimum pH for precipitation**:

| Metal | Optimum pH | Solubility at Optimum pH |
|---|---|---|
| Cu | 8.5–9.5 | <0.5 mg/L |
| Ni | 9.5–10.5 | <1.0 mg/L |
| Zn | 9.0–10.0 | <0.5 mg/L |
| Pb | 8.5–9.5 | <0.5 mg/L |
| Cr³⁺ | 8.0–9.0 | <0.5 mg/L |

#### 6.1.3 Zero Liquid Discharge (ZLD)

ZLD systems aim to eliminate liquid waste discharge entirely:

```
Wastewater → Pre-treatment (pH adjust, metals removal)
    → Ultrafiltration (UF)
    → Reverse Osmosis (RO) — recovers 75–85% as clean water
    → RO concentrate → Evaporator (thermal, MVR — Mechanical Vapour Recompression)
    → Crystalliser → Solid salt cake (disposed as solid waste)
    → Condensate → Recycled to process
```

**Cost**: ZLD systems cost **$5–20M** for a large PCB fab, with operating costs of **$3–8 per m³** of wastewater treated (vs. $0.5–2/m³ for conventional treatment + discharge).

---

### 6.2 Air Emission Control

| Emission Type | Source | Control Technology | Removal Efficiency |
|---|---|---|---|
| **Acid fumes** (HCl, HF, H₂SO₄, HNO₃) | Etching, cleaning, plating | Packed-bed wet scrubbers (NaOH solution) | >98% |
| **Alkaline fumes** (NH₃, amine vapours) | Developing, electroless plating | Acid scrubbers (H₂SO₄ solution) | >95% |
| **VOCs** (solvents, resist components) | Coating, baking, stripping | Activated carbon adsorption, regenerative thermal oxidizer (RTO) | >95% (RTO: >99%) |
| **Particulates** (drilling dust, sanding) | Drilling, routing, edge finishing | Baghouse filters, cyclone separators | >99% |
| **Metal fumes** (Pb, Sn during soldering) | Wave/reflow soldering | HEPA filtration + activated carbon | >99.9% |

**Regenerative Thermal Oxidiser (RTO)**:
- Destroys VOCs by combustion at **800–1,000°C**
- Heat recovery via ceramic beds (95% thermal efficiency)
- Reduces natural gas consumption compared to direct-fired thermal oxidisers
- Required when VOC emissions exceed **10 tonnes/year** (EU IED directive) or equivalent local regulation

---

### 6.3 Solid Waste Management

| Waste Type | Source | Handling | Disposition |
|---|---|---|---|
| **Copper sludge** | Wastewater treatment | Dewatered (filter press, 30–50% solids) | Sold to copper smelters for recycling (~$2,000–$4,000/tonne of contained copper) |
| **Spent photoresist** | Stripping baths | Collected separately | Licensed hazardous waste incineration |
| **Drilling dust** | FR-4/polyimide drilling | Collected by vacuum extraction with HEPA filtration | Fibreglass: landfill (non-hazardous) or energy recovery incineration |
| **Edge trim / panel scrap** | Routing, V-scoring, punching | Separated by laminate type | FR-4 scrap: recycled (pyrolysis) or landfill; copper clad scrap: copper recovery |
| **Spent etch solution** | CuCl₂ etchant | Regeneration (electrolytic Cu recovery + Cl₂ re-oxidation) or sold to waste metal recycler | Copper metal recovery (99%+ pure cathode copper) |
| **Solder dross** | Wave soldering | Collected in dross pots | Sold to solder recyclers (contains 70–90% tin) |
| **E-waste** (failed boards, test rejects) | Production | Sorted, component recovery | Licensed WEEE recycler |

---

### 6.4 Safety Measures

#### 6.4.1 PPE (Personal Protective Equipment)

| Area | Required PPE |
|---|---|
| **Chemical processing** | Chemical splash goggles, face shield, acid/alkali-resistant gloves (nitrile or butyl rubber), chemical-resistant apron, closed-toe chemical-resistant boots |
| **Soldering** | Safety glasses, ESD wrist strap, fume extraction at workstation |
| **Drilling / routing** | Safety glasses, hearing protection (>85 dBA), dust mask (P100 rating) |
| **Cleanroom** | Bunny suit, safety glasses, nitrile gloves, cleanroom boots |
| **Plating / wet chemistry** | Full face respirator (for HF areas), chemical suit, rubber boots, gloves rated for specific chemicals |

#### 6.4.2 Emergency Systems

| System | Specification |
|---|---|
| **Emergency showers** | Within 10 seconds (25 feet) walking distance from any chemical use point; 75.7 L/min flow for 15 minutes minimum; tepid water (16–38°C); ANSI Z358.1 compliant |
| **Eyewash stations** | Within 10 seconds walking; 1.5 L/min flow for 15 minutes; weekly activation test |
| **Spill containment** | Spill kits at every chemical station (absorbent pads, neutralising agents, collection bags, PPE) |
| **Fire suppression** | Chemical areas: FM-200 (HFC-227ea) or Novec 1230 (clean agent, no water damage); general: wet sprinkler |
| **Gas detection** | Fixed monitors for toxic gases (HF, Cl₂, NH₃, H₂, SiH₄); alarm at TLV-TWA (Threshold Limit Value — Time-Weighted Average) |
| **Exhaust failure alarm** | Automatic shutdown of chemical dispensing if exhaust ventilation fails (interlock) |

#### 6.4.3 Compliance Standards

| Standard | Scope |
|---|---|
| **OSHA 29 CFR 1910** | US workplace safety — chemical handling (1910.1200 HazCom), PPE (1910.132), ventilation (1910.94) |
| **NFPA 45** | Fire protection for laboratories using chemicals |
| **NFPA 318** | Fire protection for semiconductor fabrication |
| **SEMI S2** | Environmental, health, and safety guideline for semiconductor manufacturing equipment |
| **SEMI S8** | Ergonomic guidelines for semiconductor equipment |
| **IEC 61010** | Safety for electrical equipment in measurement, control, and laboratory use |
| **ISO 45001** | Occupational health and safety management system |

---

### 6.5 Environmental Standards

| Standard | Scope | Key Requirements |
|---|---|---|
| **ISO 14001** | Environmental Management System (EMS) | Plan-Do-Check-Act cycle, environmental aspect identification, legal compliance, continual improvement |
| **IPC-1401** | EHS guidelines for electronics assembly | Chemical management, waste minimisation, energy efficiency, worker protection specific to electronics |
| **RoHS 3 (EU 2015/863)** | Restriction of Hazardous Substances | Pb <1,000 ppm, Cd <100 ppm, Hg <1,000 ppm, Cr⁶⁺ <1,000 ppm, PBBs <1,000 ppm, PBDEs <1,000 ppm + 4 phthalates (DEHP, BBP, DBP, DIBP <1,000 ppm each) |
| **REACH (EC 1907/2006)** | Registration, Evaluation, Authorisation & Restriction of Chemicals | SVHC (Substances of Very High Concern) notification, supplier communication (SCIP database) |
| **TSCA (USA)** | Toxic Substances Control Act | Chemical inventory reporting, new chemical review, PFAS regulation (emerging) |
| **WEEE Directive** | Waste Electrical & Electronic Equipment | Producer responsibility for collection and recycling of end-of-life electronics |

---

## 7. Financial Aspects & Business Strategy

Understanding the economics of PCB and semiconductor manufacturing is crucial for engineers, managers, and investors making technology and capacity decisions.

### 7.1 Capital Expenditure (CapEx)

#### 7.1.1 PCB Fabrication Facility

| Facility Type | Capability | Estimated CapEx (USD) | Key Equipment |
|---|---|---|---|
| **Basic rigid PCB** | 2–6 layers, ≥150 µm traces, ≥300 µm drill | $5–15M | Lamination press, CNC drill, wet etch line, screen print, AOI, E-test |
| **Standard multilayer** | 6–16 layers, ≥100 µm traces, ≥200 µm drill | $15–30M | Laser drill (via), LDI (Laser Direct Imaging), automated plating line |
| **Advanced HDI** | 16–30 layers, ≥50 µm traces, ≥75 µm laser drill, any-layer HDI | $50–100M | CO₂ + UV laser drill combo, mSAP line, ABF lamination, X-ray drill registration |
| **Substrate-like PCB (SLP)** | ≤25 µm L/S, IC substrate, mSAP | $100–300M | Advanced mSAP line, ultra-high-precision LDI, clean room (ISO 6), fine-line etch |
| **IC substrate fab** | ≤10 µm L/S, FC-BGA, 2.5D interposer | $300M–1B | SAP line, electroless Cu fill, CMP, advanced metrology, ISO 5 clean room |

#### 7.1.2 Semiconductor Fab (Wafer Fab)

| Fab Type | Node | Estimated CapEx (USD) | Monthly Capacity |
|---|---|---|---|
| **Legacy (≥65 nm)** | 180–65 nm | $1–3B | 30,000–60,000 WSPM |
| **Mature (28–14 nm)** | 28–14 nm | $5–10B | 30,000–50,000 WSPM |
| **Leading edge (7–3 nm)** | 7–3 nm | $15–25B | 30,000–50,000 WSPM |
| **Cutting edge (2 nm)** | 2 nm (GAA) | $25–40B | ~30,000 WSPM |
| **TSMC Arizona Fab 21** | 4/3 nm | ~$40B (2 phases) | ~60,000 WSPM (combined) |
| **Samsung Taylor, TX** | Advanced | ~$17B+ | ~30,000+ WSPM |
| **Intel Ohio (4 fabs)** | Advanced | ~$100B+ (total campus) | — |

**WSPM** = Wafer Starts Per Month

#### 7.1.3 Equipment Cost Breakdown (Advanced HDI PCB Fab)

| Equipment Category | Cost Range (USD) | % of Total CapEx |
|---|---|---|
| **Laser drilling** (CO₂ + UV) | $2–5M per system × 5–10 systems | 15–20% |
| **Plating lines** (electroless + electrolytic) | $3–10M per line | 10–15% |
| **Imaging** (LDI systems) | $1–3M per system × 5–8 systems | 10–15% |
| **Lamination presses** (vacuum, hydraulic) | $1–3M per press | 5–10% |
| **AOI + SPI + X-ray inspection** | $0.5–2M per system × 10+ systems | 10–15% |
| **Etching + developing + stripping lines** | $2–5M per line | 5–10% |
| **CNC mechanical drilling** | $0.5–1M per machine | 5–8% |
| **Electrical testing** (flying probe, bed-of-nails) | $0.3–1.5M per system | 3–5% |
| **DI water system** | $1–3M | 2–4% |
| **Waste treatment plant** | $2–5M | 3–5% |
| **Building, cleanroom, HVAC** | $5–15M | 10–20% |

---

### 7.2 Operating Costs

| Cost Category | % of Revenue | Notes |
|---|---|---|
| **Raw materials** | 40–50% | Copper clad laminate (CCL), prepreg, chemicals, drill bits, solder mask, surface finish metals (ENIG gold, OSP) |
| **Labour** | 15–25% | Operators, technicians, engineers; lower % in highly automated fabs; higher in regions with higher labour costs |
| **Utilities** | 10–15% | Electricity (largest single utility cost), water, compressed air, nitrogen, waste treatment |
| **Chemicals** | 5–10% | Etching chemistry, plating chemistry, cleaning agents, photoresist |
| **Depreciation** | 8–15% | Equipment depreciated over 5–10 years (straight-line); buildings over 20–30 years |
| **Maintenance** | 3–5% | Spare parts, PM (preventive maintenance), service contracts |
| **Quality/testing** | 2–4% | AOI, electrical test, microsection, IPC testing |
| **Overhead** | 5–10% | Rent (if not owned), insurance, IT, ERP systems, certifications |

---

### 7.3 Revenue Model

#### 7.3.1 PCB Pricing Structure

| Pricing Component | Description | Typical Range |
|---|---|---|
| **NRE (Non-Recurring Engineering)** | Tooling, CAM setup, test fixture fabrication, first article inspection | $200–$5,000 per design (standard); $5,000–$50,000 (complex HDI/substrate) |
| **Per-panel price** | Based on layer count, material, trace/space, hole count, surface finish, panel utilisation | $5–$50/panel (simple); $50–$500/panel (HDI); $200–$2,000/panel (substrate) |
| **Volume pricing** | Decreasing unit cost with quantity due to amortised setup and yield improvement | 100 pcs: 1.0× | 1,000 pcs: 0.6–0.7× | 10,000+: 0.3–0.5× |
| **Quick-turn premium** | Expedited delivery (24 hr–5 day vs. standard 10–15 day) | 2–5× standard pricing |
| **Material surcharge** | High-frequency laminates (Rogers, Megtron), polyimide (flex), heavy copper | 20–200% premium over standard FR-4 |

#### 7.3.2 PCB Pricing Factors

| Factor | Impact on Price |
|---|---|
| Layer count (2 → 4 → 8 → 16 → 32) | ~30–50% increase per doubling of layers |
| Minimum trace/space (150 µm → 100 µm → 75 µm → 50 µm → 25 µm) | 20–100% increase per tier |
| Hole size (0.3 mm → 0.2 mm → 0.1 mm → 0.075 mm µvia) | 30–80% increase for laser drill |
| Surface finish (HASL → OSP → ENIG → ENEPIG → hard gold) | 5–50% increase |
| Board thickness tolerance (±10% → ±5% → ±2%) | 10–30% increase |
| Impedance control (±10% → ±5%) | 5–15% increase |
| IPC Class 2 → Class 3 | 20–40% increase (tighter inspection, lower defect acceptance) |

---

### 7.4 Market Data (2025–2026)

#### 7.4.1 Global PCB Market

| Metric | Value (2025 est.) | Projection (2028) | CAGR |
|---|---|---|---|
| **Global PCB market** | ~$90–95B | ~$115–125B | 6–8% |
| **Rigid PCB** | ~$45B | ~$52B | 5% |
| **Flex & Rigid-Flex** | ~$18B | ~$25B | 10% |
| **HDI** | ~$15B | ~$22B | 12% |
| **IC Substrate** | ~$12B | ~$18B | 14% |

**Market share by region**:
| Region | Share (2025) |
|---|---|
| China | ~52% |
| Taiwan | ~12% |
| Japan | ~10% |
| South Korea | ~8% |
| Southeast Asia | ~8% |
| Europe | ~5% |
| North America | ~4% |
| India | ~1% (growing rapidly) |

#### 7.4.2 Global Semiconductor Market

| Metric | Value (2025 est.) | Projection (2030) | CAGR |
|---|---|---|---|
| **Total semiconductor revenue** | ~$600–650B | ~$1T+ | 10–12% |
| **Foundry revenue** | ~$150B | ~$250B | 11% |
| **Memory (DRAM + NAND)** | ~$170B | ~$250B | 8% |
| **AI chip revenue** | ~$80–100B | ~$200B+ | 20%+ |
| **Automotive semiconductor** | ~$80B | ~$120B | 10% |

**Top semiconductor companies by revenue (2025)**:

| Rank | Company | Revenue (est.) | Key Products |
|---|---|---|---|
| 1 | NVIDIA | ~$120B+ | GPU, AI accelerators |
| 2 | Samsung | ~$80B | Memory, foundry, SoC |
| 3 | TSMC | ~$95B | Foundry (pure-play) |
| 4 | Intel | ~$55B | CPU, foundry |
| 5 | SK hynix | ~$55B | DRAM, HBM |
| 6 | Broadcom | ~$50B+ | Networking, custom ASICs |
| 7 | Qualcomm | ~$40B | Mobile SoC, RF |
| 8 | AMD | ~$30B | CPU, GPU |
| 9 | Texas Instruments | ~$18B | Analog, embedded |
| 10 | Applied Materials | ~$28B | Semiconductor equipment |

---

### 7.5 Profit Margins

| Segment | Gross Margin | Operating Margin | Key Drivers |
|---|---|---|---|
| **Standard PCB fab** (2–8 layers) | 15–25% | 5–12% | Volume, yield, material cost management |
| **HDI PCB fab** | 25–35% | 12–20% | Technology premium, fewer competitors |
| **IC substrate** | 30–40% | 15–25% | High barriers to entry, captive demand |
| **Semiconductor foundry (TSMC)** | 53–57% | 42–48% | Technology leadership, pricing power, scale |
| **Semiconductor foundry (UMC/GlobalFoundries)** | 30–35% | 20–28% | Mature nodes, lower margins |
| **Fabless semiconductor** (NVIDIA, Qualcomm) | 60–75% | 30–50% | IP-driven, no fab CapEx |
| **OSAT (Assembly & Test)** | 20–30% | 10–18% | Service business, capital-intensive |
| **EDA software** (Synopsys, Cadence) | 80–90% | 30–40% | Software licensing, recurring revenue, high R&D |

---

### 7.6 India-Specific: ECMS, PLI, and Ecosystem Growth

#### 7.6.1 Government Incentives

**India Semiconductor Mission (ISM)** — ₹76,000 crore (~$9.2B) budget:

| Scheme | Incentive | Scope |
|---|---|---|
| **Semiconductor Fab** | 50% of project cost (capital expenditure subsidy) | Wafer fab, any node |
| **Display Fab** | 50% of project cost | LCD, OLED, micro-LED |
| **OSAT/ATMP** | 50% of project cost | Assembly, testing, packaging |
| **Semiconductor Design** | Up to 50% of design expenses, up to ₹15 crore per applicant | Design startups, product companies |

**ECMS (Electronics Component Manufacturing Scheme)** — expanded in 2024:
- Total investment commitment: **₹1.15 lakh crore** (~$14B) across components, PCBs, substrates
- PCB specific: **30–40% subsidy** on capital expenditure for new PCB manufacturing units in India
- Targets: Build domestic capacity for 4–30+ layer PCBs, HDI, flex, and IC substrates

**PLI (Production-Linked Incentive) for IT Hardware and Electronics**:
- **4–6% of incremental sales** as incentive over 5 years
- Covers laptops, tablets, servers, and components
- Drives OEM demand for domestically manufactured PCBs

#### 7.6.2 Key Indian Players (2025)

| Company | Capability | Location | Status |
|---|---|---|---|
| **Kaynes Technology** | PCB assembly (PCBA), moving into PCB fabrication | Mysore, Karnataka | Greenfield PCB fab under construction |
| **AT&S India** | High-end HDI, IC substrates (AT&S Austria's India subsidiary) | Anand, Gujarat (planned); Nanjangud, Karnataka | Substrate fab under construction |
| **SFO Technologies** | PCB assembly, EMS (part of NeST Group) | Cochin, Kerala | Expanding PCBA capacity |
| **Tata Electronics** | Semiconductor fab (OSAT now, fab planned) | Dholera, Gujarat & Jagiroad, Assam | OSAT operational; fab partnership with PSMC (Taiwan) for 28nm |
| **CG Power (Murugappa)** | OSAT (partnership with Renesas) | Sanand, Gujarat | Under construction |
| **HSMC (Hiranandani)** | Tower Semiconductor partnership for specialty fabs | Talegaon, Maharashtra | Early stage |
| **Zoho Semiconductor (Silambam)** | RISC-V chip design | Chennai | Design house |
| **Sahasra Electronics** | PCB fabrication (up to 20 layers) | Bhiwadi, Rajasthan | Operational, expanding |

#### 7.6.3 Challenges for India

| Challenge | Details | Mitigation |
|---|---|---|
| **Power reliability** | Semiconductor fabs require 99.9999% uptime; Indian grid averages 99.5–99.9% | Dedicated substations, on-site generation, UPS (flywheel + battery) |
| **Water supply** | A single fab needs 20,000–30,000 m³/day of UPW-grade water | Dedicated water treatment, recycling (90%+), desalination (coastal locations) |
| **Skilled workforce** | Shortage of process engineers, equipment technicians, EDA designers | Government training programs (chips2semiconductors.com), university partnerships, expatriate recruitment |
| **Supply chain** | Most materials (CCL, chemicals, specialty gases) currently imported | Incentivise domestic laminate and chemical manufacturing |
| **Gestation period** | Fab construction: 3–5 years; ramp to profitability: 5–8 years | Patient capital, government bridge financing |

---

## 8. Latest Innovations (2025–2026)

### 8.1 mSAP (Modified Semi-Additive Process) for Sub-25 µm Traces

Traditional **subtractive etching** (etch away unwanted copper) reaches its practical limit at ~50 µm trace/space due to etch undercut. **mSAP** reverses the approach — build up copper only where needed.

#### 8.1.1 mSAP Process Flow

```
Step 1: ABF (Ajinomoto Build-up Film) lamination
│  Laminate 15–25 µm ABF dielectric on core layer
│  ABF provides ultra-smooth surface (Ra < 0.3 µm) — critical for fine-line adhesion
│
Step 2: Laser via drilling
│  UV laser (355 nm Nd:YAG or 266 nm) drills micro-vias (50–75 µm diameter)
│  CO₂ laser for larger vias (>75 µm)
│
Step 3: Desmear
│  Permanganate or plasma desmear to clean via bottoms
│
Step 4: Electroless copper seeding
│  Deposit ultra-thin (0.3–0.8 µm) electroless copper on entire surface
│  Acts as the conductive seed for subsequent electrolytic plating
│
Step 5: Photoresist patterning (Dry Film or LDI)
│  Apply photoresist, expose (LDI at 1–2 µm resolution), develop
│  Resist pattern defines the NEGATIVE of the circuit (open areas = where copper will be plated)
│
Step 6: Electrolytic copper plating
│  Plate copper to target thickness (10–18 µm) in the open areas (traces and pads)
│  DC or pulse plating for uniform thickness
│
Step 7: Resist stripping
│  Remove the photoresist (NaOH developer or organic stripper)
│
Step 8: Flash etch (differential etch)
│  Quick etch to remove the thin (~0.5 µm) seed copper between traces
│  Minimal undercut because the seed layer is so thin → preserves fine geometry
│  This is the KEY advantage: only ~0.5 µm of Cu is removed (vs. 15–35 µm in subtractive)
│
Result: Traces as fine as 15–25 µm L/S (Line/Space) with excellent profile control
```

#### 8.1.2 mSAP vs. Subtractive vs. SAP

| Parameter | Subtractive | mSAP | SAP (Full Additive) |
|---|---|---|---|
| **Minimum L/S** | 50–75 µm | 15–30 µm | 5–15 µm |
| **Copper thickness** | 12–35 µm (start as full Cu foil) | 10–18 µm (plated up) | 5–10 µm (plated up) |
| **Etch undercut** | Significant (limits fine pitch) | Minimal (thin seed etch) | None (no etch) |
| **Surface roughness** | Depends on foil | Very smooth (ABF) | Very smooth |
| **Cost** | Lowest | 2–3× subtractive | 3–5× subtractive |
| **Application** | Standard PCBs | Smartphone HDI, 5G modules | IC substrates (FC-BGA) |
| **Yield** | High (mature) | Moderate (improving) | Lower (challenging) |

**Leading mSAP manufacturers**: Unimicron (Taiwan), Ibiden (Japan), Samsung Electro-Mechanics (Korea), AT&S (Austria), Shinko (Japan)

---

### 8.2 GAA Transistors at 2nm

**Gate-All-Around (GAA)** transistors, also known as **nanosheets** or **multi-bridge channel FETs (MBCFETs)**, replace FinFETs as the dominant transistor architecture starting at the 2nm node:

#### 8.2.1 FinFET vs. GAA

| Parameter | FinFET (3nm) | GAA Nanosheet (2nm) |
|---|---|---|
| **Gate control** | Wraps 3 sides of the fin | Wraps all 4 sides of the channel |
| **Channel shape** | Vertical fin (narrow, tall) | Horizontal nanosheets (wide, thin, stacked) |
| **Width adjustability** | Limited (fin pitch quantised) | Flexible (nanosheet width tunable) |
| **Drive current** | Good | 10–20% higher (at same power) |
| **Leakage** | Good | 20–30% lower (better gate control) |
| **Short-channel effects** | Managed to ~3nm | Better control at 2nm and beyond |
| **Manufacturing complexity** | Mature (TSMC N3: HVM since 2023) | Higher (inner spacer, selective removal) |

#### 8.2.2 Foundry Roadmaps (2025–2027)

| Foundry | Node Name | Architecture | HVM Target | Key Features |
|---|---|---|---|---|
| **TSMC** | N2 | GAA Nanosheet | H2 2025 | Backside power delivery (BSPDN) in N2P variant (2026) |
| **Samsung** | SF2 | GAA MBCFET | 2025 | 12% performance or 25% power reduction vs. SF3 |
| **Intel** | 18A (1.8nm equiv.) | RibbonFET (GAA) + PowerVia (BSPDN) | H2 2025 | First to combine GAA + backside power in HVM |
| **TSMC** | A16 (1.6nm equiv.) | GAA + BSPDN | 2026 | Successor to N2P |
| **Samsung** | SF1.4 | GAA | 2027 | — |

**Backside Power Delivery Network (BSPDN)**:
- Traditional: power and signal wires share the same side (front-side) → congestion, IR drop
- BSPDN routes power from the **wafer backside**, freeing front-side metal for signals
- Results: **10–15% logic density improvement**, **30% IR drop reduction**, better signal routing congestion

---

### 8.3 High-NA EUV Lithography

#### 8.3.1 ASML EXE:5200B — The World's Most Advanced Lithography Tool

| Parameter | Low-NA EUV (NXE:3800E) | High-NA EUV (EXE:5200B) |
|---|---|---|
| **Numerical Aperture (NA)** | 0.33 | 0.55 |
| **Resolution (half-pitch)** | ~13 nm | ~8 nm |
| **Wavelength** | 13.5 nm | 13.5 nm |
| **Anamorphic optics** | No (1:1 X, 4:1 Y) | Yes (4:1 X, 8:1 Y reduction) |
| **Field size** | 26 mm × 33 mm | 26 mm × 16.5 mm (half-field) |
| **Throughput** | ~200 WPH (300mm) | ~185 WPH (initial), target >200 WPH |
| **System cost** | ~$200M | ~$380M |
| **Weight** | ~180 tonnes | ~250 tonnes |
| **Clean room footprint** | ~200 m² | ~300 m² |
| **Power consumption** | ~1.5 MW | ~2+ MW |

**Impact**: High-NA EUV enables **single-exposure patterning** of features that currently require expensive **EUV double patterning** (EUVDP). This reduces process complexity (fewer steps, higher yield) at 2nm and below.

**First customer**: Intel received the first EXE:5200 in late 2024. TSMC and Samsung expected to follow in 2025–2026.

#### 8.3.2 EUV Source Physics

EUV light (13.5 nm) is generated by:
1. **Tin (Sn) droplet generation**: 50 µm diameter molten tin droplets at 50,000 droplets/second
2. **Pre-pulse laser**: CO₂ pre-pulse flattens the droplet into a pancake shape
3. **Main pulse laser**: High-power CO₂ laser (~40 kW) hits the flattened droplet
4. **Plasma generation**: Tin plasma reaches >500,000°C, emitting EUV radiation
5. **Collection**: Multilayer Mo/Si mirrors (40+ alternating layers) collect and focus EUV light
6. **Transmission**: Multiple mirrors (11 mirrors in the optical system, each 70% reflective → ~2% total transmission) deliver EUV to the wafer

**Source power**: 500–600W EUV at intermediate focus (IF) for the EXE:5200B (target).

---

### 8.4 3D IC and Chiplet Architecture

#### 8.4.1 Why Chiplets?

Monolithic dies (single large chip) face **yield and cost limits** at advanced nodes:
- Yield decreases exponentially with die area: doubling die area can halve yield at defect-prone advanced nodes
- A 600 mm² monolithic die at N3 might yield 30–40%; four 150 mm² chiplets yield 70–80% each
- **Heterogeneous integration**: Different functions at different optimal nodes (CPU at 3nm, I/O at 7nm, analog at 28nm)

#### 8.4.2 TSMC Advanced Packaging Technologies

| Technology | Description | Interconnect Pitch | Application |
|---|---|---|---|
| **CoWoS-S** (Chip-on-Wafer-on-Substrate with Silicon interposer) | 2.5D: chiplets placed on silicon interposer with TSVs (Through-Silicon Vias) | 40–45 µm bump pitch; 0.5–2 µm interposer L/S | NVIDIA H100/H200/B200 GPU, AMD MI300X |
| **CoWoS-L** | 2.5D with organic interposer + local silicon interconnect (LSI) bridges | 40 µm bump, 2 µm LSI L/S | Cost-effective large-area interposer |
| **CoWoS-R** | 2.5D with RDL (redistribution layer) interposer | 2–5 µm RDL L/S | Networking ASICs |
| **InFO** (Integrated Fan-Out) | Fan-out wafer-level packaging, no substrate needed | 40–50 µm | Apple A-series/M-series SoCs |
| **SoIC** (System on Integrated Chips) | 3D stacking with direct Cu-Cu hybrid bonding (bumpless) | **0.9–9 µm** bond pitch | HBM stacking, future chiplet stacking |
| **3DFabric** | TSMC's umbrella term for CoWoS + InFO + SoIC combined | — | Full 3D IC solutions |

#### 8.4.3 UCIe (Universal Chiplet Interconnect Express)

**UCIe** is an **open standard** for chiplet-to-chiplet communication:

| Parameter | UCIe 1.0 (2022) | UCIe 1.1 (2023) | UCIe 2.0 (expected 2025) |
|---|---|---|---|
| **Data rate** | 4–32 GT/s (per lane) | 4–32 GT/s | Up to 64 GT/s |
| **Bandwidth density** | 165–1,317 GB/s/mm (advanced packaging) | Improved | Higher |
| **Protocol support** | PCIe, CXL (Compute Express Link) | + streaming protocol | + memory protocol |
| **Bump pitch** | 25 µm (standard), 36–55 µm (advanced) | — | — |
| **Packaging** | Standard (organic substrate) + Advanced (silicon bridge/interposer) | — | — |
| **Founding members** | AMD, ARM, ASE, Google, Intel, Meta, Microsoft, Qualcomm, Samsung, TSMC | — | — |

---

### 8.5 Embedded Components in PCBs

#### 8.5.1 Technology

Embedding passive and active components **inside the PCB layers** (rather than mounting them on the surface):

| Component Type | Embedding Method | Benefits |
|---|---|---|
| **Resistors** | Thin-film resistive layer (NiP, NiCr, TaN) patterned and etched during inner-layer processing | Eliminates surface components, saves space, improves high-frequency performance (no pad parasitics) |
| **Capacitors** | Thin dielectric films (BaTiO₃-filled epoxy, ~5 nF/cm²) between copper layers | Ultra-low-inductance decoupling (10× better than SMD caps), reduced PDN impedance |
| **Inductors** | Spiral copper traces on inner layers (low-value, 1–100 nH) | Integrated DC-DC converter passives |
| **Active devices** | Bare die or thinned packaged IC placed in cavity, laminated over, connected via micro-vias | Ultra-thin packages (<0.5 mm total), shortest possible interconnects, best electrical performance |

#### 8.5.2 Challenges

| Challenge | Detail |
|---|---|
| **Thermal management** | Embedded components cannot be cooled by airflow; rely on thermal vias and copper planes for heat spreading |
| **Rework** | Impossible to rework an embedded component — board must be scrapped if component is defective |
| **Testing** | Cannot probe embedded components directly; relies on boundary scan (JTAG) or functional test |
| **Design complexity** | Requires specialised EDA tool support (few tools handle embedded components natively) |
| **Cost** | 2–5× premium over surface-mount; justified only for high-performance or ultra-miniature applications |

**Leaders**: AT&S (Austria) — ECP® (Embedded Component Packaging), TDK — SESUB, Schweizer Electronic — p²Pack

---

### 8.6 CFET (Complementary FET) — Post-GAA Architecture (~2031)

CFET stacks an **NMOS transistor directly on top of a PMOS transistor** (or vice versa), reducing the standard cell footprint by up to **50%** compared to GAA nanosheet.

#### 8.6.1 CFET Structure

```
            Gate Metal
          ┌───────────┐
          │           │
    ┌─────┤  PMOS     ├─────┐   ← Top: PMOS nanosheet(s)
    │     │ Channel   │     │
    │     └─────┬─────┘     │
    │ Source    Gate   Drain │
    │     ┌─────┴─────┐     │
    │     │  NMOS     │     │   ← Bottom: NMOS nanosheet(s)
    │     │ Channel   │     │
    └─────┤           ├─────┘
          └───────────┘
          Gate Metal (shared or separate)
```

#### 8.6.2 Manufacturing Challenges

| Challenge | Details |
|---|---|
| **Thermal budget** | Top device fabrication must not damage the bottom device — limits processing temperature to <600°C for top device (vs. normal 900–1050°C) |
| **Contact routing** | Accessing source/drain of the bottom device through the top device is extremely complex — requires 3D contact schemes |
| **Performance asymmetry** | Top and bottom devices may have different characteristics due to sequential processing |
| **Alignment** | Sub-nm alignment between top and bottom devices required |

#### 8.6.3 Roadmap

| Year | Foundry | Node | Architecture |
|---|---|---|---|
| 2025 | TSMC/Samsung/Intel | 2nm | GAA Nanosheet (HVM) |
| 2026–2027 | TSMC A16, Intel 14A | 1.4–1.6nm | GAA + BSPDN |
| 2028–2029 | R&D | ~1nm | Advanced GAA (narrower sheets, more stacked) |
| 2030–2032 | Early production | Sub-1nm equivalent | **CFET** (initial introduction, likely mixed with GAA) |
| 2033+ | — | — | CFET + 2D materials (MoS₂ channel) + carbon nanotube FETs (exploratory) |

---

### 8.7 India's Semiconductor & PCB Manufacturing Ecosystem Growth

#### 8.7.1 Announced Projects (as of early 2026)

| Project | Investor | Location | Technology | Investment | Status |
|---|---|---|---|---|---|
| **Tata OSAT** | Tata Electronics | Jagiroad, Assam | OSAT (assembly & test) | ₹27,000 Cr (~$3.3B) | Operational (first facility in India) |
| **Tata Semiconductor Fab** | Tata + PSMC (Powerchip) | Dholera, Gujarat | 28nm CMOS foundry | ₹91,000 Cr (~$11B) | Under construction, target 2027–28 |
| **CG Power OSAT** | CG Power + Renesas | Sanand, Gujarat | OSAT (automotive focus) | ₹7,600 Cr (~$920M) | Under construction |
| **Kaynes PCB Fab** | Kaynes Technology | Mysore, Karnataka | 4–30 layer PCB, HDI | ₹2,800 Cr (~$340M) | Phase 1 under construction |
| **AT&S Substrate** | AT&S (Austria) | Anand/Gujarat | IC substrates, ABF | ~€1.7B | Planning/early construction |
| **Micron ATMP** | Micron Technology | Sanand, Gujarat | Memory assembly/test/packaging | $2.75B | Under construction, target 2025 |
| **HSMC Fab** | Hiranandani + Tower Semi | Talegaon, Maharashtra | 65nm specialty (analog, power, RF) | $8–9B | Early planning |

#### 8.7.2 India PCB Market Trajectory

| Year | India PCB Market Size | Import Dependence | Domestic Production |
|---|---|---|---|
| 2022 | ~$4B (demand) | >95% imported | <$200M domestic |
| 2025 | ~$7–8B (demand) | ~85–90% imported | ~$700M–$1B domestic |
| 2028 | ~$12–15B (demand) | ~70% imported (target) | ~$3.5–4.5B domestic |
| 2030 | ~$18–22B (demand) | ~50% imported (target) | ~$9–11B domestic |

**Growth drivers**:
- **Smartphone manufacturing**: Apple suppliers (Foxconn, Pegatron, Tata) assembling iPhones in India — pulling PCB demand
- **Automotive electrification**: 30–40 PCBs per EV (vs. 5–10 in ICE vehicles)
- **Defence and aerospace**: Indigenous electronics for military systems (Atmanirbhar Bharat)
- **5G infrastructure**: 500,000+ base stations requiring RF PCBs
- **Data centres**: Hyperscaler investments (AWS, Azure, Google) driving server motherboard and networking PCB demand

---

## Quick Reference Tables

### EDA Tool Comparison Summary

| Tool | Cost | Layers | SI/PI | AI Features | Open Source |
|---|---|---|---|---|---|
| Altium Designer | $9K–$12K/seat | 64 | Add-on | Schematic review (beta) | No |
| KiCad 8 | Free | Unlimited | External | No | Yes (GPL v3) |
| Cadence Allegro | $25K–$80K/seat | Unlimited | Integrated (Sigrity) | Allegro X AI routing | No |
| Siemens Xpedition | $30K–$60K/seat | Unlimited | HyperLynx | — | No |
| OrCAD | $4K–$18K/seat | 28 | Add-on | — | No |
| Ansys HFSS | $50K–$120K/yr | N/A (EM solver) | Core function | — | No |

### VLSI Tool Landscape

| Function | Synopsys | Cadence | Siemens | Open Source |
|---|---|---|---|---|
| **Synthesis** | Design Compiler | Genus | — | Yosys |
| **Place & Route** | IC Compiler II | Innovus | — | OpenROAD |
| **STA** | PrimeTime | Tempus | — | OpenSTA |
| **Power** | PrimePower | Voltus | — | — |
| **Physical Verification** | IC Validator | Pegasus | Calibre | Magic + KLayout |
| **Formal Verification** | Formality | Conformal | — | — |
| **Simulation** | VCS | Xcelium | Questa | Verilator, Icarus |
| **Emulation** | ZeBu | Palladium | Veloce | — |
| **AI Optimisation** | DSO.ai | Cerebrus | — | — |

---

> **Document compiled**: May 2026
>
> **Contributors**: Computing & EDA Team
>
> **Standards referenced**: IPC-2221B, IPC-4101, IPC-4761, IPC-A-610, IPC-2581, IEEE 1364, IEEE 1800, IEEE 1076, ISO 14644, ISO 8573, ISO 14001, ISO 45001, ANSI/ESD S20.20, SEMI S2, SEMI F5, NFPA 45/318, IATF 16949, ISO 26262, JEDEC, UCIe 1.0/1.1
