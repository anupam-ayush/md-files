# Section 3 — Engineering Disciplines in PCB & Chip Manufacturing

---

## 1. Signal Integrity Engineering — Getting Signals Where They Need to Go

Signal integrity (SI) engineering is the discipline concerned with ensuring that electrical signals arrive at their destinations with sufficient fidelity to be correctly interpreted by the receiving circuitry. As data rates have escalated—from hundreds of megahertz to tens and hundreds of gigabits per second—SI has evolved from a "nice-to-have" check into the primary constraint that drives board stackup design, routing topology, material selection, and even component placement. A single impedance discontinuity or poorly managed via stub can collapse an eye diagram at 32 GT/s, rendering an otherwise flawless PCB non-functional.

---

### 1.1 Controlled Impedance

#### 1.1.1 Fundamentals

Every PCB trace carrying a signal at frequencies above roughly 100 MHz must be treated as a **transmission line**. The characteristic impedance Z₀ of that line is the instantaneous ratio of voltage to current for a travelling wave, and it is set by the trace geometry, the dielectric environment, and the copper thickness. If Z₀ is not controlled—i.e., if it varies along the signal path—reflections occur at every discontinuity, degrading signal quality.

Controlled impedance design requires coordination between the PCB designer (who specifies target impedances) and the fabricator (who adjusts process parameters to hit those targets within tolerance).

#### 1.1.2 Microstrip Z₀ Calculation

A **microstrip** is a trace on an outer copper layer referenced to a ground (or power) plane on the adjacent inner layer. It is the most common high-speed transmission line structure.

**Key geometric parameters:**

| Parameter | Symbol | Typical Range | Description |
|-----------|--------|---------------|-------------|
| Trace width | w | 3–15 mil (75–380 μm) | Width of the copper conductor |
| Dielectric height | h | 3–10 mil (75–254 μm) | Distance from trace bottom to reference plane |
| Relative permittivity | εr | 3.2–4.5 (FR4) | Dielectric constant of the substrate |
| Trace thickness | t | 0.5–2.8 mil (12–70 μm) | Copper thickness (½ oz ≈ 17 μm, 1 oz ≈ 35 μm) |

**Approximate closed-form (IPC-2141 / Wadell):**

For w/h ≤ 1 (narrow trace):

```
Z₀ ≈ (60 / √εeff) · ln(8h/w + w/(4h))
```

For w/h ≥ 1 (wide trace):

```
Z₀ ≈ (120π / √εeff) / (w/h + 1.393 + 0.667·ln(w/h + 1.444))
```

Where the effective dielectric constant:

```
εeff = (εr + 1)/2 + (εr − 1)/2 · (1 + 12·h/w)^(−0.5)
```

> **Practical note:** These closed-form equations are accurate to approximately ±2–3% for standard geometries. Production fabricators use **2D field solvers** (Polar Instruments Si9000e, Ansys 2D Extractor) to compute impedance from actual cross-sectional geometry, accounting for trapezoidal etch profiles, solder mask loading, and copper roughness.

**Example calculation (50 Ω microstrip on FR4):**

- εr = 4.2, h = 4.5 mil, t = 1.4 mil (1 oz Cu), solder mask εr ≈ 3.3
- Required trace width: ≈ 6.8 mil (172 μm)
- Field solver result with trapezoidal etch (top width 5.8 mil, base 7.8 mil): 49.7 Ω

#### 1.1.3 Stripline Z₀

A **stripline** is a trace on an inner copper layer sandwiched between two reference planes. It is fully shielded by the planes above and below, making it inherently less susceptible to EMI radiation and crosstalk than microstrip.

**Symmetric stripline** (trace centered between two planes):

```
Z₀ ≈ (60 / √εr) · ln(4·b / (0.67·π·(0.8·w + t)))
```

Where b = total dielectric thickness between the two planes.

**Asymmetric (offset) stripline:** The trace is not centered between the two reference planes. This is common in multilayer stackups where layer-to-layer prepreg thicknesses differ. Field solvers handle this easily; closed-form equations become significantly more complex.

**Advantages of stripline:**
- Lower radiation (shielded)
- Lower crosstalk (fields confined between planes)
- More predictable impedance (no solder mask or air boundary effects)

**Disadvantages:**
- Slightly higher loss (fields fully in dielectric, higher εr → more dielectric loss)
- Requires at least 4-layer board
- Harder to probe for debug

#### 1.1.4 Coplanar Waveguide (CPW and GCPW)

**Coplanar Waveguide (CPW):** A centre signal trace flanked by coplanar ground conductors on the same layer, with no ground plane below. Impedance is controlled by the trace width (w) and the gap (s) to the coplanar grounds.

**Grounded Coplanar Waveguide (GCPW):** The same structure as CPW but with a ground plane on the adjacent layer below. GCPW is the dominant structure in modern RF and mmWave PCB design.

```
Z₀(GCPW) depends on: w, s, h, εr, t
```

GCPW is preferred for:
- RF and microwave circuits (> 1 GHz)
- Impedance tuning without changing stackup (adjust gap s)
- Superior shielding and return current management
- Component transitions (pad to trace) in RF applications

**Typical GCPW design:** 50 Ω at 77 GHz (automotive radar): w = 8 mil, s = 4 mil, h = 4 mil, on Rogers RO3003 (εr = 3.0, Df = 0.001).

#### 1.1.5 Embedded Microstrip

An **embedded microstrip** is a trace on an inner layer with a single reference plane, but with dielectric above and below the trace. The dielectric above may be a different material or thickness than below. This structure provides partial shielding and intermediate loss characteristics between surface microstrip and stripline.

It is common in stackup designs where a high-speed signal layer is placed one layer below the surface to gain protection from surface contamination and handling damage while retaining some microstrip-like characteristics.

#### 1.1.6 Edge-Coupled Differential Pairs

Edge-coupled differential pairs are the most common differential pair structure. Two parallel traces on the same layer, separated by a controlled gap (space, s). The coupling between the traces splits the impedance into:

- **Odd-mode impedance (Zodd):** Each trace's impedance when driven differentially (opposite polarity). The coupling reduces impedance.
- **Even-mode impedance (Zeven):** Each trace's impedance when driven in common-mode (same polarity). The coupling increases impedance.

```
Zdiff = 2 · Zodd    (Differential impedance)
Zcomm = Zeven / 2   (Common-mode impedance)
```

**Typical targets:**
- USB 3.x / PCIe: Zdiff = 85 Ω (±10%)
- HDMI 2.1: Zdiff = 100 Ω (±10%)
- DDR5: Zdiff = 80 Ω (per JEDEC)
- Ethernet 10GBASE-KR: Zdiff = 100 Ω (±10%)

**Coupling factor (k):** k = (Zeven − Zodd) / (Zeven + Zodd). Tight coupling (k > 0.1) provides better noise rejection but increases routing density challenges. Loose coupling (k < 0.05) simplifies routing but provides less benefit over two independent single-ended traces.

#### 1.1.7 Broadside-Coupled Differential Pairs

In **broadside coupling**, the two traces of a differential pair are on adjacent layers, one directly above the other. This achieves very tight coupling but has significant drawbacks:

- **Advantages:** Very tight coupling, saves lateral routing space
- **Disadvantages:** The two traces see inherently different dielectric environments (one trace has a plane above, the other has a plane below, or the prepreg above and below differ), leading to velocity mismatch and intra-pair skew. Manufacturing tolerance on layer-to-layer registration (±2–3 mil) directly impacts coupling, making impedance control less predictable.

Broadside coupling is rarely used in modern high-speed digital design but finds application in some specialty RF structures (Lange couplers, broadside-coupled stripline filters).

#### 1.1.8 Impedance Tolerance

| Tolerance Class | Typical Spec | Application |
|----------------|--------------|-------------|
| Standard | ±10% | General digital, USB 2.0, SPI, I²C |
| Tight | ±7% | PCIe Gen 3/4, DDR4 |
| Very tight | ±5% | PCIe Gen 5/6, DDR5, 112G SerDes |
| Ultra-tight | ±3% | 224G SerDes, mmWave RF |

Achieving tight tolerance requires:
- Dielectric thickness control: ±0.5 mil (±12.7 μm)
- Etch factor consistency: photoresist adhesion, etchant chemistry, spray parameters
- Low-tolerance dielectric materials (Dk tolerance ±0.05 or better)
- Field solver models validated against TDR measurements on production coupons

**Cost impact:** ±5% impedance tolerance adds approximately 15–25% to bare board fabrication cost relative to ±10%.

#### 1.1.9 TDR Measurement

**Time-Domain Reflectometry (TDR)** is the gold-standard method for measuring characteristic impedance of PCB transmission lines. A fast step (rise time 15–40 ps) is launched into the trace, and reflections from impedance discontinuities are observed.

**Key TDR instruments:**

| Instrument | Manufacturer | Rise Time | Bandwidth | Approx. Cost |
|------------|-------------|-----------|-----------|---------------|
| DSA8300 + 80E10B | Tektronix | 8 ps | ~44 GHz | $80,000–$150,000 |
| DCA-X 86100D + 54754A | Keysight | 7.5 ps | ~50 GHz | $90,000–$160,000 |
| N5227B PNA + TDR | Keysight | — (S-param based) | 67 GHz | $200,000+ |
| ENA E5080B | Keysight | — (VNA) | 20 GHz | $60,000–$120,000 |
| ZNB40 | Rohde & Schwarz | — (VNA) | 40 GHz | $120,000+ |

**Spatial resolution of TDR:** ΔL = rise_time × v_prop / 2. For a 20 ps rise time and propagation velocity of 6 in/ns (FR4): ΔL = 0.020 ns × 6 in/ns / 2 = 0.06 inches (1.5 mm).

**TDR measurement procedure:**
1. Calibrate instrument with known standards (short, open, load, through — SOLT)
2. Connect to test coupon via high-performance SMA/3.5mm connectors
3. Launch step, observe impedance profile
4. De-embed connector and launch transitions
5. Read Z₀ from flat region of impedance trace
6. Record results against target ± tolerance

#### 1.1.10 Coupon Design for Production Testing

Test coupons are small PCB structures included on the production panel (in the panel border or within the array) specifically for impedance testing. They are fabricated identically to the product traces and provide a non-destructive method for verifying impedance compliance.

**Coupon design best practices (per IPC-2141 and IPC-TM-650 2.5.5.7):**
- Include coupons for every unique impedance target in the stackup
- Coupon traces must replicate the exact layer, width, and spacing of product traces
- Minimum coupon length: 6 inches (150 mm) for stable TDR reading
- Launch pads designed for SMA or microprobe connection
- Ground vias surrounding launch pads
- Coupons located in multiple panel positions to capture process variation
- Each panel gets tested; results recorded in the Certificate of Conformance (CoC)

---

### 1.2 Differential Pairs

#### 1.2.1 Odd-Mode and Even-Mode Impedance

When two coupled transmission lines are driven with signals of equal amplitude:
- **Odd mode:** Signals are opposite polarity (V₁ = +V, V₂ = −V). The virtual ground plane between the traces lowers each trace's impedance to Zodd.
- **Even mode:** Signals are same polarity (V₁ = +V, V₂ = +V). No current flows between traces; mutual inductance increases each trace's impedance to Zeven.

**Fundamental relationships:**

```
Zdiff = 2 · Zodd                    (Differential impedance)
Zcomm = Zeven / 2                   (Common-mode impedance)
Zodd = Z₀ · (1 − k)                (Approximate for weak coupling)
Zeven = Z₀ · (1 + k)               (Approximate for weak coupling)
```

Where Z₀ is the uncoupled single-ended impedance of each trace and k is the coupling coefficient.

**Example:** For 100 Ω Zdiff with loosely coupled edge-coupled microstrip:
- Target Zodd = 50 Ω, Zeven ≈ 62 Ω
- Single-ended Z₀ ≈ 55 Ω (uncoupled)
- Coupling coefficient k ≈ 0.09

#### 1.2.2 Skew Matching and Phase Skew

**Intra-pair skew** is the difference in propagation delay between the two traces of a differential pair. Even small skew converts differential-mode energy into common-mode energy, which:
- Degrades the differential eye diagram
- Increases EMI (common-mode currents radiate more efficiently)
- Reduces timing margin

**Skew budget:**

| Interface | Max Intra-Pair Skew | Corresponding Length Mismatch (FR4) |
|-----------|-------------------|--------------------------------------|
| PCIe Gen 5 (32 GT/s) | ≤ 2 ps | ≈ 12 mil (0.3 mm) |
| USB4 (40 Gbps) | ≤ 3 ps | ≈ 18 mil (0.46 mm) |
| DDR5 (data) | ≤ 1 ps | ≈ 6 mil (0.15 mm) |
| 112G SerDes | ≤ 1 ps | ≈ 6 mil (0.15 mm) |

**Sources of intra-pair skew:**
1. **Length mismatch:** One trace physically longer (e.g., around a via or pad)
2. **Glass-weave effect (fiber weave):** One trace runs over a glass bundle (εr ≈ 6.1) while the other runs over resin (εr ≈ 3.2). This creates velocity skew even when physical lengths match. Mitigation: use spread-glass or flat-glass fabrics (1035, 1067, 1078), or route at non-zero angles to the weave (10.6°, 14.0° diagonal).
3. **Reference plane irregularities:** Voids, splits, or copper pours in the reference plane under one trace but not the other.

#### 1.2.3 Length Tuning (Accordion / Serpentine)

When one trace of a pair is physically shorter (e.g., the inner trace on a curve), length compensation is added using serpentine or accordion patterns:

**Design rules for serpentine tuning:**
- **Amplitude:** The depth of each serpentine "bump." Keep as small as practical (≤ 3× trace width).
- **Segment length:** Each serpentine segment should be ≤ λ/10 at the signal's Nyquist frequency to avoid creating a resonant stub.
- **Coupling between adjacent segments:** Maintain ≥ 3× trace width between parallel segments to avoid self-coupling, which alters impedance and effective length.
- **Placement:** Apply tuning as close to the mismatch source as possible (immediately after a via pad, for example).

#### 1.2.4 Intra-Pair Spacing

The gap between the two traces in a differential pair controls coupling and therefore differential impedance.

- **Tight coupling (s ≤ w):** Strong coupling, lower Zdiff for given Z₀, better noise rejection, but more sensitive to etch variation (impedance tolerance harder to hold).
- **Loose coupling (s > 3w):** Traces behave nearly as independent single-ended lines, Zdiff ≈ 2·Z₀, less sensitive to spacing variation, easier to manufacture.

**Industry practice for PCIe/USB:** s ≈ 1–2× trace width (moderate coupling).

#### 1.2.5 Routing Rules for Differential Pairs

1. **Maintain reference plane continuity:** Never route a differential pair across a reference plane split or gap. Return current must have a continuous path.
2. **Avoid reference plane changes:** If a differential pair must change reference layers (via transition), include return-path vias (stitching vias) adjacent to the signal vias.
3. **Maintain symmetry:** Both traces should see identical dielectric environments. Avoid routing one trace over a copper pour and the other over bare dielectric.
4. **Keep pair-to-pair spacing ≥ 5× intra-pair spacing** to minimize inter-pair crosstalk.
5. **Route at constant spacing:** Maintain intra-pair spacing across the entire route. Tools like Altium Designer, Cadence Allegro, and Siemens Xpedition enforce this automatically with interactive differential-pair routing modes.

---

### 1.3 Via Stubs

#### 1.3.1 Via as Transmission Line

A plated through-hole via is not simply a conductor connecting two layers—it is a short section of transmission line with its own characteristic impedance (typically 25–40 Ω for standard via geometries, compared to 50 Ω traces). This impedance discontinuity causes reflections, but for short vias at moderate frequencies, these reflections are manageable.

The more damaging effect is the **via stub**: the unused portion of the via barrel extending beyond the signal's destination layer.

#### 1.3.2 Stub Resonance Frequency

The via stub behaves as a quarter-wave resonant structure. At the resonant frequency, the stub presents a short circuit to the signal, causing a deep null in the channel's insertion loss.

```
fres = c / (4 · lstub · √εr)
```

Where:
- c = speed of light (3 × 10⁸ m/s)
- lstub = physical length of the stub
- εr = effective dielectric constant surrounding the via

**Example:** A via in a 2.4 mm (93 mil) thick board connecting layer 1 to layer 3, with a stub extending from layer 3 to layer 12 (bottom). If lstub = 1.8 mm and εr = 4.0:

```
fres = (3 × 10⁸) / (4 × 1.8 × 10⁻³ × √4.0) = 20.8 GHz
```

At 20.8 GHz, the channel has a deep insertion loss notch (often > 20 dB). For a 28 Gbaud NRZ signal (PCIe Gen 5), the Nyquist frequency is 14 GHz—this stub is marginally acceptable. For 56 Gbaud PAM4 (PCIe Gen 6), the Nyquist is 28 GHz, and the stub must be removed.

**Rule of thumb:** If fres < 2 × Nyquist frequency, the stub must be mitigated.

#### 1.3.3 Anti-Pad Sizing

The **anti-pad** (clearance hole in the reference plane around the via) affects via impedance and the return current path.

- **Small anti-pad:** Lower via impedance (more capacitive coupling to plane), smaller impedance discontinuity, but tighter manufacturing tolerance required.
- **Large anti-pad:** Higher via impedance, bigger discontinuity, but more manufacturing margin.

**Typical anti-pad diameters:**
- Via drill: 10 mil (254 μm), pad: 18 mil (457 μm), anti-pad: 28 mil (711 μm)
- For high-speed: optimise anti-pad to match via impedance to 50 Ω as closely as possible (often 20–24 mil anti-pad for a 10 mil drill).

#### 1.3.4 Back-Drilling

**Back-drilling** (controlled-depth drilling) is the primary production method for removing via stubs. A larger drill bit (typically 8–12 mil larger than the via drill) is used to drill from the bottom of the board up to a controlled depth, removing the plated copper barrel of the stub.

**Process parameters:**
- **Depth accuracy:** ±4 mil (±100 μm) is standard; ±2 mil (±50 μm) for premium
- **Stub residual length:** Typically 6–10 mil remaining stub after back-drill
- **Drill bit:** Carbide, 2-flute, diameter matched to anti-pad size
- **Registration:** X-ray alignment to locate via centres (the back-drill hole must be concentric with the original via)
- **Equipment:** Schmoll Maxi Series, Hitachi Mark-60, Excellon Cobra II

**Cost impact:** Back-drilling adds $2–$8 per board (depending on number of back-drilled vias, board thickness, and volume), plus approximately 10–15% schedule extension.

**Alternatives to back-drilling:**
1. **Blind/buried vias:** Eliminate the stub entirely but add significant fabrication cost and complexity (sequential lamination).
2. **Via-in-pad with selective depth:** Use microvias (laser-drilled) for high-speed transitions.
3. **Controlled-depth counterbore:** Mill out the stub region (less common).

#### 1.3.5 Via Transitions (Dog-Bone, Via-in-Pad)

**Dog-bone via:** A short trace (neck-down) connects the component pad to a via offset from the pad. This is the simplest transition but adds inductance and length.

**Via-in-pad:** The via is placed directly in the centre of the component pad. The via must be filled (copper fill or conductive epoxy fill) and planarised (capped with copper) to provide a flat surface for soldering. This minimises stub length and transition inductance.

**Via-in-pad process:** Via filling → copper capping → planarisation → inspection. Cost adder: $1–$5 per board.

#### 1.3.6 Via Modeling Approaches

| Model Type | Complexity | Accuracy | Use Case |
|------------|-----------|----------|----------|
| Simple LC (lumped) | Low | ±20% | Quick estimation, < 5 GHz |
| Pi-model | Medium | ±10% | Moderate speeds, 5–15 GHz |
| Distributed (cascaded T-lines) | Medium-High | ±5% | 15–30 GHz |
| Full-wave 3D EM | Very High | ±1–2% | > 25 GHz, critical transitions |

**3D EM simulation tools:**
- Ansys HFSS (Finite Element Method, $50,000–$150,000/seat/year)
- CST Studio Suite (Dassault Systèmes, FIT/FDTD/FEM, $40,000–$120,000/seat/year)
- Cadence Clarity 3D Solver (Method of Moments + FEM, $60,000–$180,000/seat/year)
- Keysight EMPro (FDTD/FEM, $30,000–$80,000/seat/year)

---

### 1.4 Power Delivery Network (PDN) Design

#### 1.4.1 Target Impedance

The PDN must provide stable voltage to ICs across all frequencies from DC to several hundred MHz. The fundamental design equation:

```
Ztarget = Vdd × ripple% / Imax
```

**Example:** For a processor with Vdd = 0.85 V, 3% ripple tolerance, Imax = 120 A:

```
Ztarget = 0.85 × 0.03 / 120 = 0.21 mΩ
```

This extremely low impedance must be maintained from DC to several hundred MHz. No single component can achieve this—the PDN is a distributed network of components, each dominating in a specific frequency band.

#### 1.4.2 Frequency-Domain Analysis

The PDN impedance profile (|Z(f)| vs frequency) is the central tool for PDN design. It is viewed as a "mountain" that must be kept below the target impedance "ceiling" at all frequencies.

**Frequency bands and dominant components:**

| Frequency Band | Dominant Component | Mechanism |
|---------------|-------------------|-----------|
| DC – 1 kHz | VRM (Voltage Regulator Module) | Active regulation loop, output capacitance |
| 1 kHz – 1 MHz | Bulk capacitors (100 μF – 1 mF, electrolytic/polymer) | ESR-dominated impedance |
| 1 MHz – 100 MHz | MLCC decoupling (100 nF – 10 μF) | Capacitive reactance, ESL-limited above SRF |
| 100 MHz – 1 GHz | PCB plane capacitance + on-die capacitors | Cavity resonance, spreading inductance |
| > 1 GHz | On-die decoupling | IC package and die-level capacitance |

#### 1.4.3 Decoupling Capacitor Strategy

**Hierarchical approach:**

1. **Bulk capacitors (100–470 μF):** Placed near VRM output. Polymer aluminium or tantalum. Provide energy storage and low-frequency decoupling. ESR ≈ 5–20 mΩ, ESL ≈ 1–5 nH.

2. **Mid-range MLCC (1–10 μF, 0603/0402):** Placed within 200 mil of IC power pins. X5R/X7R dielectric. Multiple values used to broaden effective frequency range. ESR ≈ 2–10 mΩ, ESL ≈ 0.5–1 nH.

3. **High-frequency MLCC (10–100 nF, 0201/01005):** Placed as close as physically possible to power pins (inside BGA escape). C0G/NP0 dielectric for critical applications. ESR ≈ 10–50 mΩ, ESL ≈ 0.2–0.5 nH.

4. **On-die capacitance (5–50 nF per core):** Integrated into the silicon die by the chip designer. Provides decoupling above ~500 MHz.

#### 1.4.4 Anti-Resonance

When two capacitors of different values are placed in parallel, their parallel combination creates an **anti-resonance peak** at a frequency between their individual self-resonant frequencies (SRFs). At anti-resonance, the impedance can spike significantly above the target.

**Mitigation strategies:**
- Use capacitor values spaced by a factor of ~10× to keep anti-resonance peaks manageable
- Add sufficient parallel capacitors to reduce the Q of each resonance (ESR damping)
- Use dedicated damping resistors in series with specific capacitors (rarely practical for cost/area reasons)
- Verify with simulation before manufacturing

#### 1.4.5 PDN Simulation Tools

| Tool | Vendor | Capability | Approx. Cost |
|------|--------|-----------|---------------|
| SIwave | Ansys | Full-wave PDN impedance, DC IR drop, AC analysis, resonance | $30,000–$80,000/yr |
| PowerDC | Cadence (Sigrity) | DC IR drop, current density, voltage drop | $20,000–$60,000/yr |
| PowerSI | Cadence (Sigrity) | AC impedance, S-parameter extraction, decap optimisation | $40,000–$100,000/yr |
| HyperLynx Power Integrity | Siemens EDA | DC drop and AC impedance analysis | $15,000–$40,000/yr |
| Keysight PathWave ADS | Keysight | Circuit-level PDN simulation, EM co-simulation | $25,000–$80,000/yr |

**DC IR drop analysis** verifies that voltage at every IC pin is within the specified tolerance (typically Vdd ± 3–5%) under worst-case current loading. It accounts for copper sheet resistance, via resistance, and plane current crowding.

**AC impedance analysis** sweeps frequency from DC to GHz, computing the impedance seen at each IC power pin, including all decoupling capacitors, plane parasitics, and VRM output impedance.

---

### 1.5 EMC/EMI

#### 1.5.1 Radiated Emission Mechanisms

Every current loop in a PCB is a potential antenna. Radiated emissions arise from:

1. **Differential-mode (DM) currents:** The intended signal current flowing in the trace and returning through the reference plane. The loop area is small (trace height above plane × trace length). DM radiation increases at 20 dB/decade with frequency.

2. **Common-mode (CM) currents:** Unintended currents flowing in the same direction on both signal and return conductors, with the return through a large, undefined loop (chassis, cables). CM currents are typically 100–1000× smaller than DM currents but radiate far more efficiently because the antenna loop area is enormous (cable length × cable-to-ground distance).

**Key insight:** ICM (common-mode current) drives radiation. The radiated electric field from a small loop:

```
E = 1.316 × 10⁻¹⁴ · f² · A · I / r   (V/m)
```

Where f is frequency (Hz), A is loop area (m²), I is current (A), r is distance (m).

#### 1.5.2 Filtering Strategies

| Filter Type | Configuration | Application | Frequency Range |
|-------------|--------------|-------------|-----------------|
| LC (L-C) | Series L + shunt C | Power line filtering | 1–100 MHz |
| π-filter | C-L-C | High-attenuation power/signal filtering | 10 MHz – 1 GHz |
| T-filter | L-C-L | Source impedance matching | 1–500 MHz |
| Ferrite bead | Series impedance (resistive above SRF) | High-frequency CM/DM suppression | 10 MHz – 1 GHz |
| Common-mode choke | Coupled inductors | CM current suppression on differential pairs | 1 MHz – 1 GHz |

**Ferrite bead selection:** Characterised by impedance at 100 MHz (e.g., 600 Ω @ 100 MHz). Key parameters: DC resistance (RDC), rated current, SRF. Manufacturers: Murata (BLM series), TDK (MPZ series), Würth Elektronik (WE-CBF).

#### 1.5.3 Shielding Effectiveness

The shielding effectiveness of an enclosure is:

```
SE = A + R + B   (dB)
```

Where:
- **A** = Absorption loss: energy dissipated as heat in the shield material. Increases with thickness, frequency, conductivity, and permeability.
- **R** = Reflection loss: impedance mismatch at shield boundaries. Higher for electric fields (high-impedance sources) than magnetic fields.
- **B** = Multiple reflection correction: significant only when A < 15 dB (thin shields at low frequencies).

**Practical PCB-level shielding:**
- Board-level shields (stamped or formed metal cans): 20–60 dB SE, soldered to ground pads
- Conformal board-level shields (sputtered or plated metal on moulded plastic): 40–80 dB SE
- Manufacturers: Laird Connectivity, Leader Tech, TE Connectivity

#### 1.5.4 PCB Layout Techniques for EMC

1. **Continuous reference planes:** Minimise slots, splits, and gaps in ground and power planes.
2. **Return current management:** Place stitching vias at every layer transition.
3. **Guard traces:** Grounded traces alongside sensitive signals (limited effectiveness above 1 GHz).
4. **3W rule:** Space traces ≥ 3× trace width centre-to-centre for < 70% crosstalk reduction (6W for < 98%).
5. **Component placement:** Place high-speed ICs close together to minimise trace length. Keep clocks and high-speed buses away from board edges and connectors.
6. **Edge radiation:** Terminate ground planes with a continuous ring of vias (via fence) near board edges to suppress cavity-mode radiation.
7. **Cable entry/exit:** All I/O connectors on one edge of the board, with continuous ground pour and filtering at the connector.

#### 1.5.5 EMC Standards

| Standard | Scope | Key Limits |
|----------|-------|-----------|
| CISPR 32 (EN 55032) | Multimedia equipment emissions | Class A (commercial), Class B (residential) |
| FCC Part 15 Subpart B | Unintentional radiators (US market) | Class A (commercial), Class B (residential) |
| IEC 61000-4-2 | ESD immunity | ±4 kV contact, ±8 kV air (Level 3) |
| IEC 61000-4-3 | Radiated immunity | 3 V/m (residential), 10 V/m (industrial) |
| IEC 61000-4-4 | EFT/burst immunity | ±1 kV signal, ±2 kV power (Level 3) |
| IEC 61000-4-5 | Surge immunity | ±1 kV L-L, ±2 kV L-E (Level 3) |
| IEC 61000-4-6 | Conducted immunity | 3 Vrms (residential), 10 Vrms (industrial) |
| MIL-STD-461G | Military EMC requirements | RE102, CE102, RS103, CS114 |
| CISPR 25 | Automotive component emissions | Class 5 (most stringent) |

**Testing facility requirements:**
- Semi-anechoic chamber (SAC) or Open Area Test Site (OATS) for radiated emissions
- LISN (Line Impedance Stabilisation Network) for conducted emissions
- Chamber cost: $500,000–$5,000,000 (depending on size, frequency range, and absorber quality)
- Accredited test labs (e.g., UL, TÜV, Intertek, SGS) charge $5,000–$50,000 per test campaign

---

### 1.6 High-Speed Interfaces

#### 1.6.1 PCIe Gen 5 and Gen 6

| Parameter | PCIe Gen 5 | PCIe Gen 6 |
|-----------|-----------|-----------|
| Data rate | 32 GT/s per lane | 64 GT/s per lane |
| Encoding | 128b/130b NRZ | 128b/130b PAM4 (1-bit-per-symbol → 2-bits-per-symbol) |
| Baud rate | 32 GBaud | 32 GBaud (same symbol rate as Gen 5!) |
| Lane bandwidth | ~3.94 GB/s | ~7.88 GB/s |
| Channel loss budget | 28–36 dB @ 16 GHz | 28–36 dB @ 16 GHz (same Nyquist) |
| BER target | 10⁻¹² (post-FEC: 10⁻¹⁵) | 10⁻⁶ raw (post-FEC: 10⁻¹⁵) |
| Equalization | CTLE + DFE (receiver) | CTLE + DFE + FFE (TX and RX, more taps) |
| FEC | Optional (Gen 5.0) | Mandatory (FLIT-mode, CRC + retry) |

**PCB design implications:**
- Ultra-low-loss dielectric materials (Dk < 3.5, Df < 0.003 at 16 GHz): Megtron 6/7 (Panasonic), TU-872 (TUC), IS680 (Isola)
- Via stub removal mandatory (back-drill or blind vias)
- Impedance tolerance: ±5% or tighter
- Trace routing: minimise via transitions, maintain continuous reference planes

#### 1.6.2 DDR5

| Parameter | DDR5 |
|-----------|------|
| Data rate | 4800–8400+ MT/s (JEDEC roadmap extends beyond 8800 MT/s) |
| Topology | Point-to-point (single DIMM per channel) |
| Voltage | 1.1 V (VDD), on-DIMM PMIC |
| Impedance | 40 Ω single-ended (DQ), 80 Ω differential (DQS, CK) |
| Equalization | Decision Feedback Equalization (DFE) in DRAM |
| New features | On-die ECC, burst length 16, bank groups doubled |

**Routing challenges:**
- DQ-to-DQS length matching: ±2 ps (≈ ±12 mil in FR4)
- Address/command signals: 2× data rate clocking (DDR5 uses 2:1 ratio)
- PMIC power integrity: On-DIMM VRM adds power integrity constraints

#### 1.6.3 USB4

| Parameter | USB4 Gen 3×2 |
|-----------|-------------|
| Data rate | 40 Gbps (2 × 20 Gbps lanes) |
| Protocol | Tunnelling (PCIe, DisplayPort, USB 3.x over USB4 fabric) |
| Impedance | 85 Ω ± 5% (differential) |
| Connector | USB Type-C |
| Channel loss | ≤ 20 dB @ 10 GHz |
| Equalization | CTLE + DFE |

**USB4 Version 2.0** extends to **80 Gbps** (3 × 20 + 1 × 20 asymmetric or 2 × 40 Gbps) using PAM3 signalling at ~26.7 GBaud.

#### 1.6.4 224G SerDes

The frontier of electrical signalling in data centre, AI/ML, and networking applications.

| Parameter | 224G SerDes (IEEE 802.3dj) |
|-----------|--------------------------|
| Data rate | 224 Gbps per lane |
| Modulation | PAM4 (112 GBaud) |
| Nyquist frequency | 56 GHz |
| Equalization | Full DSP: FFE (TX) + CTLE + DFE (RX) + MLSE |
| BER target | 10⁻⁵ raw → 10⁻¹³ post-FEC (RS-FEC) |
| Channel reach | ≤ 40 dB @ 56 GHz (chip-to-chip), ≤ 30 dB (chip-to-module) |
| Dielectric requirement | Ultra-low-loss: Df < 0.002 at 56 GHz |
| PCB material | Megtron 7, TU-933+, or organic interposer substrates |

**Channel loss budget analysis:**

```
Total loss = PCB trace loss + via losses + connector loss + package loss
           = 12 dB (PCB) + 3 dB (vias) + 6 dB (connector pair) + 4 dB (package × 2)
           = 25 dB typical chip-to-chip
```

The remaining margin (40 − 25 = 15 dB) is consumed by crosstalk, reflections, and manufacturing variation.

#### 1.6.5 Eye Diagram Analysis

The **eye diagram** is the superposition of all possible bit sequences, overlaid in time, showing the signal at the receiver. Key metrics:

- **Eye height:** Vertical opening (voltage margin). Must exceed receiver sensitivity.
- **Eye width:** Horizontal opening (timing margin). Must exceed receiver sampling uncertainty.
- **Jitter:** Timing variation at threshold crossings. Decomposed into deterministic (DJ) and random (RJ).
- **BER contour:** Probability of bit error as a function of sampling point. The eye opening at BER = 10⁻¹² is the "statistical eye."

**BER targets:**

| Interface | Raw BER Target | Post-FEC BER |
|-----------|---------------|--------------|
| PCIe Gen 5 | 10⁻¹² | 10⁻¹⁵ |
| PCIe Gen 6 | 10⁻⁶ | 10⁻¹⁵ |
| 112G SerDes | 10⁻⁶ | 10⁻¹⁵ |
| 224G SerDes | 10⁻⁵ | 10⁻¹³ |

---

## 2. Thermal & Mechanical Engineering — Managing Heat and Stress

Heat is the enemy of electronic reliability. Every 10°C increase in junction temperature roughly halves the mean time between failures (MTBF) of a semiconductor device (Arrhenius model). Mechanical stress—from CTE mismatch, vibration, and shock—attacks solder joints, wire bonds, and substrate interfaces. Thermal and mechanical engineering in PCB and IC manufacturing is about predicting, managing, and mitigating these failure mechanisms.

---

### 2.1 Thermal Resistance Network

#### 2.1.1 Fundamentals

The flow of heat from a semiconductor junction to the surrounding environment is analogous to the flow of current through a series of resistors:

```
Tj = Ta + P × θJA
```

Where:
- Tj = Junction temperature (°C)
- Ta = Ambient temperature (°C)
- P = Power dissipation (W)
- θJA = Junction-to-ambient thermal resistance (°C/W)

**Decomposition of θJA:**

```
θJA = θJC + θCS + θSA
```

| Parameter | Name | Typical Values | Description |
|-----------|------|---------------|-------------|
| θJC | Junction-to-case | 0.1–15 °C/W | Through the IC package (die attach, lead frame/substrate, mould compound) |
| θCS | Case-to-sink | 0.1–1.0 °C/W | Through thermal interface material (TIM) |
| θSA | Sink-to-ambient | 0.5–20 °C/W | Through heat sink to surrounding air |
| θJA | Junction-to-ambient | 10–100 °C/W | Total from junction to ambient (without heat sink: 30–80 °C/W typical) |

#### 2.1.2 Thermal Interface Materials (TIM)

TIMs fill the microscopic air gaps between the IC package surface and the heat sink, replacing air (thermal conductivity k ≈ 0.026 W/mK) with a higher-conductivity material.

| TIM Type | Thermal Conductivity (W/mK) | Bond Line Thickness | Application |
|----------|---------------------------|--------------------|----|
| Thermal grease (silicone-based) | 1–5 | 25–100 μm | Standard IC cooling |
| High-performance paste (e.g., Thermal Grizzly Kryonaut) | 8–14 | 25–50 μm | Enthusiast/server CPUs |
| Phase-change materials (Honeywell PTM7950) | 3–8 | 25–75 μm | Consistent long-term performance |
| Thermal pads (silicone + filler) | 1–6 | 0.5–5 mm | Gap-filling, component-to-chassis |
| Liquid metal (Ga-In-Sn alloy) | 20–80 | 10–30 μm | Ultra-high-performance (corrosion risk) |
| Indium foil | 81 | 25–125 μm | Aerospace, military, high-reliability |
| Graphite sheet (Panasonic PGS) | 700–1950 (in-plane) | 25–100 μm | Lateral heat spreading |

#### 2.1.3 Heat Sink Design

**Natural convection heat sinks:**
- Fin spacing ≥ 6–10 mm (to allow natural airflow development)
- Material: Extruded aluminium (k ≈ 180–205 W/mK), die-cast aluminium, or copper (k ≈ 400 W/mK)
- θSA = 3–20 °C/W (depends on size and orientation)

**Forced convection heat sinks:**
- Fin spacing: 1–3 mm (air velocity 1–3 m/s)
- θSA = 0.3–5 °C/W
- Fan types: Axial (high airflow), centrifugal/blower (high static pressure)
- Heat pipe integration: sintered or grooved wick, 50–300 W capacity per pipe

**Advanced cooling technologies:**
- Vapour chambers: 2D heat spreading for high-density applications (GPU/CPU IHSs)
- Cold plates (liquid cooling): θSA < 0.1 °C/W, flow rate 0.5–2 LPM, coolant: water/glycol or dielectric fluid
- Immersion cooling: Full server immersion in dielectric fluid (3M Novec, Shell Immersion Cooling Fluid), PUE < 1.03

**Equipment and simulation tools:**
- ANSYS Icepak: CFD-based electronic cooling simulation ($15,000–$50,000/yr)
- Siemens Simcenter FloTHERM: Board- and system-level thermal simulation ($20,000–$60,000/yr)
- 6SigmaET (Future Facilities): Data centre airflow and thermal management ($10,000–$40,000/yr)

---

### 2.2 Thermal Via Arrays

#### 2.2.1 Thermal Conductivity Through Vias

FR4 epoxy has extremely poor thermal conductivity (k ≈ 0.25–0.3 W/mK through-thickness). Copper, by contrast, has k ≈ 385–400 W/mK. Thermal vias provide a copper path through the PCB to conduct heat from surface-mounted power devices to internal planes, bottom copper pours, or chassis-mounted heat sinks.

**Effective thermal conductivity of a via array:**

```
keff = kCu × ACu / Atotal + kFR4 × AFR4 / Atotal
```

For a single copper-filled via (10 mil drill): ACu = π × (5 mil)² = 78.5 mil². For a 1 mm pitch via array over a 10 × 10 mm thermal pad: 100 vias. Fractional copper area ≈ 100 × 78.5 / (10,000 × 10,000 / 645.16) ≈ 5.1%. Even at 5% copper fill, keff ≈ 20 W/mK — an 80× improvement over bare FR4.

**Via types for thermal management:**

| Via Type | Drill Diameter | Fill | Thermal Conductivity | Cost |
|----------|---------------|------|---------------------|------|
| Standard PTH (air-filled) | 10–12 mil | Air + thin Cu barrel | Low (~5× FR4) | Lowest |
| Plugged via (epoxy fill) | 10–12 mil | Non-conductive epoxy | Moderate (~10× FR4) | Low |
| Copper-filled via | 8–12 mil | Electroplated Cu | High (~80× FR4) | Moderate-High |
| Coin insertion | — | Press-fit Cu slug | Highest (bulk Cu) | High |

#### 2.2.2 Via-in-Pad Design for Thermal Pads

For BGA and QFN packages with exposed thermal pads, vias are placed directly in the pad for maximum thermal transfer. This requires:

1. **Via filling:** Vias must be filled (conductive or non-conductive) and planarised to prevent solder wicking during reflow.
2. **Array layout:** Vias placed on a regular grid (typically 1.0–1.27 mm pitch) across the thermal pad.
3. **Plating cap:** Copper cap over filled via, minimum 25 μm thickness.

**IPC-2221B/IPC-7093 guidelines:**
- Thermal via drill: ≤ 0.3 mm (12 mil) to minimise solder wicking risk even without fill
- Spacing: ≥ 1.0 mm pitch for standard, ≥ 0.8 mm for filled
- Array coverage: Fill at least 60–80% of the thermal pad area with via array

#### 2.2.3 Thermal Relief Patterns

On internal planes, thermal vias (and component through-hole pins) connect to large copper areas. Without thermal relief, the massive copper plane acts as a heat sink during soldering, making it difficult to achieve solder wetting.

**Thermal relief patterns:**
- **4-spoke thermal relief:** Standard, IPC default, ≥ 0.2 mm spoke width, ≥ 0.25 mm gap
- **2-spoke thermal relief:** Used when thermal performance is more important than solderability
- **Direct connect (no relief):** Maximum thermal performance, used for thermal vias that are not hand-soldered

---

### 2.3 CTE Mismatch

#### 2.3.1 Material CTE Values

| Material | CTE (ppm/°C) | Notes |
|----------|-------------|-------|
| Silicon (die) | 2.6 | Isotropic |
| GaAs | 5.7 | Compound semiconductor |
| Alumina (Al₂O₃) substrate | 6.5–7.0 | Ceramic packages |
| Copper | 16.5 | Lead frame, traces |
| FR4 (in-plane, x-y) | 14–17 | Glass-reinforced direction |
| FR4 (z-axis, through-thickness) | 50–70 (below Tg), 200–300 (above Tg) | Resin-dominated direction |
| SAC305 solder (Sn96.5-Ag3.0-Cu0.5) | 21–23 | Lead-free solder alloy |
| Sn-Pb eutectic (Sn63-Pb37) | 24.7 | Leaded solder (legacy) |
| Underfill epoxy | 25–30 (below Tg), 80+ (above Tg) | Depends on filler loading |
| BT substrate (for IC packages) | 13–15 (in-plane) | Bismaleimide triazine |

#### 2.3.2 CTE Mismatch Failure Mechanisms

The mismatch between silicon (2.6 ppm/°C) and FR4 (14–17 ppm/°C) means that during temperature cycling (e.g., −40°C to +125°C automotive), the PCB expands and contracts far more than the silicon die. This differential expansion creates **shear strain** in the solder joints connecting the component to the board.

**Distance from Neutral Point (DNP):** The maximum shear strain occurs at the solder joints farthest from the geometric centre of the component (the "neutral point"). Larger components (larger DNP) experience greater shear strain and therefore shorter fatigue life.

#### 2.3.3 Solder Joint Fatigue Life — Engelmaier Model

The Engelmaier model (per IPC-SM-785) predicts the number of thermal cycles to failure:

```
Nf = 0.5 × (2εf' / Δγ)^(1/c)
```

Where:
- Nf = Number of cycles to 50% failure (characteristic life)
- εf' = Fatigue ductility coefficient (0.325 for Sn63Pb37, 0.450–0.650 for SAC305 depending on source)
- Δγ = Cyclic shear strain range in the solder joint
- c = Fatigue ductility exponent = −0.442 − 6×10⁻⁴ × Tsm + 1.74×10⁻² × ln(1 + f), where Tsm is mean cyclic temperature and f is cycle frequency (cycles/day)

**Cyclic shear strain:**

```
Δγ = (L_DNP × ΔT × Δα) / h_solder
```

Where:
- L_DNP = Distance from neutral point to outermost solder joint (m)
- ΔT = Temperature range (°C)
- Δα = CTE mismatch = CTEboard − CTEcomponent (ppm/°C)
- h_solder = Solder joint height (standoff height, m)

**Example:** BGA with 45 mm body, DNP = 31.8 mm diagonal, solder ball height = 0.6 mm, ΔT = 100°C, Δα = 12 ppm/°C:

```
Δγ = (31.8 × 10⁻³ × 100 × 12 × 10⁻⁶) / (0.6 × 10⁻³) = 0.0636 (6.36%)
```

This is a large strain range — the joint will fatigue in relatively few cycles. This is why large BGA packages in automotive applications almost always require **underfill**.

#### 2.3.4 Underfill for BGA Reliability

**Underfill** is an epoxy-based material dispensed under a BGA after soldering. It fills the gap between the component and the PCB, mechanically coupling them and distributing thermal strain across the entire interface rather than concentrating it in solder joints.

**Underfill types:**

| Type | Process | Filler Content | CTE | Advantages | Disadvantages |
|------|---------|---------------|-----|-----------|---------------|
| Capillary underfill | Dispense along edge, capillary flow | 60–70% SiO₂ filler | 25–30 ppm/°C | Highest reliability | Slow (flow time), no rework |
| No-flow underfill | Pre-applied before component placement | 40–60% filler | 30–40 ppm/°C | Faster process | Flux compatibility, lower reliability |
| Moulded underfill (MUF) | Compression moulding over entire assembly | 70–85% filler | 10–15 ppm/°C | Very high reliability, package-level | Equipment cost, not field-applicable |
| Corner/edge bond | Adhesive at corners only | None | — | Reworkable, quick | Lower reliability improvement |

**Manufacturers:** Henkel (Loctite), Namics, Zymet, Lord (Parker Hannifin), AI Technology.

---

### 2.4 Warpage Analysis

#### 2.4.1 Mechanisms

PCB warpage (bow and twist) results from:
1. **Residual stress from lamination:** Asymmetric copper distribution, resin flow imbalance, cure shrinkage.
2. **CTE mismatch between copper and resin:** Copper (16.5 ppm/°C) vs. cured resin (40–60 ppm/°C).
3. **Glass transition effects:** Above Tg (typically 170–180°C for high-Tg FR4), the resin modulus drops 10–100×, and z-axis CTE increases dramatically. During reflow (peak 245°C), the board is well above Tg and becomes very compliant.
4. **Moisture absorption:** Resin absorbs 0.1–0.3% moisture by weight, which acts as a plasticiser and alters CTE.

#### 2.4.2 Measurement Standards

**IPC-TM-650, Method 2.4.22:** Specifies measurement of bow and twist using a surface plate and feeler gauge or optical measurement.

- **Bow:** Maximum deviation from planarity measured along any single axis.
- **Twist:** Maximum deviation measured along the diagonal of the board.

**Acceptable limits (IPC-6012E):**
- Surface-mount boards: ≤ 0.75% (ratio of maximum deviation to diagonal length)
- Wave-solder boards (THT): ≤ 1.5%
- BGA area (local warpage): Per IPC-7095, ≤ 0.2 mm across the BGA footprint at reflow temperature

#### 2.4.3 Warpage Simulation

Warpage simulation uses thermo-mechanical FEA (Finite Element Analysis):

**Tools:**
- Ansys Mechanical: Full 3D FEA, viscoelastic material models ($20,000–$80,000/yr)
- MSC Nastran: Structural analysis for PCB assemblies ($15,000–$50,000/yr)
- Siemens Simcenter 3D: Integrated thermal-structural co-simulation ($25,000–$75,000/yr)
- Moldex3D (for IC package warpage): Mould flow + warpage prediction ($20,000–$60,000/yr)

**Design strategies to minimise warpage:**
- Symmetric copper distribution (balance inner and outer layers)
- Symmetric stackup construction (core-based, not all-prepreg)
- Avoid large unbalanced copper pours
- Control resin content and prepreg selection for balanced resin flow
- Pre-bake boards before reflow to remove moisture (125°C, 2–4 hours)

---

### 2.5 IMS (Insulated Metal Substrate)

#### 2.5.1 Construction

IMS boards have three primary layers:

1. **Metal base (1–3 mm):** Aluminium (most common), copper (higher performance), or steel. Provides structural rigidity and heat spreading.
2. **Dielectric layer (50–200 μm):** Thermally conductive but electrically insulating. Filled epoxy or polyimide. Thermal conductivity: 1–12 W/mK (standard: 1–3 W/mK; premium: 5–12 W/mK).
3. **Circuit layer (35–105 μm Cu):** Standard copper foil, patterned by photolithography and etching.

#### 2.5.2 Thermal Performance

| Parameter | Standard FR4 (1.6mm) | IMS (1W/mK dielectric) | IMS (3W/mK dielectric) |
|-----------|---------------------|------------------------|------------------------|
| Thermal resistance (board) | 50–100 °C·cm²/W | 1.0–1.5 °C·cm²/W | 0.3–0.5 °C·cm²/W |
| LED junction temp (1W LED) | > 100°C above ambient | 15–25°C above ambient | 8–12°C above ambient |

#### 2.5.3 Applications

- **LED lighting:** COB (Chip-on-Board) LEDs, street lighting, automotive headlamps. Power density > 1 W/mm² in high-performance applications.
- **Power electronics:** IGBT modules, motor drives, DC-DC converters, EV inverters.
- **Automotive:** ECUs with integrated power stages, ADAS sensor modules.
- **RF power amplifiers:** GaN PA modules for 5G base stations.

**Manufacturers:** Bergquist (Henkel), Heraeus, Ventec (VT-4B series), Polytronics, CCI.

**Cost:** IMS boards cost 2–5× standard FR4 per unit area, depending on dielectric thermal conductivity and base metal.

---

### 2.6 Vibration & Shock

#### 2.6.1 PCB Natural Frequency

The first-mode natural frequency of a rectangular PCB determines its susceptibility to vibration-induced fatigue:

**Simply supported rectangular plate:**

```
fn = (π/2) × √(D / (ρ × h × a⁴))
```

Where:
- D = Flexural rigidity = E × h³ / (12 × (1 − ν²)) (N·m)
- E = Young's modulus of FR4 ≈ 22 GPa (in-plane)
- h = Board thickness (m)
- ρ = Board density ≈ 1850 kg/m³
- a = Board length (longest unsupported span, m)
- ν = Poisson's ratio ≈ 0.15

**Design guideline (Steinberg):** The desired natural frequency should be at least 2× the highest significant excitation frequency. For random vibration environments, fn > 200 Hz is a common minimum target for automotive, > 500 Hz for aerospace.

#### 2.6.2 Steinberg's Fatigue Formula

Dave Steinberg's widely used empirical formula for allowable PCB deflection under vibration:

```
Zmax = 0.00022 × B / (c × h × r × √L)
```

Where:
- Zmax = Maximum allowable single-amplitude deflection at the centre of the board (inches)
- B = Board length (inches, parallel to component)
- c = Constant (1.0 for DIP, 1.26 for PGA, 2.25 for BGA with underfill)
- h = Board thickness (inches)
- r = Relative position factor (1.0 at centre, 0.5 at edge)
- L = Component length (inches)

If the actual deflection exceeds Zmax, solder joint fatigue failure is expected within 20 million cycles (approximately 10⁷ hours at typical excitation).

#### 2.6.3 G-Loading Requirements

| Environment | Random Vibration (PSD) | Shock (half-sine) |
|-------------|----------------------|-------------------|
| Consumer electronics | 0.01–0.05 G²/Hz, 20–500 Hz | 30–50 G, 11 ms |
| Automotive (passenger) | 0.02–0.1 G²/Hz, 10–2000 Hz | 50–100 G, 6 ms |
| Automotive (engine-mounted) | 0.1–0.5 G²/Hz, 10–2000 Hz | 100–200 G, 6 ms |
| Military (MIL-STD-810H) | 0.04–0.2 G²/Hz, 10–2000 Hz | 40–100 G, 11 ms |
| Aerospace (launch vehicle) | 0.1–1.0 G²/Hz, 20–2000 Hz | 100–500 G, 1–10 ms |
| Industrial (IEC 60068) | 0.01–0.1 G²/Hz, 10–500 Hz | 15–50 G, 11 ms |

#### 2.6.4 Mitigation Techniques

- **Conformal coating:** Protects against moisture, contamination, and adds minor vibration dampening. Types: acrylic (AR), polyurethane (UR), silicone (SR), epoxy (ER), parylene (XY). Standards: IPC-CC-830C.
- **Staking (adhesive bonding):** Large/heavy components (transformers, connectors, electrolytic capacitors) bonded to the PCB with structural adhesive. Materials: silicone RTV, epoxy, UV-cure acrylate.
- **Board stiffeners:** Aluminium or steel stiffener plates bonded to the PCB to increase rigidity and raise natural frequency.
- **Edge card guides and wedge locks:** Provide additional support along board edges (military/aerospace enclosures).
- **Vibration isolators:** Rubber grommets or wire rope isolators between the PCB assembly and chassis.

---

## 3. Manufacturing Process Engineering — Fab Floor to Finished Board

Manufacturing process engineering spans the entire journey from raw copper-clad laminate to a populated, tested, and packaged electronic assembly. This section covers the complete PCB fabrication flow, SMT assembly, DFM rules, acceptance standards, and lean manufacturing principles.

---

### 3.1 Complete PCB Fabrication Flow

#### 3.1.1 Inner Layer Processing

**Step 1: Incoming Material Inspection**
- Copper-clad laminate (CCL) sheets, typically 18″ × 24″ or 21″ × 24″ panels
- Materials: FR4 (Shengyi S1000-2, Isola 370HR, ITEQ IT-180A), high-speed (Panasonic Megtron 6, Isola I-Speed), high-Tg (Tg > 170°C)
- Copper foil: Electrodeposited (ED) or rolled annealed (RA), 0.5 oz (17 μm) to 2 oz (70 μm)
- Incoming QC: Check Dk/Df certification, copper thickness, dielectric thickness, moisture content

**Step 2: Clean**
- Chemical cleaning: Alkaline cleaner → acid microetch (sodium persulphate or CuCl₂) → rinse → dry
- Purpose: Remove oxidation, fingerprints, and contaminants from copper surface
- Equipment: Horizontal conveyorised cleaning line (Atotech, Chemcut, PAL)

**Step 3: Coat Photoresist**
- Dry film photoresist (DFR): Laminated onto cleaned copper under heat and pressure
- Common DFR: DuPont Riston, Hitachi Chemical RY-series, Kolon PI
- Thickness: 15–50 μm (38 μm typical for standard features)
- Application: Hot-roll laminator, 105–115°C, 2–4 bar pressure, 1–2 m/min

**Step 4: Expose**
Two primary methods:

| Method | Resolution | Registration | Throughput | Capital Cost |
|--------|-----------|-------------|-----------|-------------|
| Contact/proximity film exposure | 3/3 mil (75/75 μm) | ±1 mil (±25 μm) | High (panel-level) | $50,000–$150,000 |
| Laser Direct Imaging (LDI) | 1/1 mil (25/25 μm) | ±0.3 mil (±8 μm) | Medium | $300,000–$1,500,000 |

- **LDI equipment:** Orbotech (KLA) Nuvogo 800, Limata UV-P400, MIVA Technologies
- LDI uses 355 nm (UV) or 405 nm laser to write the circuit pattern directly onto the photoresist, eliminating the need for a photomask (phototool)
- LDI enables scaling compensation (adjust pattern to match actual panel dimensions after lamination shrinkage)

**Step 5: Develop**
- Chemical developer: 1% sodium carbonate (Na₂CO₃) at 30°C
- Removes unexposed (negative resist) or exposed (positive resist) photoresist
- Equipment: Horizontal conveyorised spray developer (Atotech, Schmid)
- Breakpoint control: Developer clears the resist in a controlled section of the chamber; over-development erodes fine features

**Step 6: Etch**
- Removes unwanted copper (exposed after development)
- Etchant chemistry:
  - **Cupric chloride (CuCl₂):** Most common for inner layers, regenerable, consistent etch rate
  - **Alkaline ammonia (Cu(NH₃)₄Cl₂):** Common for outer layers with tin etch resist
  - **Ammonium persulphate:** Labs and small shops
- Etch parameters: 48–52°C, specific gravity 1.20–1.28 (CuCl₂), spray pressure 1.5–2.5 bar
- **Etch factor:** Ratio of vertical etch depth to horizontal undercut. Typically 2:1 to 4:1. This creates a trapezoidal trace cross-section (wider at base, narrower at top for subtractive etch).
- Equipment: Horizontal spray etcher with top and bottom spray bars (Chemcut, PAL, Atotech)

**Step 7: Strip**
- Remove remaining photoresist
- Chemistry: 3–5% NaOH at 50°C (for dry film resist)
- Equipment: Inline stripper module

**Step 8: AOI (Automated Optical Inspection)**
- Inner layer AOI inspects etched patterns before lamination (defects after lamination are extremely costly to repair)
- Equipment: Orbotech (KLA) InfinityAOI, Camtek Eagle, Mirtec MV-6 OMNI
- Detection: Opens, shorts, width violations, isolation defects, registration errors
- Resolution: 10–15 μm
- Cost per machine: $200,000–$800,000

#### 3.1.2 Lamination

**Oxide / Brown Oxide Treatment:**
Before lamination, inner layer copper surfaces are treated to promote adhesion to the prepreg resin:
- **Brown oxide (reduced oxide):** Sodium chlorite-based process creates a controlled CuO/Cu₂O layer. Being replaced by alternatives due to acid resistance concerns.
- **Alternative treatments:** Organic bonding (MacDermid MaxBond, Atotech BondFilm), provides superior acid resistance for fine-feature HDI.

**Layup:**
- Inner layers, prepreg sheets, and copper foils are stacked in precise registration using alignment pins or optical registration systems.
- Prepreg (pre-impregnated fibreglass): Partially cured (B-stage) resin-impregnated glass fabric. Available in various resin contents (RC) and thicknesses.
- Common prepreg styles: 1080 (2.8 mil, 65% RC), 2116 (4.5 mil, 55% RC), 7628 (7.0 mil, 42% RC)

**Vacuum Lamination Press:**
- Hydraulic press with heated platens
- Process: Ramp to 180°C at 2–4°C/min, 250–400 psi pressure, hold 60–90 min
- Vacuum (< 25 mmHg) removes air to prevent delamination
- Equipment: Burkle, Lauffer, Cedal, JSW
- Capital cost: $500,000–$2,000,000 per press

**Post-Cure (optional):**
- Additional oven cure at 150°C for 2–4 hours to complete cross-linking
- Used for high-reliability or high-Tg applications

#### 3.1.3 Drilling

**CNC Mechanical Drilling:**
- The most common method for through-holes and component holes
- Equipment: Schmoll Maxi Series, Excellon Cobra II, Hitachi Mark series, Posalux
- Spindle speed: 100,000–300,000 RPM (air-bearing spindles)
- Hit rate: 300–600 hits per minute (depends on stack height and drill diameter)
- Stack height: 1–6 panels depending on thickness
- Capital cost: $300,000–$1,500,000 per machine (6-spindle: ~$800,000)

**Drill Bit Selection:**

| Drill Diameter | Type | Max Aspect Ratio | Application |
|---------------|------|-----------------|-------------|
| ≥ 0.3 mm (12 mil) | Standard carbide, 2-flute | 10:1 | Standard through-holes, vias |
| 0.15–0.3 mm (6–12 mil) | Micro-drill, controlled-point | 12:1 | HDI vias, fine-pitch BGAs |
| 0.1–0.15 mm (4–6 mil) | Ultra-micro-drill | 8:1 | Advanced HDI |
| < 0.1 mm (< 4 mil) | Laser drilling preferred | — | Microvias (see below) |

**Backup and Entry Material:**
- **Entry material:** Aluminium foil (0.15 mm) on top — prevents burrs, aids heat dissipation, centres drill bit
- **Backup material:** Phenolic board (1.5 mm) below — prevents exit burrs, protects drill table

**Laser Drilling (for microvias):**
- UV laser (355 nm, Nd:YAG 3rd harmonic): Ablates copper and dielectric, 25–75 μm vias
- CO₂ laser (10.6 μm): Ablates dielectric only (copper must be pre-etched or conformal mask used), 75–150 μm vias
- Equipment: Hitachi VE-5100, ESI (MKS) Geode, Mitsubishi ML605GTW
- Capital cost: $800,000–$3,000,000

**Hole Quality Inspection:**
- Cross-section (microsection) analysis per IPC-TM-650, 2.1.1
- Metrics: Hole wall roughness, nail-heading, resin smear, copper voiding, positional accuracy (±2 mil)

#### 3.1.4 Desmear & Electroless Copper

**Desmear:**
After drilling, resin smear coats the inner copper layer interconnections exposed in the hole barrel. This smear must be removed to ensure reliable electrical connection.

- **Permanganate desmear:** Three-step wet chemical process:
  1. **Solvent swell:** NMP or cyclopentanone-based sweller softens resin
  2. **Permanganate etch:** Alkaline potassium permanganate (KMnO₄, 55–65 g/L, 75–85°C) oxidises and removes smeared resin
  3. **Neutralise/reduce:** Acid neutraliser reduces residual MnO₂ to water-soluble Mn²⁺
- **Plasma desmear:** CF₄/O₂ plasma in a vacuum chamber. Used for PTFE-based materials that resist chemical desmear, or for very high-reliability applications.
- Equipment: Atotech, MacDermid Alpha, Uyemura (chemical); Nordson MARCH, Diener (plasma)

**Electroless Copper Deposition:**
A catalyst-driven chemical reduction process deposits a thin (0.5–1.0 μm) seed layer of copper on the hole wall, making it conductive for subsequent electrolytic plating.

- Process steps: Cleaner/conditioner → microetch → pre-dip → catalyst (PdCl₂/SnCl₂ colloidal) → accelerator → electroless copper bath
- Chemistry: CuSO₄ + formaldehyde (HCHO) reducing agent, alkaline pH 12–13, 30–35°C
- Deposition rate: 1–3 μm/hour
- Equipment: Vertical or horizontal dip tanks (Atotech, MacDermid Alpha, Uyemura)

#### 3.1.5 Panel / Pattern Plating

Two primary approaches for outer layer circuitisation:

**Panel Plating (less common for fine features):**
1. Electroplate copper over entire panel surface to 20–25 μm
2. Apply photoresist, expose, develop (creating resist pattern)
3. Etch exposed copper
4. Strip resist

**Pattern Plating (standard for outer layers):**
1. Apply photoresist, expose, develop (resist covers areas to be etched away)
2. Electroplate copper (20–25 μm) into open areas (traces, pads)
3. Electroplate tin (3–5 μm) as etch resist over copper
4. Strip photoresist
5. Etch exposed copper (alkaline etchant that does not attack tin)
6. Strip tin

**Electrolytic Copper Plating:**
- Chemistry: Acid copper sulphate (CuSO₄·5H₂O 60–90 g/L, H₂SO₄ 180–220 g/L, Cl⁻ 50–70 ppm)
- Additives: Brightener (SPS — bis(3-sulfopropyl) disulfide), leveller (Janus Green B or polymer), carrier (PEG — polyethylene glycol)
- Current density: 1.5–3.0 A/dm² (standard), 3–5 A/dm² (high-throw for high-aspect-ratio holes)
- Temperature: 22–26°C
- Anode: Phosphorised copper (0.04–0.06% P) or insoluble (IrO₂/Ti) with copper dissolution system
- Throwing power: Critical for uniform plating of holes and surfaces. High-throw formulations achieve > 80% knee/surface ratio.
- Equipment: Vertical continuous plating (VCP) lines — Atotech Uniplate, PAL Interlaken, Green Process

#### 3.1.6 Solder Mask

**LPI (Liquid Photo-Imageable) Solder Mask:**
- The dominant solder mask technology for all multilayer PCBs
- Material: Two-component epoxy-acrylate resin with photoinitiators

**Process:**
1. **Coating:** Screen print, curtain coat, or spray coat onto panel. Dry to tack-free (75°C, 30 min).
2. **Expose:** UV exposure through photomask or LDI, polymerising exposed areas
3. **Develop:** 1% Na₂CO₃ removes unexposed mask, opening pads and features
4. **Cure:** Thermal cure 150°C × 60 min (cross-links remaining epoxy)

**Industry-standard solder masks:**
- **Taiyo Ink PSR-4000 series:** PSR-4000 AUS703, PSR-4000 BN (matte finish), PSR-4000 JR (jet-printable)
- **Lackwerke Peters SD 2467 SM-TSM:** European equivalent
- **Sun Chemical Imagecure XV501T-4:** High-performance

**Solder mask specifications:**
- Thickness: 15–25 μm on trace, 10–15 μm between traces
- Registration: ±2–3 mil (±50–75 μm) to copper pattern
- Dam width (between pads): ≥ 3 mil (75 μm) standard, ≥ 2 mil (50 μm) for HDI
- Adhesion: Crosshatch tape test (ASTM D3359), Class 4B or better
- Dielectric strength: > 500 V/mil

#### 3.1.7 Surface Finish

Surface finish protects exposed copper pads from oxidation and provides a solderable surface. The choice affects solderability, shelf life, cost, and reliability.

| Surface Finish | Process | Thickness | Shelf Life | Solderability | Planarity | Wire Bondable | Relative Cost | Key Considerations |
|---------------|---------|-----------|-----------|---------------|-----------|---------------|--------------|-------------------|
| **HASL (Hot Air Solder Levelling)** | Dip in molten solder, blow off excess | 1–40 μm (uneven) | 12+ months | Excellent | Poor (domed pads) | No | 1.0× | Not suitable for fine-pitch < 0.5mm |
| **Lead-free HASL** | Same as HASL, SAC alloy | 1–40 μm | 12+ months | Excellent | Poor | No | 1.1× | Higher temperature (260°C), warpage risk |
| **ENIG (Electroless Nickel Immersion Gold)** | 3–6 μm Ni + 0.05–0.15 μm Au | Ni: 3–6 μm, Au: 0.05–0.1 μm | 12+ months | Very good | Excellent | Au wire only | 2.5–3.5× | Black pad risk (hyper-corrosion), IPC-4552A |
| **OSP (Organic Solderability Preservative)** | Benzimidazole or benzotriazole on Cu | 0.2–0.5 μm | 6 months | Good (1st reflow) | Excellent | No | 0.7× | Degrades with multiple reflows, short shelf life |
| **Immersion Silver (IAg)** | Chemical displacement | 0.1–0.4 μm | 6–12 months | Very good | Excellent | No | 1.5× | Tarnish risk, creep corrosion in high-sulphur environments |
| **Immersion Tin (ISn)** | Chemical displacement | 0.8–1.2 μm | 6 months | Very good | Excellent | No | 1.3× | Tin whisker risk, short shelf life |
| **ENEPIG (Electroless Nickel Electroless Palladium Immersion Gold)** | 3–6 μm Ni + 0.05–0.15 μm Pd + 0.03–0.1 μm Au | Multi-layer | 12+ months | Excellent | Excellent | Al & Au wire | 3.5–5.0× | Universal finish, eliminates black pad |

**Standards:** IPC-4552A (ENIG), IPC-4553A (Immersion Silver), IPC-4554 (Immersion Tin), IPC-4556 (ENEPIG).

#### 3.1.8 Silkscreen → Electrical Test → Routing → Final QC → Packaging

**Silkscreen (Legend Printing):**
- White (or yellow/black) epoxy ink printed on solder mask
- Methods: Screen printing (traditional), inkjet printing (flexible, no screens needed — Orbotech Sprint, Notion Systems)
- Content: Component references (R1, C5, U3), polarity marks, logos, serial numbers, barcodes
- Line width: ≥ 4 mil (100 μm) standard, ≥ 3 mil (75 μm) inkjet

**Electrical Test:**

| Method | Description | Throughput | Fixturing Cost | Application |
|--------|------------|-----------|---------------|-------------|
| **Bed-of-nails** | Universal or dedicated fixture with spring-loaded probes contacting every net | 10–60 seconds/board | $5,000–$50,000 per fixture | High-volume production |
| **Flying probe** | 4–8 moving probes test net-by-net | 2–20 minutes/board | None (programmable) | Prototypes, low volume, high-mix |

- Equipment: Takaya APT-1400F (flying probe), ATG Luther & Maelzer (flying probe), Gardien (bed-of-nails)
- Tests: Continuity (opens), isolation (shorts), impedance (TDR), hi-pot (dielectric strength)
- Standards: IPC-9252A (electrical test requirements)

**Routing/Scoring:**
- Individual boards are separated from the production panel
- **Routing (milling):** CNC router with 2.0–2.4 mm carbide end mills, ±2 mil accuracy
- **V-scoring:** V-shaped groove cut partially through the board, allows snap-out separation. Score depth: 1/3 board thickness per side.
- **Tab routing:** Boards connected by breakaway tabs (2–5 per board edge), often with mouse bites (line of small drilled holes).

**Final QC:**
- Visual inspection (IPC-A-600 criteria for bare boards)
- Dimensional measurement (CMM or optical comparator)
- Microsection analysis (random sample: 1 per lot or per IPC-6012 requirements)
- Certificate of Conformance (CoC) with impedance data, hole copper thickness, and dielectric thickness

**Packaging:**
- Vacuum-sealed with desiccant (MIL-P-116)
- Moisture barrier bag (MBB) for moisture-sensitive PCBs
- Shelf life: 6–12 months in sealed bag (IPC/JEDEC J-STD-033C, MSL considerations for the laminate)

---

### 3.2 SMT Assembly

#### 3.2.1 Stencil Printing

**Stencil Types:**
- **Laser-cut stainless steel:** Standard. 100–200 μm thick (4–8 mil). Cut with fibre or CO₂ laser. E-polished for smooth aperture walls.
- **Electroformed nickel:** Premium. Superior aperture wall smoothness and paste release. Higher cost.
- **Step stencils:** Multiple thickness zones on one stencil (thicker for QFN thermal pads, thinner for fine-pitch QFP).

**Aperture Design:**
The critical parameter is the **area ratio (AR)**:

```
AR = Aperture Area / Aperture Wall Area = (L × W) / (2 × (L + W) × t)
```

Where L, W = aperture dimensions, t = stencil thickness.

- **AR > 0.66:** Good paste release (standard)
- **AR > 0.50:** Acceptable with nano-coated stencils and optimised print parameters
- **AR < 0.50:** Problematic — consider step-down or thinner stencil

**Printing Parameters:**
- Print speed: 20–80 mm/s (slower for fine-pitch)
- Squeegee pressure: 0.3–0.7 kg/cm (just enough to clear stencil surface)
- Separation speed: 0.5–3.0 mm/s (slower for small apertures)
- Under-stencil cleaning: Every 3–10 prints (wet/vacuum/dry cycle)
- Equipment: DEK TQ (ASM), MPM Momentum II (ITW EAE), Yamaha YSP, EKRA SERIO 4000
- Capital cost: $100,000–$400,000

**Solder Paste Types:**

| Type | Powder Size Range | Typical Use |
|------|------------------|-------------|
| Type 3 | 25–45 μm | Standard SMT (0603+, 0.5mm pitch QFP) |
| Type 4 | 20–38 μm | Fine-pitch (0402, 0.4mm pitch) |
| Type 5 | 15–25 μm | Ultra-fine-pitch (0201, 0.3mm pitch) |
| Type 6 | 5–15 μm | Advanced packaging (01005, micro-BGA) |

- Alloys: SAC305 (Sn96.5Ag3.0Cu0.5) — standard lead-free; SAC105 (low-Ag for cost); SnBi (low-temp 138°C liquidus)
- Paste suppliers: Indium Corporation (Indium8.9HF), Alpha (OM-565), Senju (M705-GRN360), Kester (NXG1)

**SPI (Solder Paste Inspection):**
- 3D measurement of paste deposits: volume, height, area, offset
- Equipment: Koh Young KY8030-3, CyberOptics SE500, Mirtec MS-11e
- Inspection speed: 30–120 seconds per board
- Specification: Volume tolerance ±50% of nominal (tighter for fine-pitch)

#### 3.2.2 Pick and Place

**Machine Architectures:**

| Architecture | Speed | Accuracy | Best For |
|-------------|-------|----------|---------|
| **Turret (rotary head)** | Very high (40,000–120,000 CPH) | ±30–50 μm | High-volume, chip components |
| **Gantry (collect-and-place)** | Moderate (10,000–40,000 CPH) | ±15–25 μm | Mixed assemblies, fine-pitch, large ICs |
| **Multi-gantry** | High (40,000–80,000 CPH) | ±15–25 μm | High-mix, high-volume |

**Leading Equipment:**

| Machine | Manufacturer | Speed (CPH) | Accuracy | Approx. Cost |
|---------|-------------|-------------|----------|--------------|
| NXT III | Fuji | 42,000–82,000 | ±25 μm | $400,000–$800,000 |
| SIPLACE TX | ASM | 86,000–170,000 (dual gantry) | ±22 μm @ 3σ | $500,000–$1,200,000 |
| YSM40R | Yamaha | 90,000–200,000 | ±25 μm | $400,000–$900,000 |
| NXT IIIc | Fuji | 132,000 | ±25 μm | $800,000–$1,500,000 |
| iM-S2 | Panasonic (now part of Juki) | 72,000 | ±15 μm | $350,000–$700,000 |
| RX-8 | Juki | 72,000 | ±20 μm | $300,000–$600,000 |

**Component Feeders:**
- **Tape feeders:** 8 mm, 12 mm, 16 mm, 24 mm, 32 mm, 44 mm tape widths. Intelligent electric feeders replace pneumatic.
- **Tray feeders:** For QFP, BGA, connectors in JEDEC trays (JEDEC JC-11 standard).
- **Tube (stick) feeders:** For DIP, SOP, connectors in tubes.
- **Bulk feeders:** Loose components fed from a hopper, oriented by vision system.

**Vision Alignment:**
- Fiducial recognition: Board-level and local fiducials (1.0 mm copper circles with 2.0 mm solder mask opening)
- Component vision: Upward-looking camera captures component leads/bumps in flight, corrects placement position
- Advanced vision: Coplanarity inspection for BGA balls, lead inspection for QFP/SOP

#### 3.2.3 Reflow Profiling

**Reflow Profile Zones (for SAC305):**

```
Temperature
   (°C)
   260 |                    ┌──┐
   245 |               ┌───┤  │ Peak: 245°C max
   230 |           ┌───┤   │  │ TAL: 60-90s
   200 |      ┌────┤   │   │  │
   180 |  ┌───┤    │   │   │  │
   150 |──┤   │    │   │   │  └───┐
   100 | /│   │    │   │   │      └──┐
    25 |/ │   │    │   │   │         └──── Cool
       └──┴───┴────┴───┴───┴─────────────── Time
        Ramp  Soak  Ramp  Reflow  Cool
```

| Zone | Temperature Range | Duration | Rate |
|------|------------------|----------|------|
| **Preheat ramp** | 25°C → 150°C | 60–120 s | 1–3°C/s |
| **Soak (thermal equalization)** | 150–200°C | 60–120 s | ≤ 0.5°C/s |
| **Ramp to peak** | 200°C → 245°C | 30–60 s | 1–3°C/s |
| **Reflow (above liquidus 217°C)** | > 217°C | 60–90 s (TAL) | Peak ≤ 250°C |
| **Cooling** | 245°C → 25°C | — | ≤ 4°C/s (6°C/s max) |

**Key reflow parameters:**
- **Peak temperature:** 235–250°C for SAC305 (component sensitivity limits upper bound)
- **Time Above Liquidus (TAL):** 60–90 seconds. Too short: cold joints. Too long: intermetallic growth, Cu dissolution.
- **ΔT across board:** ≤ 10°C peak-to-peak (thermal gradient between largest and smallest components)
- **Nitrogen atmosphere:** Reduces oxidation, improves wetting, enables lower peak temperatures. N₂ purity: 100–500 ppm O₂ residual. Nitrogen consumption: 15–30 m³/hour.

**Reflow Ovens:**

| Manufacturer | Model | Zones | Heating | Approx. Cost |
|-------------|-------|-------|---------|--------------|
| Heller | MK7 | 12–16 | Convection | $150,000–$400,000 |
| BTU International | Pyramax 150N | 10–15 | Convection + IR | $120,000–$350,000 |
| Rehm | VisionXP+ | 12–20 | Convection (vacuum option) | $200,000–$600,000 |
| Ersa | HOTFLOW 4 | 12–20 | Convection | $150,000–$400,000 |
| Vitronics Soltec | XPM3i | 10–16 | Convection | $120,000–$300,000 |

**Profile measurement:**
- Thermal profiling systems: KIC Explorer, ECD SuperM.O.L.E., Datapaq Furnace Tracker
- Thermocouples (Type K) attached to board, component body, and solder joints
- 5–12 thermocouples per profile run

#### 3.2.4 Wave Soldering

For through-hole components (connectors, transformers, electrolytic capacitors) that cannot be reflow-soldered.

**Process sequence:**
1. **Flux application:** Spray flux (VOC-free, no-clean flux preferred). Flux density: 200–600 μg/cm² NaCl equivalent.
2. **Preheat:** Ramp board top to 100–130°C (activate flux, reduce thermal shock)
3. **Wave contact:** Board passes over a standing wave of molten solder
   - **Chip wave (turbulent):** Ensures solder penetration around SMD components (if present on the bottom side)
   - **Laminar wave:** Smooth wave provides clean solder fillets and prevents bridging
4. **Cooling:** Natural or forced air cooling

**Parameters:**
- Solder pot temperature: 255–265°C (SAC305 lead-free), 250°C (Sn63Pb37)
- Contact time: 2–4 seconds
- Conveyor speed: 0.8–1.5 m/min
- Preheat gradient: ≤ 2°C/s
- Equipment: Ersa VERSAFLOW (selective), SEHO PowerSelective 5000, Pillarhouse Jade (selective)

**Selective soldering** has largely replaced wave soldering in modern mixed-assembly lines, allowing THT components to be soldered individually with a miniature nozzle, avoiding thermal stress on adjacent SMD components.

#### 3.2.5 AOI (Automated Optical Inspection)

Post-reflow AOI is the primary quality gate for solder joint inspection.

**Capabilities:**

| Defect | Detection Method |
|--------|-----------------|
| Component missing | Presence/absence comparison to golden board |
| Wrong component | Character recognition (OCR), body size/colour |
| Polarity error | Mark detection (cathode band, dot, chamfer) |
| Tombstoning | Lifted component angle measurement |
| Bridging | Short-circuit detection between adjacent leads |
| Insufficient solder | Fillet height and area measurement |
| Excess solder | Volume exceeds upper limit |
| Head-on-pillow (HoP) | BGA-specific, limited detection (3D helps) |

**Leading AOI Systems:**

| System | Manufacturer | Technology | Approx. Cost |
|--------|-------------|-----------|--------------|
| Zenith 3D | Koh Young | 3D Moiré fringe projection | $200,000–$500,000 |
| MV-6 OMNI | Mirtec | 3D + 15 Mpx cameras | $150,000–$350,000 |
| S3088 Ultra | Viscom | 3D + side-view cameras | $200,000–$450,000 |
| VT-S1080 | Omron | 3D shape measurement | $150,000–$350,000 |

**3D AOI advantages over 2D:**
- Quantitative height/volume measurement (not just colour/contrast)
- Reduced false call rate (from 500–2000 ppm to < 50 ppm)
- Reliable coplanarity inspection for BGA, QFN
- Process feedback: trend data on paste volume, component placement offset

#### 3.2.6 X-Ray Inspection

**Purpose:** Inspect solder joints hidden beneath component bodies — primarily BGA, QFN, PoP (Package-on-Package), and press-fit connectors.

**Key analysis:**
- **BGA void analysis:** Voids (gas bubbles) in BGA solder balls reduce thermal and electrical conductivity and concentrate stress. IPC-7095E limits voids to ≤ 25% of ball area (per ball) and ≤ 9% of total package area.
- **Solder bridging:** Short circuits between BGA balls
- **Head-on-pillow (HoP):** Non-wetting defect where paste ball and component ball do not merge (visible as a double-ball image)
- **Open joints:** Missing or misregistered solder

**Equipment:**

| System | Manufacturer | Technology | Resolution | Approx. Cost |
|--------|-------------|-----------|-----------|--------------|
| Quadra 7 | Nordson Dage | 2D/3D/CT, oblique viewing | 0.1–1.0 μm | $300,000–$800,000 |
| XT V 160 | Nikon (Metris) | Micro-CT | 1–5 μm | $400,000–$1,200,000 |
| v|tome|x | Baker Hughes (Waygate Tech) | Industrial CT | 2–10 μm | $500,000–$2,000,000 |
| YXLON Cheetah EVO | Comet Group | 2D/oblique X-ray | 1–5 μm | $200,000–$500,000 |

**2D vs 3D CT:**
- **2D X-ray:** Fast (seconds per image), shows superimposed top/bottom features (which can be confusing)
- **Oblique viewing:** Tilted X-ray angle separates top and bottom features
- **3D CT (Computed Tomography):** Reconstructs full 3D volume from hundreds of 2D projections taken at different angles. Allows virtual slicing at any plane. 1–5 minute scan time. Gold standard for failure analysis.

---

### 3.3 DFM Rules

Design for Manufacturability rules ensure that a PCB design can be reliably fabricated and assembled with acceptable yield.

**Critical DFM Parameters:**

| Parameter | Standard (Class 4/5) | HDI (Class 6) | Ultra-HDI (mSAP) | Units |
|-----------|---------------------|--------------|-------------------|-------|
| Min trace width | 3.0 | 2.0 | 0.75–1.0 | mil |
| Min trace space | 3.0 | 2.0 | 0.75–1.0 | mil |
| Min annular ring | 4.0 | 3.0 | 2.0 | mil |
| Aspect ratio (thickness:hole) | 8:1 | 12:1 | 15:1+ (microvia: 0.75:1) | — |
| Solder mask registration | ±3.0 | ±2.0 | ±1.5 | mil |
| Solder mask dam (min) | 4.0 | 3.0 | 2.0 | mil |
| Via-to-via spacing | 8.0 | 6.0 | 4.0 | mil |
| Copper-to-edge clearance | 10.0 | 7.0 | 5.0 | mil |

**Acid Traps:**
An acid trap is an acute-angle (<90°) copper feature where etchant can become trapped and over-etch, causing opens. DFM rule: No copper angles < 90° (preferably ≥ 120°). PCB design tools (Altium, Allegro) include acid trap DRC checks.

**Copper Balance:**
Uneven copper distribution causes:
- Uneven etch rates (isolated traces etch faster than dense areas)
- Warpage during lamination (asymmetric CTE)
- Uneven plating thickness

**Mitigation:** Add copper thieving (non-functional copper pads or patterns) to balance copper density to 40–60% across all layers. Automated copper balancing is available in tools like Valor NPI (Siemens).

**Panel Utilisation:**
- Production panels are typically 18″ × 24″ (457 × 610 mm) or 18″ × 21″
- Board outlines are arrayed (stepped and repeated) on the panel with 0.5–1.0 inch borders
- Utilisation target: > 75% (copper area / panel area)
- Panel design considers tooling holes, fiducials, coupons, break-away tabs, and waste strips

---

### 3.4 IPC-A-610 Acceptability

IPC-A-610 ("Acceptability of Electronic Assemblies") is the globally accepted workmanship standard. It defines three classes:

| Class | Name | Application Examples | Defect Tolerance |
|-------|------|---------------------|-----------------|
| **Class 1** | General Electronic Products | Consumer electronics, toys | Most lenient |
| **Class 2** | Dedicated Service Electronic Products | Industrial, telecom, computers | Moderate |
| **Class 3** | High-Performance/Harsh-Environment | Military, aerospace, medical, automotive safety | Most stringent |

**Key acceptance criteria:**

**Solder Joint Criteria (through-hole):**
- Fillet height: ≥ 75% of lead length (Class 3), ≥ 50% (Class 2)
- Wetting angle: < 90° (acceptable), > 90° (reject)
- Heel/toe/side fill: All must show evidence of wetting and fillet formation (Class 3)
- Pin hole/blow hole: None allowed (Class 3), one per joint (Class 2)

**Solder Joint Criteria (SMD):**
- Fillet height: 25–100% of component metallisation height (Class 3)
- Heel fillet: Must extend to full width of lead (Class 3)
- Toe fillet: Evidence of solder wetting required
- Tombstoning: Defect in all classes
- Bridging: Defect in all classes

**BGA Voiding (per IPC-7095E):**
- Maximum void size: ≤ 25% of ball diameter (area basis)
- Total void area per package: ≤ 9% of total ball array area
- No void may span the full diameter of a ball (bridging void)

**Ionic Contamination (per IPC-TM-650, Method 2.3.25):**
- Measurement: ROSE (Resistivity of Solvent Extract) test or ion chromatography
- Limits: ≤ 1.56 μg/cm² NaCl equivalent (Class 3), ≤ 3.12 μg/cm² (Class 2)

---

### 3.5 Lean Manufacturing in PCB Fabrication

#### 3.5.1 Value Stream Mapping (VSM)

A VSM for a typical 8-layer PCB fabrication captures:
- **Lead time:** 5–10 working days (standard), 24–72 hours (quick-turn)
- **Process time:** 12–24 hours of actual processing
- **Wait time:** 3–8 days of queueing, staging, and batch waiting (the primary target for lean improvement)
- **Bottleneck identification:** Usually drilling (machine capacity), lamination (press cycle time), or plating (chemistry throughput)

#### 3.5.2 OEE (Overall Equipment Effectiveness)

```
OEE = Availability × Performance × Quality
```

| Factor | Definition | Typical PCB Fab | World-Class |
|--------|-----------|----------------|-------------|
| Availability | Uptime / (Uptime + Downtime) | 75–85% | > 90% |
| Performance | Actual throughput / Max throughput | 70–85% | > 95% |
| Quality | Good units / Total units | 85–95% | > 99% |
| **OEE** | Product of above | 45–68% | > 85% |

#### 3.5.3 Key Lean Concepts Applied to PCB Fab

**5S Workplace Organisation:**
1. **Sort (Seiri):** Remove unnecessary tools, chemicals, materials from the work area
2. **Set in Order (Seiton):** Organize remaining items for efficient access (tool shadow boards, labelled chemical stations)
3. **Shine (Seiso):** Clean equipment and work areas regularly (especially critical in cleanroom-adjacent areas)
4. **Standardize (Seiketsu):** Create visual standards and checklists for each station
5. **Sustain (Shitsuke):** Audit and maintain the 5S system continuously

**Kanban:**
- Pull-based production signal between PCB fab process steps
- Physical kanban cards or electronic signals (MES — Manufacturing Execution System)
- Each station produces only when the downstream station signals demand
- Challenge in PCB fab: Batch processes (lamination, plating) create natural WIP inventory

**Kaizen Events:**
- Focused 3–5 day improvement projects targeting specific waste
- Examples: Reduce drill changeover time (SMED), reduce plating defect rate, improve lamination cycle yield

**Total Productive Maintenance (TPM):**
- Autonomous maintenance by operators (daily cleaning, lubrication, inspection)
- Planned preventive maintenance (PM schedules for drills, plating anodes, press seals)
- Predictive maintenance: Monitor drill spindle vibration, plating bath chemistry, press hydraulic pressure

**Single-Piece Flow Challenges:**
PCB fabrication is inherently a batch process (multiple panels processed simultaneously in plating tanks, lamination presses, ovens). True single-piece flow is impractical. Lean strategies focus on:
- Reducing batch sizes (smaller panel lots)
- Reducing changeover time between product types
- Overlapping operations (start next step before entire batch completes previous step)

---

## 4. Wafer & Semiconductor Fab — From Silicon to IC

Semiconductor fabrication is the most technologically advanced and capital-intensive manufacturing process in human history. A modern leading-edge fab (e.g., TSMC's Fab 18 for N3/N2 nodes) costs $15–$25 billion to build and requires 18–24 months to complete. The processes described below transform a raw silicon wafer into a functioning integrated circuit with billions of transistors.

---

### 4.1 Czochralski Process

#### 4.1.1 Single Crystal Silicon Growth

The **Czochralski (CZ) process** is the dominant method for producing single-crystal silicon ingots from which wafers are sliced.

**Process Steps:**

1. **Polysilicon feedstock:** Ultra-high-purity polycrystalline silicon (9N to 11N purity — 99.999999999%) is loaded into a fused quartz crucible. Feedstock produced by Wacker, Hemlock, OCI, GCL-Poly.
2. **Melting:** The crucible is heated to above silicon's melting point (1414°C) in an inert argon atmosphere.
3. **Seed crystal:** A small single-crystal silicon seed (typically <100> or <111> orientation) is dipped into the melt.
4. **Pulling:** The seed is slowly withdrawn upward while rotating. The molten silicon solidifies on the seed, extending the crystal.
5. **Diameter control:** Pull rate (1–2 mm/min) and melt temperature are precisely controlled to maintain the target ingot diameter. Optical sensors measure the meniscus brightness at the solid-liquid interface.
6. **Rotation:** Seed rotates at 10–30 RPM, crucible counter-rotates at 5–15 RPM, ensuring thermal uniformity.
7. **Cooling:** After the desired ingot length (1–2 m) is achieved, the ingot is slowly withdrawn from the melt and cooled.

**Wafer Diameters:**

| Diameter | Introduction | Status | Wafers/Ingot | Die/Wafer (10mm² die) |
|----------|-------------|--------|-------------|----------------------|
| 150 mm (6″) | 1983 | Legacy (MEMS, power) | ~300 | ~150 |
| 200 mm (8″) | 1991 | Active (analog, power, specialty) | ~400 | ~280 |
| 300 mm (12″) | 2001 | Mainstream (logic, memory) | ~500 | ~640 |
| 450 mm (18″) | — | R&D halted (~2016), indefinitely postponed | — | ~1400 |

**Dislocation-Free Growth:**
Dislocations (crystal defects) degrade device performance. The **Dash necking technique** creates a thin neck (3–4 mm diameter) at the start of the pull, which constrains and eliminates dislocations before the crystal is widened to full diameter.

**CZ Crystal Properties:**
- Oxygen concentration: 5–20 ppma (from quartz crucible dissolution) — acts as internal gettering agent
- Carbon: < 0.5 ppma
- Resistivity: Controlled by dopant addition (boron for p-type, phosphorus/arsenic for n-type): 1–50 Ω·cm for standard logic, 0.001–0.02 Ω·cm for heavily doped substrates

**Equipment:**
- CZ crystal pullers: PVA TePla (formerly SiTec), Ferrotec, Kayex, Zhonghuan (TZS)
- Capital cost: $3,000,000–$10,000,000 per puller (300 mm)

#### 4.1.2 Ingot Processing and Wafer Preparation

1. **Ingot grinding:** External cylindrical grinding to achieve precise diameter (300 mm ± 0.2 mm)
2. **Flat/notch grinding:** Orientation flat (older, 150/200 mm) or notch (300 mm) ground to indicate crystal orientation
3. **Wire sawing:** Diamond-impregnated wire (120–160 μm diameter) slices ingot into wafers. Kerf loss: 150–200 μm per cut. Equipment: Meyer Burger, Takatori.
4. **Lapping:** Abrasive slurry (Al₂O₃) removes saw damage, achieving ±2 μm flatness
5. **Etching:** Chemical etch (HF/HNO₃/CH₃COOH) removes remaining subsurface damage (10–20 μm per side)
6. **CMP (Chemical Mechanical Planarisation):** Final polish to achieve atomic-level surface smoothness
   - Front side: Mirror polish, roughness < 0.5 nm RMS (AFM measurement)
   - Back side: Lightly etched or lapped (matte finish)
   - Equipment: See Section 4.5

**Wafer specifications (300 mm prime grade):**
- Thickness: 775 ± 15 μm
- Total Thickness Variation (TTV): < 5 μm
- Bow: < 30 μm
- Warp: < 30 μm
- Site flatness (SFQR, 26×33 mm site): < 22 nm (for EUV lithography)
- Particle count: < 30 particles ≥ 45 nm (front surface)
- Cost: $400–$600 per wafer (prime grade, 300 mm)

**Wafer Suppliers:** Shin-Etsu Handotai (SEH), SUMCO, Siltronic (Wacker), SK Siltron, GlobalWafers.

---

### 4.2 Thermal Oxidation

#### 4.2.1 Fundamentals

Thermal oxidation of silicon produces SiO₂, the most important dielectric in semiconductor manufacturing (at least historically — high-k dielectrics have replaced it for gate oxides at advanced nodes, but thermal oxide remains critical for field oxide, LOCOS isolation, hard mask layers, and pad oxide).

**The reaction:**

- **Dry oxidation:** Si(s) + O₂(g) → SiO₂(s)
- **Wet oxidation:** Si(s) + 2H₂O(g) → SiO₂(s) + 2H₂(g)

**Key differences:**

| Property | Dry Oxidation | Wet Oxidation |
|----------|--------------|---------------|
| Oxidant | O₂ gas | H₂O steam (pyrogenic: H₂ + O₂ → H₂O) |
| Growth rate | Slower (20–50 nm/hr at 1000°C) | Faster (100–500 nm/hr at 1000°C) |
| Oxide quality | Higher density, lower defect density, higher breakdown field (10–15 MV/cm) | Lower density, more hydrogen incorporation, slightly lower breakdown |
| Typical thickness | 2–50 nm (gate oxide, pad oxide) | 100–1000 nm (field oxide, LOCOS, hard mask) |
| Application | Gate dielectric, tunnel oxide | Field oxide, isolation, thick passivation |

#### 4.2.2 Deal-Grove Model

The **Deal-Grove model** (1965) describes thermal oxide growth kinetics:

```
dx/dt = B / (A + 2x)
```

Where:
- x = oxide thickness (μm)
- t = time
- B = parabolic rate constant (diffusion-limited growth for thick oxides)
- B/A = linear rate constant (surface-reaction-limited growth for thin oxides)
- A, B depend on temperature, oxidant, crystal orientation

**Integrated form:**

```
x² + A·x = B·(t + τ)
```

Where τ is a time shift accounting for initial rapid growth.

**Two limiting regimes:**
1. **Thin oxide (x << A):** x ≈ (B/A) × t — linear growth, reaction-rate limited
2. **Thick oxide (x >> A):** x ≈ √(B × t) — parabolic growth, diffusion-limited

**Temperature dependence:**
Both B and B/A follow Arrhenius behaviour:
- B ∝ exp(−Ea/kT), with Ea ≈ 1.24 eV (dry), 0.71 eV (wet)
- B/A ∝ exp(−Ea/kT), with Ea ≈ 2.0 eV (dry), 1.96 eV (wet)

**Oxidation temperature range:** 800–1200°C. Higher temperatures accelerate growth but increase dopant redistribution and thermal budget.

#### 4.2.3 Equipment

**Horizontal tube furnaces (legacy):**
- Quartz tube, 150–200 mm wafer capacity
- Gas flow: O₂, H₂O/steam, N₂, HCl (for mobile ion gettering)
- Manufacturers: Thermco, Tystar

**Vertical tube furnaces (modern):**
- 300 mm wafer capacity, 100–200 wafers per batch
- Reduced particle contamination (gravity doesn't deposit particles on wafers)
- Equipment: Tokyo Electron (TEL) Alpha 300 series, Kokusai Electric Vertron, ASM A412
- Capital cost: $2,000,000–$5,000,000 per furnace system

**RTO (Rapid Thermal Oxidation):**
- Single-wafer processing, 1–30 second oxidation at 900–1100°C
- For ultra-thin gate oxides (< 5 nm) where precise thickness control is required
- Equipment: Applied Materials Vantage Radiance, Mattson Technology

**Cleanroom requirements:** ISO Class 5 (Class 100) or better. Temperature: 21 ± 0.1°C. Humidity: 43 ± 2% RH.

---

### 4.3 CVD & ALD

#### 4.3.1 Chemical Vapor Deposition (CVD)

CVD deposits thin films by chemical reaction of gaseous precursors on the wafer surface.

**CVD Variants:**

| CVD Type | Pressure | Temperature | Conformality | Throughput | Application |
|----------|---------|-------------|-------------|-----------|-------------|
| **APCVD** (Atmospheric Pressure) | 760 Torr | 350–500°C | Poor | High | BPSG, USG (legacy) |
| **LPCVD** (Low Pressure) | 0.1–1 Torr | 550–850°C | Excellent | Moderate (batch) | Si₃N₄, polysilicon, TEOS SiO₂ |
| **PECVD** (Plasma-Enhanced) | 0.5–5 Torr | 200–400°C | Moderate | High (single-wafer) | SiO₂, SiN, SiCN, a-Si |
| **HDPCVD** (High-Density Plasma) | 5–15 mTorr | 300–450°C | Good (with sputter etch) | Moderate | Gap-fill SiO₂ (ILD) |
| **SACVD** (Sub-Atmospheric) | 100–600 Torr | 400–550°C | Good | Moderate | USG, BPSG gap fill |
| **MOCVD** (Metal-Organic) | 10–760 Torr | 500–1100°C | Good | Low-Moderate | III-V semiconductors, LED epi |

**Key CVD Films:**

| Film | Precursors | CVD Type | Properties | Application |
|------|-----------|----------|-----------|-------------|
| SiO₂ | TEOS + O₂ or O₃ | PECVD, LPCVD | εr = 4.0–4.2, k ≈ 1.0 W/mK | ILD, passivation |
| Si₃N₄ | SiH₄ + NH₃ or SiH₂Cl₂ + NH₃ | LPCVD, PECVD | εr = 7.0–7.5, hard, etch stop | Spacer, etch stop, barrier |
| Polysilicon | SiH₄ (silane) | LPCVD, 620°C | Doped for gates and interconnects | Gate electrode (pre-HK/MG) |
| Tungsten (W) | WF₆ + H₂ or SiH₄ | CVD | ρ = 10–15 μΩ·cm | Contact fill, via fill (BEOL) |
| SiCN / SiCO | PECVD with organosilicon | PECVD | Low-k barrier (εr ≈ 4.0–5.0) | Copper diffusion barrier |
| Low-k SiCOH | DEMS (diethoxymethylsilane) + porogen | PECVD | εr = 2.4–3.0 (ULK: 2.0–2.4) | Advanced ILD (28nm and below) |

**CVD Equipment:**

| Manufacturer | Model | Type | Wafer Size | Approx. Cost |
|-------------|-------|------|-----------|--------------|
| Applied Materials | Producer GT | PECVD/CVD | 300 mm | $5,000,000–$15,000,000 |
| Lam Research | VECTOR Express | PECVD | 300 mm | $4,000,000–$12,000,000 |
| TEL | Telius Certus | PECVD | 300 mm | $4,000,000–$10,000,000 |
| ASM International | Eagle XP8 | LPCVD (batch) | 300 mm | $3,000,000–$8,000,000 |
| Kokusai Electric | Vertex | LPCVD (batch) | 300 mm | $2,000,000–$6,000,000 |

#### 4.3.2 Atomic Layer Deposition (ALD)

ALD achieves atomic-level thickness control through **self-limiting surface reactions**. Each ALD cycle deposits exactly one monolayer (or a fraction thereof) of material, regardless of exposure time (once saturation is reached).

**ALD Cycle:**

```
┌─────────────┐    ┌─────────┐    ┌──────────────┐    ┌─────────┐
│ Precursor A  │ →  │ Purge   │ →  │ Co-reactant B │ →  │ Purge   │
│ (pulse)      │    │ (N₂/Ar) │    │ (pulse)       │    │ (N₂/Ar) │
└─────────────┘    └─────────┘    └──────────────┘    └─────────┘
                              = 1 ALD Cycle
```

**Mechanism (example: Al₂O₃ by TMA/H₂O):**
1. **Precursor A pulse:** Trimethylaluminium (TMA, Al(CH₃)₃) flows into the chamber. TMA chemisorbs on surface hydroxyl (−OH) groups, releasing CH₄. Self-limiting: once all −OH sites are consumed, no more TMA reacts.
2. **Purge:** Inert gas (N₂ or Ar) removes unreacted TMA and CH₄ byproducts.
3. **Co-reactant B pulse:** H₂O vapour flows in. H₂O reacts with surface −Al(CH₃)₂ groups, forming Al−O bonds and regenerating −OH surface groups. Self-limiting.
4. **Purge:** Removes excess H₂O and CH₄.

**Growth per cycle (GPC):** 0.8–1.2 Å per cycle for Al₂O₃. Total film thickness = GPC × number of cycles.

**Key ALD Films:**

| Film | Precursors | GPC (Å/cycle) | Temperature | Application |
|------|-----------|---------------|-------------|-------------|
| Al₂O₃ | TMA + H₂O | 1.0–1.2 | 150–300°C | Gate dielectric (DRAM), passivation |
| HfO₂ | TEMAH or HfCl₄ + H₂O | 0.8–1.0 | 250–350°C | High-k gate dielectric (εr ≈ 20–25) |
| ZrO₂ | TEMAZ + H₂O | 0.8–1.0 | 250–350°C | DRAM capacitor dielectric (εr ≈ 25–40) |
| TiN | TiCl₄ + NH₃ | 0.3–0.5 | 350–500°C | Metal gate, barrier layer |
| TaN | PDMAT + NH₃ | 0.3–0.5 | 250–350°C | Copper diffusion barrier |
| WN | WF₆ + NH₃ | 0.5–0.8 | 300–400°C | Barrier/seed layer |
| Ru | RuO₄ or Ru(EtCp)₂ + O₂ | 0.3–0.5 | 250–350°C | Electrode (advanced DRAM) |
| SiO₂ | BDEAS + O₃ or plasma | 0.5–1.0 | 50–300°C | Spacer, conformal gap-fill |

**ALD Advantages:**
- **Atomic-level thickness control:** ±1 Å uniformity across a 300 mm wafer
- **Perfect conformality:** 100% step coverage in high-aspect-ratio features (100:1 trenches for 3D-NAND)
- **Low temperature:** PE-ALD (Plasma-Enhanced ALD) enables deposition at < 100°C for BEOL and flexible electronics
- **Pinhole-free films:** Self-limiting growth eliminates thin spots

**ALD Equipment:**

| Manufacturer | Model | Type | Approx. Cost |
|-------------|-------|------|--------------|
| ASM International | Pulsar 3000 | Thermal ALD | $3,000,000–$8,000,000 |
| Applied Materials | Olympia | Thermal + PE-ALD | $5,000,000–$15,000,000 |
| Lam Research | ALTUS | ALD (W, TiN) | $4,000,000–$12,000,000 |
| TEL | NT332A | ALD (batch) | $3,000,000–$7,000,000 |
| Veeco (Ultratech) | CNT/Fiji | PE-ALD (R&D/200mm) | $500,000–$2,000,000 |

**ALD Growth Rate Challenge:**
ALD is inherently slow (~1 Å/cycle, 1–10 seconds/cycle → 0.01–0.1 nm/s). For thick films (>100 nm), CVD is preferred. ALD excels for thin (1–30 nm), conformal, and high-quality films.

**Cleanroom Class:** ISO 3 (Class 1) to ISO 5 (Class 100) for ALD/CVD areas in advanced fabs.

---

### 4.4 Ion Implantation

#### 4.4.1 Fundamentals

Ion implantation introduces dopant atoms into a semiconductor substrate by accelerating ionised dopant species to high energy and directing them into the wafer surface. It is the primary doping method in modern IC fabrication, having replaced diffusion doping for most applications due to superior dose and depth control.

**Dopant Species:**

| Dopant | Type | Ion Species | Typical Energy | Typical Dose | Application |
|--------|------|------------|---------------|-------------|-------------|
| Boron | p-type | B⁺, BF₂⁺ | 0.2–80 keV | 10¹² – 10¹⁶ cm⁻² | Source/drain, well, threshold adjust |
| Phosphorus | n-type | P⁺ | 10–500 keV | 10¹² – 10¹⁶ cm⁻² | Well, deep implants |
| Arsenic | n-type | As⁺ | 10–200 keV | 10¹³ – 10¹⁶ cm⁻² | Shallow source/drain (heavier, less channelling) |
| BF₂⁺ | p-type | BF₂⁺ | 5–30 keV | 10¹⁴ – 10¹⁶ cm⁻² | Ultra-shallow junctions (B at 1/4 BF₂ energy) |
| Germanium | — | Ge⁺ | 10–60 keV | 10¹⁴ – 10¹⁵ cm⁻² | Pre-amorphisation implant (PAI) |
| Carbon | — | C⁺ | 5–20 keV | 10¹⁴ – 10¹⁵ cm⁻² | Dopant diffusion suppression (cluster control) |

#### 4.4.2 Equipment Architecture

**Ion implanter subsystems:**

1. **Ion source (Bernas type):** Gas or vaporised solid source (BF₃, PH₃, AsH₃, or solid sublimation). Arc discharge ionises the source gas. Extraction electrode pulls ions out at 10–80 keV.

2. **Mass separator (analyzing magnet):** Bends the ion beam in a magnetic field. Different mass-to-charge ratios (m/q) follow different radii (r = mv/qB). A resolving slit selects only the desired species (e.g., ¹¹B⁺ at mass 11, rejecting ¹⁰B and ¹¹BH₂⁺).

3. **Accelerator:** Post-analysis acceleration (for high-energy implanters). Electrostatic acceleration to 100 keV – 3 MeV.

4. **Beam scanning and dose control:**
   - Electrostatic or magnetic scanning of the beam across the wafer
   - Or: mechanical scanning (wafer moved through a fixed beam — common for high-current implanters)
   - Faraday cup dose measurement: integrates beam current over time to achieve target dose (typical uniformity: ±0.5% across wafer)

5. **End station:** Wafer loading, clamping (electrostatic chuck), tilt control (0–60° tilt, 0–360° twist), temperature control.

**Implanter Types:**

| Type | Energy Range | Beam Current | Throughput | Application |
|------|------------|-------------|-----------|-------------|
| High-current | 0.2–80 keV | 1–30 mA | 200–400 WPH | Source/drain, high-dose implants |
| Medium-current | 5–500 keV | 0.1–5 mA | 100–300 WPH | Well, retrograde well, threshold adjust |
| High-energy | 100 keV – 3+ MeV | 0.01–1 mA | 50–200 WPH | Deep well, triple well, CMOS isolation |

#### 4.4.3 Channelling and Amorphisation

**Channelling:** When the ion beam is aligned with a major crystallographic axis of the silicon lattice (e.g., <110>), ions can travel deep into the crystal through open "channels" between atomic rows, producing a deep, unpredictable dopant tail.

**Mitigation:**
- **Tilt angle:** Implant at 7° tilt (off-axis) to break channelling alignment
- **Twist angle:** 22° or 45° twist relative to <110> flat/notch
- **Pre-amorphisation implant (PAI):** Implant Ge or Si first to amorphise the crystal surface, eliminating channels
- **Screen oxide:** Thin SiO₂ layer (5–20 nm) on the surface randomises ion trajectories

#### 4.4.4 Post-Implant Annealing

Implantation causes extensive lattice damage (displaced Si atoms, amorphous zones). Annealing repairs this damage and activates dopants (moves them to substitutional lattice sites where they are electrically active).

**Anneal Types:**

| Anneal Type | Temperature | Duration | Dopant Diffusion | Application |
|------------|-------------|---------|-----------------|-------------|
| Furnace anneal | 800–1000°C | 10–60 min | High (significant diffusion) | Legacy, deep wells |
| Rapid Thermal Anneal (RTA) | 950–1100°C | 1–10 s | Moderate | Standard activation |
| Spike anneal | 1000–1100°C | < 1 s (spike) | Low | Shallow junctions |
| Flash lamp anneal | 1100–1350°C | 1–10 ms | Very low | Ultra-shallow junctions |
| Laser anneal (LSA) | Melt (1414°C surface) | 0.1–1 ms | Minimal (surface only) | Advanced CMOS (7nm and below) |

**Equipment:**
- Applied Materials VIISta series (high-current, medium-current, high-energy): $5,000,000–$20,000,000 per system
- Axcelis Purion H/M/XE series: $5,000,000–$15,000,000
- Anneal equipment: Applied Materials Vantage Radiance (RTA, $2,000,000–$5,000,000), Mattson Technology Helios (flash, $3,000,000–$8,000,000), Ultratech/Veeco LSA ($5,000,000–$15,000,000)

#### 4.4.5 Safety and Environmental

- **Hazardous gases:** BF₃ (toxic), PH₃ (extremely toxic, flammable), AsH₃ (extremely toxic). All require:
  - Gas cabinets with automatic shut-off valves and exhaust
  - Continuous gas monitoring (TLV: PH₃ = 0.3 ppm, AsH₃ = 0.005 ppm)
  - Emergency scrubber systems (wet scrubber or dry-bed type)
  - Self-contained breathing apparatus (SCBA) available at all exits
- **Radiation:** High-energy implanters (>200 keV) generate X-rays. Lead-lined enclosures, radiation monitors.
- **High voltage:** Accelerator voltages up to 3 MV. Interlocked enclosures, discharge procedures.

---

### 4.5 CMP (Chemical Mechanical Planarisation)

#### 4.5.1 Process Overview

CMP simultaneously applies chemical etching and mechanical abrasion to achieve global planarisation of wafer surfaces. It is essential for:
- **ILD (Inter-Layer Dielectric) planarisation:** Flattening SiO₂ between metal layers for successful lithography (depth of focus requirements: < 50 nm variation for EUV)
- **STI (Shallow Trench Isolation) planarisation:** Removing excess SiO₂ after trench fill
- **Metal CMP:** Removing excess copper after damascene electroplating (copper CMP is the dominant application)
- **Gate CMP:** Planarising replacement metal gate stacks (high-k/metal gate CMP)

#### 4.5.2 CMP Mechanism

The wafer is pressed face-down onto a rotating polishing pad while a chemically reactive slurry is dispensed. Material removal occurs through a synergistic combination of:

1. **Chemical component:** Slurry chemistry softens or oxidises the surface. For Cu CMP: H₂O₂ oxidiser converts Cu to softer CuO. For SiO₂ CMP: alkaline pH (KOH) enhances hydrolysis.
2. **Mechanical component:** Abrasive particles in the slurry (and asperities on the pad) physically remove the chemically modified surface layer.

#### 4.5.3 Preston Equation

The material removal rate (RR) is described by the Preston equation:

```
RR = kp × P × V
```

Where:
- RR = removal rate (nm/min)
- kp = Preston coefficient (material/slurry/pad dependent)
- P = down force pressure (psi or kPa)
- V = relative velocity between wafer and pad (m/s)

**Typical parameters:**
- Down force: 1–6 psi (7–42 kPa)
- Platen speed: 30–120 RPM
- Head speed: 30–120 RPM
- Removal rate: 100–500 nm/min (Cu CMP), 200–800 nm/min (oxide CMP)

#### 4.5.4 Slurry Chemistry

| Application | Abrasive | Particle Size | Chemistry | pH | Selectivity |
|------------|----------|--------------|-----------|------|-------------|
| Oxide CMP | CeO₂ (ceria) | 50–200 nm | Alkaline (KOH) | 10–11 | SiO₂ >> Si₃N₄ |
| STI CMP | CeO₂ | 50–150 nm | Alkaline, surfactant | 4–7 | SiO₂ >> Si₃N₄ (high selectivity) |
| Cu CMP (Step 1) | Al₂O₃ or SiO₂ | 30–100 nm | H₂O₂ + organic acid | 4–7 | Cu >> barrier (TaN) |
| Cu CMP (Step 2: barrier) | SiO₂ (colloidal) | 30–70 nm | H₂O₂ + chelating agent | 7–10 | TaN ≈ Cu ≈ SiO₂ (non-selective) |
| W CMP | Al₂O₃ | 50–200 nm | H₂O₂ + KIO₃ (oxidiser) | 2–4 | W >> SiO₂ |
| Poly-Si CMP | SiO₂ (fumed) | 30–100 nm | Alkaline (NH₄OH) | 10–11 | Poly-Si >> SiO₂ |

**Slurry suppliers:** Cabot Microelectronics (CMC, now Entegris), Fujimi, Versum Materials (Merck), DuPont (formerly Dow Electronic Materials), Hitachi Chemical.

**Slurry cost:** $50–$200 per litre (consumption: 100–300 ml per wafer for Cu CMP).

#### 4.5.5 Polishing Pad

- **Standard pad:** Dow/DuPont IC1000 (polyurethane foam), hardness Shore D 52–62
- **Sub-pad:** Suba IV (softer, compliant layer beneath IC1000 for uniformity)
- **Pad conditioning:** Diamond disc conditioner (3M, Saesol) continuously abrades the pad surface to maintain asperity structure and slurry transport. Without conditioning, the pad glazes and removal rate drops.
- **Pad lifetime:** 300–500 wafers (IC1000), replaced periodically. Cost: $200–$500 per pad.

#### 4.5.6 CMP Defects

| Defect | Description | Cause | Mitigation |
|--------|------------|-------|-----------|
| **Dishing** | Metal surface recessed below surrounding dielectric | Over-polishing of wide metal features | Reduce polish time, use harder pad, optimise slurry selectivity |
| **Erosion** | Dielectric surface lowered in dense metal areas | Pattern-density-dependent removal | Dummy metal fill (CMP fill), optimise layout density |
| **Scratches** | Linear surface damage | Large abrasive particles, pad debris | Filter slurry (0.2 μm), condition pad, clean pad |
| **Residual metal** | Un-removed metal in low areas | Under-polishing, poor uniformity | Multi-zone pressure control, endpoint detection |

#### 4.5.7 Endpoint Detection

- **Motor current monitoring:** Torque changes as different materials are exposed (Cu → TaN → SiO₂)
- **Optical endpoint:** Laser reflectance (change in reflectivity as metal clears)
- **Eddy current:** Measures sheet resistance change as metal thins
- **In-situ metrology:** Integrated thickness measurement (Nova, KLA) during or immediately after CMP

#### 4.5.8 CMP Equipment

| Manufacturer | Model | Platens | Heads | Throughput | Approx. Cost |
|-------------|-------|---------|-------|-----------|--------------|
| Applied Materials | Reflexion LK Prime | 3–4 | 5–6 | 60–100 WPH | $8,000,000–$20,000,000 |
| Ebara | FREX 300S II | 3 | 4 | 40–80 WPH | $5,000,000–$12,000,000 |
| KCTECH | KC-300P | 3 | 4 | 40–70 WPH | $4,000,000–$10,000,000 |
| Hwatsing Technology | — | 2–3 | 3–4 | 30–60 WPH | $3,000,000–$8,000,000 |

**Post-CMP cleaning:**
- Megasonic or brush scrub cleaning to remove slurry particles
- Chemistry: Dilute NH₄OH + H₂O₂ (SC-1) + dilute HF
- Equipment: Integrated into CMP tool (Ebara FREX includes post-CMP clean module)

**Environmental:**
- CMP slurry waste: Contains Cu, W, and abrasive particles. Must be treated before discharge.
- Waste treatment: Coagulation/flocculation → sedimentation → filter press → solid waste to hazardous waste landfill
- Water consumption: 2–5 litres per wafer per CMP step (UPW — Ultra-Pure Water, 18.2 MΩ·cm)

---

### 4.6 Advanced Packaging

Advanced packaging has become the critical enabling technology for continued performance scaling as Moore's Law has slowed at leading transistor nodes. Instead of shrinking transistors further (which is increasingly expensive and physically challenging), advanced packaging allows multiple chiplets—potentially fabricated at different process nodes—to be integrated into a single package with high-bandwidth, low-latency interconnects.

#### 4.6.1 Flip Chip

**Evolution from wire bonding to flip chip:**
Traditional wire bonding connects die pads (at the die periphery) to package substrate pads via gold or copper wire. Flip chip inverts the die (face-down) and connects pads directly to the substrate through solder bumps.

**Bump types:**

| Bump Type | Pitch | Material | Height | Application |
|-----------|-------|----------|--------|-------------|
| C4 (Controlled Collapse Chip Connection) | 150–250 μm | SnPb or SAC solder on CuNiAu UBM | 75–100 μm | Legacy flip chip |
| Copper pillar | 40–130 μm | Cu pillar + SnAg solder cap | 30–80 μm | Modern flip chip (CPU, GPU, FPGA) |
| Micro-bump (μ-bump) | 10–40 μm | Cu pillar + SnAg | 15–30 μm | 2.5D/3D integration (die-to-interposer) |

**Copper pillar process:**
1. Sputter UBM (TiW/Cu or TiN/Cu)
2. Apply and pattern thick photoresist (30–100 μm)
3. Electroplate Cu pillar (15–60 μm)
4. Electroplate Ni barrier (2–5 μm)
5. Electroplate SnAg solder cap (10–25 μm)
6. Strip resist, etch UBM

**Equipment:** SUSS MicroTec, EVG, Kulicke & Soffa (K&S) Katalyst, Besi (formerly Datacon).

#### 4.6.2 Fan-Out Wafer-Level Packaging (FOWLP)

FOWLP redistributes I/O connections beyond the die area using a reconstituted wafer, eliminating the need for a traditional package substrate.

**TSMC InFO (Integrated Fan-Out):**
- Used in Apple A-series and M-series processors
- Process: Die are placed face-down on a temporary carrier, moulded in epoxy compound, carrier removed, RDL (Redistribution Layer) fabricated on exposed die surface
- RDL layers: 2–4 layers of Cu/polyimide, minimum line/space: 2/2 μm
- Bump pitch: 0.4 mm (package BGA) — much coarser than die bump pitch
- Advantages: Thinner package (0.4–0.5 mm vs 1.0+ mm for flip-chip BGA), lower parasitic inductance, no wire bonds

**FOWLP Manufacturers:** TSMC (InFO), ASE Group (FOCoS), Samsung (FOPLP — Fan-Out Panel-Level Packaging), Amkor (SWIFT).

**Cost:** FOWLP adds $1–$5 per package vs traditional WLCSP, but eliminates the $2–$10 substrate cost, making it cost-competitive for single-die packages.

#### 4.6.3 CoWoS (Chip-on-Wafer-on-Substrate)

TSMC's **CoWoS** is the dominant 2.5D integration platform for high-performance computing, AI accelerators, and networking ASICs.

**Architecture:**
1. **Silicon interposer:** A thin (100 μm) passive silicon die with TSVs and multiple layers of copper interconnect (RDL).
2. **Chiplets:** Logic die (e.g., GPU compute chiplets) and HBM (High Bandwidth Memory) stacks are flip-chip bonded onto the interposer using micro-bumps (40–55 μm pitch).
3. **Substrate:** The interposer is then flip-chip bonded to an organic package substrate using C4 bumps (100–150 μm pitch).
4. **BGA:** The package substrate connects to the system PCB through standard BGA solder balls (0.8–1.0 mm pitch).

**CoWoS Generations:**

| Generation | Interposer Size | Chiplet Count | HBM Stacks | Application |
|-----------|----------------|--------------|-----------|-------------|
| CoWoS-S (Silicon) | Up to 3300+ mm² (reticle-stitched) | 1–2 logic + 4–12 HBM | 4–12 | NVIDIA H100/B200, AMD MI300X |
| CoWoS-R (RDL) | Large (organic RDL instead of Si) | 1–2 logic + 4–8 HBM | 4–8 | Cost-reduced alternative |
| CoWoS-L (Local silicon interconnect) | Hybrid (local Si bridges + organic RDL) | 2+ logic + HBM | Variable | Next-gen, scalable |

**Interposer TSVs:**
- Diameter: 5–10 μm
- Depth: 50–100 μm (after thinning)
- Pitch: 40–50 μm
- Aspect ratio: 5:1 to 10:1
- Fill: Electroplated copper (with TaN/Ta barrier + Cu seed by PVD/ALD)
- Reveal process: Backside grinding/CMP to expose TSV tips

**CoWoS Cost:** $500–$5,000+ per package (depending on interposer size, chiplet count, and yield). The silicon interposer alone can cost $100–$1,000+ due to large area and multiple RDL layers.

#### 4.6.4 SoIC (System on Integrated Chips)

TSMC's **SoIC** is a true 3D stacking technology using **hybrid bonding** (direct Cu-Cu and oxide-oxide bonding at the atomic level).

**Hybrid Bonding Process:**
1. Both die (top and bottom) have their surfaces prepared with exposed Cu pads surrounded by SiO₂ (or SiCN) dielectric.
2. Surfaces are activated (plasma treatment, CMP to < 0.5 nm roughness).
3. Die-to-die or die-to-wafer alignment (±0.5 μm accuracy).
4. Room-temperature initial bonding (van der Waals forces between oxide surfaces).
5. Anneal at 200–350°C to achieve Cu-Cu inter-diffusion bond and strengthen oxide bond.

**Specifications:**
- Bond pad pitch: < 1 μm demonstrated in R&D (production: 3–10 μm)
- Bond strength: > 2.5 J/m² (comparable to bulk SiO₂)
- Electrical resistance per bond: < 10 mΩ
- I/O density: > 10,000 connections/mm² (vs. ~400/mm² for micro-bump)

**SoIC enables:**
- Logic-on-logic stacking (chiplet stacking for disaggregated SoC)
- Memory-on-logic stacking (SRAM cache on compute die)
- Sensor-on-logic (image sensor on ISP)
- Dramatically reduced interconnect length, power, and latency vs. 2.5D

#### 4.6.5 Chiplet Integration

The **chiplet paradigm** enables heterogeneous integration: different functional blocks (CPU cores, GPU cores, I/O, memory, analog, RF) fabricated at their optimal process nodes and assembled together.

**2.5D Integration (side-by-side on interposer):**
- Chiplets placed adjacent on a silicon or organic interposer
- Inter-chiplet bandwidth: 1–4 TB/s (over interposer wiring)
- Examples: AMD EPYC (multiple CCD chiplets + I/O die on organic substrate), NVIDIA GB200 (CoWoS)

**3D Integration (vertical stacking):**
- Chiplets stacked vertically with TSVs or hybrid bonds
- Highest bandwidth and lowest latency
- Thermal challenges: Bottom die must dissipate heat through top die
- Examples: AMD 3D V-Cache (SRAM cache stacked on CCD), TSMC SoIC

#### 4.6.6 TSV Technology

**TSV Fabrication Approaches:**

| Approach | When Formed | TSV Diameter | Aspect Ratio | Application |
|----------|------------|-------------|-------------|-------------|
| Via-first | Before FEOL transistors | 1–5 μm | 10:1 | CMOS image sensors |
| Via-middle | After FEOL, before BEOL | 5–10 μm | 10:1–20:1 | Logic 3D integration |
| Via-last (from front) | After BEOL | 10–50 μm | 5:1–10:1 | Interposers, memory |
| Via-last (from back) | After wafer thinning | 10–50 μm | 3:1–5:1 | Interposers |

**TSV Process Flow (via-middle):**
1. Deep Reactive Ion Etch (DRIE, Bosch process): Alternating SF₆ etch and C₄F₈ passivation creates high-aspect-ratio holes. Equipment: Lam Research Syndion, SPTS (KLA) Rapier series.
2. Insulation liner: Thermal SiO₂ or PECVD SiO₂ (0.1–1.0 μm)
3. Barrier/seed: PVD TaN (10–30 nm) + PVD Cu (50–200 nm) or ALD TaN + ALD Cu
4. Cu fill: Bottom-up electroplating (superfill chemistry with suppressors, accelerators, levellers)
5. Cu CMP: Remove overburden
6. (Later) Wafer thinning: Backgrind + CMP to reveal TSV tips
7. Backside redistribution and bumping

**TSV Cost:** $50–$200 per die for via-middle TSVs (dominated by DRIE and plating steps).

#### 4.6.7 Intel EMIB (Embedded Multi-die Interconnect Bridge)

EMIB is Intel's alternative to a full silicon interposer. Instead of a large, expensive interposer, a small silicon bridge (< 10 mm²) is embedded within the organic package substrate, providing high-density die-to-die interconnect only where needed (at the chiplet boundaries).

**Key features:**
- Bridge dimensions: ~4 × 4 mm to ~6 × 8 mm
- Bridge bump pitch: 36–55 μm
- Bridge routing: 4–6 layers of Cu RDL at 2–4 μm line/space
- No TSVs in the bridge (it's embedded, not an interposer)
- Used in Intel Ponte Vecchio, Sapphire Rapids, Emerald Rapids

**Advantages over full interposer:**
- Lower cost (small bridge vs. large interposer)
- Better electrical performance (shorter signal paths, lower capacitance)
- Easier to scale to large packages (multiple bridges)

**Disadvantages:**
- Complex substrate fabrication (cavity for bridge embedding)
- Limited to Intel's ecosystem (not a widely offered OSAT process — yet)

#### 4.6.8 UCIe (Universal Chiplet Interconnect Express)

**UCIe** is an industry-standard die-to-die interconnect protocol, analogous to PCIe for board-level connections.

**UCIe 1.1 Specifications:**

| Parameter | Standard Package | Advanced Package |
|-----------|-----------------|------------------|
| Bump pitch | 100 μm | 25 μm |
| Data rate | 4–16 GT/s | 12–32 GT/s |
| Bandwidth density | 28 GB/s/mm | 317 GB/s/mm |
| Latency | < 2 ns (across link) | < 2 ns |
| BER | < 10⁻¹⁵ (raw) | < 10⁻¹⁵ (raw) |
| Protocol | PCIe, CXL, streaming | PCIe, CXL, streaming |
| Link width | 16 lanes (module) | 16 lanes (module) |

**UCIe Consortium Members:** Intel, AMD, Arm, TSMC, Samsung, ASE, Qualcomm, Google, Microsoft, Meta, and 50+ others.

**Significance:** UCIe enables a true chiplet ecosystem where dies from different companies, fabricated at different foundries, can be integrated into a single package with standardised interconnects — analogous to how PCIe standardised add-in card connectivity.

---

### Factory-Level Specifications and Safety Across All Sections

#### Cleanroom Requirements

| Area | ISO Class (Fed. Std.) | Particles ≥0.1μm /m³ | Temperature | Humidity |
|------|----------------------|----------------------|-------------|---------|
| Lithography (EUV) | ISO 3 (Class 1) | ≤ 1,000 | 21.0 ± 0.1°C | 43 ± 2% RH |
| Lithography (DUV) | ISO 4 (Class 10) | ≤ 10,000 | 21.0 ± 0.5°C | 43 ± 5% RH |
| CVD/ALD/Etch/Ion Implant | ISO 5 (Class 100) | ≤ 100,000 | 21.0 ± 0.5°C | 43 ± 5% RH |
| CMP/Wet Bench | ISO 5–6 | ≤ 1,000,000 | 22.0 ± 1.0°C | 40 ± 10% RH |
| PCB Inner Layer | ISO 7 (Class 10,000) | — | 22.0 ± 2.0°C | 50 ± 5% RH |
| PCB Lamination | ISO 7–8 | — | 22.0 ± 2.0°C | 50 ± 5% RH |
| SMT Assembly | ISO 7–8 | — | 23.0 ± 3.0°C | 40–60% RH |

#### Chemical Safety Protocols

**Semiconductor-grade chemicals:**
- Stored in double-contained chemical delivery systems (CDSs)
- Gas panels: Automatically controlled with pneumatic shut-off valves, excess flow detection, and gas leak detectors
- Acid fume exhaust: Wet scrubber systems (NaOH for acid neutralisation, H₂SO₄ for caustic)
- Solvent fume exhaust: Activated carbon adsorption or thermal oxidiser
- Emergency: Chemical spill kits (per SDS), eye wash stations (within 10 seconds of travel), safety showers
- PPE: Chemical splash goggles, acid-resistant aprons, nitrile gloves, face shields for concentrated acid handling

**PCB fabrication chemicals:**
- Etchants: CuCl₂ and ammonia-based — corrosive and irritant. Contained in closed-loop spray systems.
- Photoresist developers: NaOH and Na₂CO₃ — alkaline, skin and eye irritant
- Solder paste: Contains flux solvents (isopropanol, glycol ethers) — fume extraction at print station
- Compliance: OSHA 29 CFR 1910.1200 (US), REACH/CLP Regulation (EU), GHS globally

#### Environmental and Waste Management

| Waste Stream | Source | Treatment | Disposal |
|-------------|--------|-----------|---------|
| Copper-bearing wastewater | Etching, plating, CMP | Precipitation (NaOH → Cu(OH)₂), filter press | Sludge to licensed hazardous waste facility |
| Fluoride wastewater | HF etching, CVD chamber clean | CaF₂ precipitation | Filter cake to landfill |
| Organic solvents | Photoresist strippers, cleaning | Distillation/recovery or incineration | Fuel blending or hazardous waste incineration |
| Spent etchant | PCB etching | Copper recovery (electrowinning) | Cu cathode sold as commodity |
| Exhaust gases | CVD (SiH₄, NF₃, CF₄), implant (BF₃, PH₃, AsH₃) | Point-of-use abatement (burn/wet scrub) | Treated to < TLV before atmospheric discharge |
| CMP slurry waste | CMP | Coagulation/sedimentation, ultrafiltration | Solid waste to landfill; water recycled |

**Water usage:**
- Semiconductor fab: 5,000–15,000 m³/day (for a large 300 mm fab)
- Ultra-Pure Water (UPW) specification: Resistivity ≥ 18.2 MΩ·cm, TOC < 1 ppb, particles ≥ 20 nm < 1/mL
- Water recycling rate: 60–80% (leading fabs: TSMC achieves > 85%)

**Greenhouse gas emissions:**
- NF₃ and CF₄ used in CVD chamber cleaning have GWP (Global Warming Potential) of 17,200 and 6,500 respectively
- Abatement: Plasma-based or combustion-based point-of-use systems (Edwards, DAS Environmental Expert)
- Industry commitment: WSC (World Semiconductor Council) targets for PFC emission reduction

#### Financial Overview

| Facility Type | Capital Expenditure | Annual OpEx | Cost per Unit |
|--------------|--------------------|-----------|----|
| Leading-edge semiconductor fab (300mm, <5nm) | $15–$28 billion | $3–$5 billion/yr | $15,000–$20,000 per wafer |
| Mature node semiconductor fab (200/300mm, 28nm+) | $3–$8 billion | $500M–$1.5B/yr | $2,000–$5,000 per wafer |
| Advanced PCB fabrication facility (HDI) | $20–$100 million | $10–$30M/yr | $5–$200 per board |
| Standard PCB fabrication facility | $5–$30 million | $3–$10M/yr | $0.50–$50 per board |
| SMT assembly line (high-volume) | $2–$10 million per line | $1–$5M/yr per line | $0.10–$10 per assembly |
| Advanced packaging facility (CoWoS, SoIC) | $500M–$5 billion | $100M–$1B/yr | $500–$5,000+ per package |

**Quality Certifications Required:**
- Semiconductor: ISO 9001, IATF 16949 (automotive), AS9100 (aerospace)
- PCB fabrication: ISO 9001, IPC-6012 (rigid PCBs), IPC-6013 (flex), IATF 16949 (automotive), NADCAP (aerospace)
- SMT assembly: ISO 9001, IPC-A-610 (workmanship), J-STD-001 (soldering), IATF 16949 (automotive)
- Environmental: ISO 14001
- Occupational health and safety: ISO 45001

---

> **End of Section 3 — Engineering Disciplines in PCB & Chip Manufacturing**
