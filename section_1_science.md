# SCIENCE — PCB & Chip Manufacturing

---

## 1. Process Chemistry — Wet & Dry Processing

Modern PCB and semiconductor fabrication depend on precisely controlled chemical processes—both wet (solution-based) and dry (plasma/gas-phase)—to deposit, pattern, and etch conductive and dielectric materials with sub-micron accuracy. This section examines the core chemistries, their thermodynamic and kinetic foundations, equipment, and operational parameters.

---

### 1.1 Acid Copper Electroplating

Acid copper electroplating is the workhorse metallisation process in PCB manufacturing, responsible for building up copper thickness in through-holes, blind vias, and on surface traces. The process relies on electrochemical reduction of Cu²⁺ ions from an acidic sulfate bath onto a conductive substrate (cathode).

#### 1.1.1 Faraday's Laws of Electrolysis

The mass of copper deposited is governed by **Faraday's laws**:

**First Law:** The mass of substance deposited at an electrode is directly proportional to the quantity of electric charge passed through the electrolyte.

$$m = \frac{Q}{F} \cdot \frac{M}{z}$$

Where:
- *m* = mass deposited (g)
- *Q* = total charge (Coulombs) = *I × t* (current × time)
- *F* = Faraday's constant = 96,485 C/mol
- *M* = molar mass of copper = 63.546 g/mol
- *z* = valence (electrons transferred per ion) = 2 for Cu²⁺ → Cu⁰

**Second Law:** When the same quantity of electric charge passes through multiple electrolytes, the masses deposited are proportional to their electrochemical equivalents (*M/z*).

**Practical Deposit Calculation:**

For copper (M = 63.546, z = 2):

$$\text{Deposition rate} = \frac{63.546}{2 \times 96485} \times \frac{I}{A} \times 3600 \; \text{g/dm²/hr}$$

At 100% cathode efficiency, 1 A·hr deposits **1.186 g of copper**. With typical cathode efficiency of 95–98% in acid copper baths, the practical figure is approximately **1.13–1.16 g/A·hr**.

**Thickness Calculation:**

$$d = \frac{m}{\rho \times A} = \frac{I \times t \times M}{z \times F \times \rho \times A}$$

Where ρ (copper density) = 8.96 g/cm³. At 20 ASF (approximately 2.15 A/dm²), the deposition rate is roughly **25 μm/hr (1 mil/hr)**.

#### 1.1.2 Current Density and Distribution

| Parameter | Typical Range | Notes |
|-----------|--------------|-------|
| Current density (acid copper) | 15–25 ASF (1.6–2.7 A/dm²) | Higher for DC, lower for pulse |
| Pattern plating | 20–40 ASF | Higher due to reduced cathode area |
| Pulse plating frequency | 10–100 Hz | Improves throwing power |
| Pulse duty cycle | 50–80% | Forward pulse dominant |
| Reverse pulse (PPR) | 5–20% of forward | Dissolves nodules, levels deposit |

**Primary current distribution** depends only on geometry (Ohm's law), causing higher current density at edges and corners. **Secondary distribution** includes polarisation effects (Tafel kinetics), improving uniformity. **Tertiary distribution** incorporates mass transport (diffusion), which becomes important at high current densities where depletion zones form.

**Throwing power**—the ability of a plating bath to deposit uniformly into recesses (e.g., through-holes with aspect ratios >8:1)—is quantified by:

$$TP (\%) = \frac{t_{\text{hole}} - t_{\text{surface}}}{t_{\text{surface}}} \times 100$$

Modern acid copper baths achieve >85% throwing power through additive chemistry.

#### 1.1.3 Bath Chemistry

A standard acid copper electroplating bath comprises:

| Component | Concentration | Function |
|-----------|--------------|----------|
| CuSO₄·5H₂O | 60–80 g/L Cu²⁺ (metal) | Copper ion source |
| H₂SO₄ | 180–220 g/L | Conductivity, anode dissolution |
| Cl⁻ (as HCl) | 40–80 ppm | Activates suppressor adsorption |
| Temperature | 22–28°C | Rate control; higher = faster but rougher |

> [!IMPORTANT]
> The H₂SO₄ concentration is intentionally high relative to Cu²⁺. This ensures high solution conductivity (>50 S/m), which improves secondary current distribution and thus throwing power. The Cu:acid ratio is typically kept at 1:3 to 1:4 by weight.

**Chloride Control:** Cl⁻ ions are critical co-factors for suppressor function. Below 30 ppm, suppressors lose effectiveness, causing rough or nodular deposits. Above 100 ppm, the anode can passivate, and Cu⁺ (cuprous) complexes form CuCl precipitates that cloud the bath.

#### 1.1.4 Organic Additives — The Three-Additive System

Modern acid copper plating achieves mirror-bright, level deposits through a precisely balanced system of three organic additive classes:

**1. Suppressors (Carriers/Wetting Agents):**
- Chemistry: High-molecular-weight polyethylene glycol (PEG, MW 4000–8000) or polypropylene glycol (PPG) polymers
- Mechanism: Adsorb strongly on copper surface in presence of Cl⁻, forming a PEG–Cl⁻–Cu⁺ complex that dramatically increases polarisation (overpotential), effectively inhibiting deposition
- Adsorb preferentially on exposed surfaces (not in recesses), enabling bottom-up fill
- Concentration: 5–15 mL/L (proprietary formulations)

**2. Brighteners (Accelerators):**
- Chemistry: Sulfur-containing organic compounds — mercaptopropane sulfonic acid (MPS, also called SPS as disulfide) and bis-(3-sulfopropyl)-disulfide (SPS)
- Mechanism: Competitive adsorption displaces the suppressor layer, reducing overpotential and accelerating local deposition rate
- Accumulate at the bottom of vias/trenches (due to area reduction during filling), creating a concentration gradient that drives bottom-up (superfilling) deposition
- Concentration: 2–10 mL/L

**3. Levellers:**
- Chemistry: Nitrogen-containing compounds — polyethyleneimine (PEI), Janus Green B, or proprietary cationic dyes
- Mechanism: Diffusion-controlled adsorption — accumulate on high-current-density protruding features, locally suppressing deposition and "levelling" the deposit
- Consumption: Incorporated (consumed) into the deposit, requiring continuous replenishment
- Concentration: 1–5 mL/L

```
                 ┌─────────────────────────┐
                 │   Suppressor (PEG/PPG)  │
                 │   ↓ inhibits surface    │
                 │                         │
    Surface ─────│   Accelerator (SPS)     │───── Via Bottom
    (inhibited)  │   ↓ displaces PEG      │      (accelerated)
                 │                         │
                 │   Leveller (PEI)        │
                 │   ↓ inhibits protrusions│
                 └─────────────────────────┘
```

**Superfilling Mechanism (CEAC — Curvature Enhanced Accelerator Coverage):**
As copper fills a via from the bottom up, the bottom surface area decreases. The accelerator (SPS) concentration per unit area increases, further accelerating deposition at the bottom while the suppressor dominates on the wider surface. This positive feedback loop enables void-free via fill for aspect ratios >12:1.

#### 1.1.5 Anode Materials

| Anode Type | Composition | Characteristics |
|-----------|-------------|-----------------|
| Phosphorised copper | Cu + 0.04–0.06% P | Industry standard; P forms black film (CuH₂PO₄ sludge) that prevents nodular anode dissolution; maintains smooth anode surface |
| Copper nuggets in Ti basket | OFHC Cu nuggets | Used with anode bags; easier to replenish |
| Insoluble (IrO₂/Ti, PbO₂) | Platinised titanium | Used in pulse plating; Cu²⁺ replenished via CuSO₄ dosing; generates O₂ at anode; avoids anode sludge |

**Anode bag requirements:** Polypropylene or polyester bags (1–5 μm filtration) contain anode sludge. Bags must be pre-leached in 10% H₂SO₄ to remove organic contaminants.

#### 1.1.6 Hull Cell Testing

The Hull cell is a trapezoidal plating cell (267 mL capacity) used for rapid evaluation of bath performance and additive balance:

- **Geometry:** Angled cathode (267 mL cell: cathode panel 100 × 65 mm at 73° angle to anode)
- **Current:** Typically 2A for 10 minutes (for acid copper)
- **Current density range:** The angled geometry creates a continuous current density gradient from ~0.5 to ~10 A/dm² across the panel
- **Evaluation:** Visual inspection of brightness, coverage, burning (at high CD end), dullness/skip plating (at low CD end)
- **Frequency:** Every 2–4 hours during production; mandatory after chemical additions

**Analytical Methods for Bath Control:**

| Parameter | Method | Frequency |
|-----------|--------|-----------|
| Cu²⁺ | Titration (iodometric or EDTA) | Every 4 hrs |
| H₂SO₄ | Titration (acid-base with NaOH) | Every 4 hrs |
| Cl⁻ | Silver nitrate titration (potentiometric) | Daily |
| Organic additives | CVS (Cyclic Voltammetric Stripping) | Every 4–8 hrs |
| Temperature | Inline thermocouple | Continuous |
| Specific gravity | Hydrometer or inline densitometer | Daily |

**Equipment Manufacturers:**
- **Atotech (Lam Research):** Uniplate® horizontal electrolytic plating line — conveyorised, designed for uniform copper deposition on panels up to 24" × 30"; integrated rectifier control with pulse/reverse capability
- **Chemcut:** CES series vertical continuous plating systems
- **PAL (Process Automation Limited):** Vertical dip-tank lines with programmable hoist systems
- **MacDermid Enthone (Element Solutions Inc.):** Cupracid® TP and Cupracid® HF acid copper electrolyte systems, providing advanced suppressor/accelerator/leveller packages optimised for high-aspect-ratio via fill and fine-line patterning

#### 1.1.7 Safety Considerations

> [!CAUTION]
> Acid copper plating baths contain concentrated sulfuric acid (H₂SO₄, 180–220 g/L). Contact causes severe burns. Hydrogen gas evolves at cathode; ensure adequate ventilation (>0.5 m/s face velocity at tank lip). Sulfuric acid mist requires mist suppressors (PFOS-free per EU regulation; fluorosurfactant alternatives or mechanical mist suppressants). PPE: acid-resistant apron, face shield, acid-resistant gloves (butyl rubber or neoprene).

---

### 1.2 Cupric Chloride Etching

Cupric chloride (CuCl₂) is the predominant etchant for inner-layer patterns in PCB manufacturing due to its regenerability, consistent etch rate, and compatibility with continuous conveyorised equipment.

#### 1.2.1 Etch Chemistry

**Primary Etch Reaction:**

$$\text{CuCl}_2 + \text{Cu}^0 \rightarrow 2\text{CuCl}$$

The etchant (Cu²⁺) is reduced to Cu⁺ (cuprous chloride) while metallic copper is oxidised to Cu⁺. The reaction is driven by the Cu²⁺/Cu⁰ redox potential (+0.34 V SHE for Cu²⁺/Cu⁰).

**Regeneration Reaction (HCl + Oxidiser):**

To maintain etch activity, the spent etchant (CuCl, Cu⁺) must be oxidised back to CuCl₂ (Cu²⁺):

$$2\text{CuCl} + 2\text{HCl} + \frac{1}{2}\text{O}_2 \rightarrow 2\text{CuCl}_2 + \text{H}_2\text{O}$$

Alternative oxidisers include:
- **Chlorine gas (Cl₂):** $2\text{CuCl} + \text{Cl}_2 \rightarrow 2\text{CuCl}_2$ — most efficient but hazardous
- **Hydrogen peroxide (H₂O₂):** $2\text{CuCl} + \text{H}_2\text{O}_2 + 2\text{HCl} \rightarrow 2\text{CuCl}_2 + 2\text{H}_2\text{O}$ — safer, widely used
- **Sodium chlorate (NaClO₃):** For continuous regeneration in closed-loop systems

#### 1.2.2 Bath Parameters

| Parameter | Optimal Range | Notes |
|-----------|--------------|-------|
| Cu²⁺ content | 120–150 g/L | Controls etch rate |
| Free HCl | 1.5–2.5 N (55–90 g/L) | Maintains solubility, prevents CuCl precipitation |
| Specific gravity | 1.28–1.34 | Monitored as proxy for Cu content |
| ORP (redox potential) | +450 to +550 mV (vs Ag/AgCl) | Indicates Cu²⁺/Cu⁺ ratio; >520 mV optimal |
| Temperature | 48–55°C | Higher = faster etch; too high = resist damage |
| Etch rate | 30–55 μm/min (for 1 oz Cu) | Dependent on Cu²⁺, temp, spray pressure |
| pH | <1.0 | Strongly acidic |

#### 1.2.3 Etch Factor and Fine-Line Considerations

**Etch factor** quantifies the anisotropy of the etch profile:

$$\text{Etch Factor (EF)} = \frac{\text{Etch Depth (d)}}{\text{Undercut per side (u)}}$$

| Technology | Etch Factor | Minimum Line/Space | Copper Thickness |
|-----------|-------------|-------------------|-----------------|
| Standard subtractive | 2:1–3:1 | 75/75 μm (3/3 mil) | 1 oz (35μm) |
| Fine-line subtractive | 3:1–4:1 | 50/50 μm (2/2 mil) | 0.5 oz (18μm) |
| mSAP (modified Semi-Additive) | >5:1 (flash etch) | 25/25 μm (1/1 mil) | 2–5 μm seed |
| SAP (Semi-Additive) | N/A (additive) | 10/10 μm | Plated up |

> [!NOTE]
> The trend toward mSAP and SAP processes is driven by the inadequacy of subtractive etching for lines/spaces below 50 μm. In mSAP, a thin (2–5 μm) copper seed layer is applied, pattern-plated to desired thickness, then flash-etched to remove only the seed layer, minimising undercut.

#### 1.2.4 Equipment — Conveyorised Spray Etch Modules

Modern etching uses horizontal conveyorised spray machines:

- **Chemcut (USA):** Guardian series — modular spray etch with inline etch rate monitoring, closed-loop regeneration, etch uniformity ±5% across 24" panel width. Spray pressure 1.5–3.0 bar; nozzle type: fan-spray or conical.
- **Schmid (Germany):** InlinePlate® etch module — integrated with developing and stripping modules; conveyorised at 1.0–3.5 m/min; adjustable spray manifold angles (oscillating or fixed).
- **Bungard Elektronik (Germany):** Compact spray etch systems for prototyping.

**Spray System Design:**
- Nozzle pattern: Overlapping coverage to eliminate "stripe" defects
- Oscillation: Lateral oscillation (±25 mm stroke) of spray headers to improve uniformity
- Sump filtration: Continuous filtration (5 μm bag filters) to remove etch debris
- Rollers: EPDM or CPVC transport rollers; nip rollers at entry/exit to contain chemistry
- Exhaust: Ducted exhaust with scrubber (NaOH or water) for HCl vapour control

#### 1.2.5 Alternative Etchants

**Ammoniacal Etch (Alkaline Cupric Chloride):**

$$\text{Cu(NH}_3\text{)}_4\text{Cl}_2 + \text{Cu}^0 \rightarrow 2\text{Cu(NH}_3\text{)}_2\text{Cl}$$

- pH: 8.0–8.8; temperature: 45–55°C
- Etch rate: 20–40 μm/min
- Advantage: Compatible with tin or tin-lead etch resist (does not attack Sn); preferred for outer layer etching with Sn etch resist
- Disadvantage: Ammonia fumes require enhanced ventilation; more difficult to regenerate; copper recovery via electrolysis or crystallisation
- Regeneration: Aeration + NH₄Cl replenishment

**Ferric Chloride (FeCl₃):**

$$2\text{FeCl}_3 + \text{Cu}^0 \rightarrow \text{CuCl}_2 + 2\text{FeCl}_2$$

- Concentration: 35–42° Baumé (specific gravity 1.32–1.40)
- Etch rate: 25–50 μm/min at 45–55°C
- Advantage: Inexpensive, simple chemistry
- Disadvantage: Not easily regenerated in-line (typically batch replaced); higher undercutting; stains equipment; incompatible with tin etch resist (attacks Sn)
- Use: Prototyping, chemical milling, flexible circuit etching

| Etchant | Etch Rate | Etch Factor | Regeneration | Resist Compatibility |
|---------|-----------|-------------|--------------|---------------------|
| CuCl₂/HCl | 30–55 μm/min | 3:1–4:1 | Inline (HCl + O₂/H₂O₂/Cl₂) | Photoresist, dry film |
| Ammoniacal | 20–40 μm/min | 3:1 | Aeration + NH₄Cl | Sn/Pb, Sn, photoresist |
| FeCl₃ | 25–50 μm/min | 2:1–3:1 | Not practical inline | Photoresist only |

#### 1.2.6 Waste Management and Copper Recovery

Spent CuCl₂ etchant contains 120–170 g/L dissolved copper — a valuable resource. Recovery methods:

1. **Electrolytic recovery (electrowinning):** Cu²⁺ ions plated onto cathode at 2–3 V; yields 99.9%+ copper cathodes; 2–5 kWh/kg Cu energy cost
2. **Copper oxide precipitation:** Adding NaOH to pH 8–10 precipitates Cu(OH)₂, calcined to CuO; sold as pigment or copper source
3. **Crystallisation:** Controlled cooling precipitates CuCl₂·2H₂O crystals for reuse or sale
4. **Ion exchange/liquid-liquid extraction:** Selective copper removal for dilute streams

> [!WARNING]
> CuCl₂ etchant waste is classified as hazardous (EPA D007 for chromium if present, or F-listed for solvent-contaminated wastes). HCl vapour emissions require scrubbing to <3 ppm at stack. Facilities must comply with local discharge limits (typically <3 mg/L Cu in wastewater after treatment).

---

### 1.3 Electroless Copper (PTH — Plated Through Hole)

Electroless copper deposition is an **autocatalytic** (not electrolytic) process that deposits copper on non-conductive surfaces — critically, the drilled through-hole walls made of epoxy-glass laminate — without external electrical current.

#### 1.3.1 Process Flow

The complete electroless copper process for PTH follows this sequence:

```
Drilling → Desmear → Conditioner → Micro-etch → Pre-dip → 
Catalyst (Pd/Sn) → Accelerator → Electroless Cu Bath → 
Flash Electrolytic Copper
```

#### 1.3.2 Pd/Sn Catalyst Activation

The non-conductive hole wall must first be rendered catalytic. The industry-standard catalyst is a **colloidal palladium-tin system**:

**Sensitisation/Activation (Two-Step Traditional):**

1. **Sensitiser:** SnCl₂ in HCl (10–20 g/L Sn²⁺, 40 mL/L HCl) — Sn²⁺ ions adsorb on the substrate surface
2. **Activator:** PdCl₂ in HCl (0.1–0.3 g/L Pd²⁺, 5 mL/L HCl) — Galvanic displacement:

$$\text{Sn}^{2+} + \text{Pd}^{2+} \rightarrow \text{Sn}^{4+} + \text{Pd}^0$$

Metallic palladium nuclei (~2–5 nm diameter) form on the surface, serving as catalytic sites.

**One-Step Colloidal Catalyst (Modern Standard):**

A colloidal dispersion of Pd/Sn in acidic chloride solution (e.g., MacDermid Enthone **Udique® Catalyst 4008**, or Atotech **Neoganth® 834**):

- Pd: 150–250 ppm
- SnCl₂: 15–35 g/L
- HCl: 200–300 mL/L
- Temperature: 38–45°C
- Immersion time: 3–7 minutes

**Accelerator Step:**

After catalysis, an accelerator solution (e.g., fluoroboric acid or sulfuric acid) removes the protective Sn(OH)₂ shell from the Pd/Sn colloid, exposing the catalytic Pd:

$$\text{Sn(OH)}_2 \text{ (shell)} \xrightarrow{\text{H}_2\text{SO}_4} \text{Sn}^{4+} + \text{SO}_4^{2-} + \text{H}_2\text{O}$$

#### 1.3.3 Autocatalytic Deposition Mechanism

The electroless copper bath deposits copper via the **formaldehyde reduction** of Cu²⁺:

**Overall Reaction:**

$$\text{Cu}^{2+} + 2\text{HCHO} + 4\text{OH}^- \rightarrow \text{Cu}^0 + 2\text{HCO}_2^- + 2\text{H}_2\text{O} + \text{H}_2 \uparrow$$

This reaction occurs **only on catalytic surfaces** (Pd nuclei, or previously deposited Cu) — hence "autocatalytic." The reaction does not occur homogeneously in solution (which would cause bath decomposition).

**Mechanistic Detail (Mixed Potential Theory):**

The overall reaction is the sum of two half-reactions occurring at the same mixed potential:

- **Anodic (formaldehyde oxidation):**
  $$\text{HCHO} + 2\text{OH}^- \rightarrow \text{HCO}_2^- + \text{H}_2\text{O} + \frac{1}{2}\text{H}_2 + e^-$$

- **Cathodic (copper reduction):**
  $$\text{Cu}^{2+} + 2e^- \rightarrow \text{Cu}^0$$

The mixed potential sits between the reversible potentials of the two half-reactions, ensuring both proceed simultaneously.

#### 1.3.4 Bath Composition

| Component | Concentration | Function |
|-----------|--------------|----------|
| CuSO₄·5H₂O | 10–15 g/L (2.5–3.5 g/L Cu²⁺) | Copper source |
| HCHO (formaldehyde, 37%) | 3–5 g/L | Reducing agent |
| NaOH | To pH 12.3–13.0 | Activates formaldehyde; drives reaction |
| EDTA (Na₄EDTA) or Tartrate | 30–45 g/L | Complexing agent — prevents Cu(OH)₂ precipitation at high pH |
| Stabiliser (2,2'-dipyridyl, thiourea, cyanide trace) | ppm levels | Prevents spontaneous decomposition |
| Surfactant (Triton X-100) | 0.05–0.1 g/L | Wetting, void prevention |
| Temperature | 30–36°C | Higher = faster but less stable |

**Deposition Rate:** 2–5 μm/hr (typical for PTH — only 0.3–0.8 μm is needed as a conductive seed layer for subsequent electrolytic copper plating)

#### 1.3.5 Bath Stability and Failure Modes

The electroless copper bath is thermodynamically **unstable** — the driving force for copper reduction exists throughout the solution. Stability depends on:

1. **Complexing agent:** EDTA sequesters Cu²⁺, raising the reduction potential above the mixed potential away from catalytic surfaces
2. **Stabilisers:** Trace poisons (2,2'-dipyridyl, mercaptobenzothiazole at 1–5 ppm) selectively poison adventitious catalytic sites (dust, Cu particles) without affecting intended deposition
3. **Filtration:** Continuous filtration (1 μm) removes Cu particles that could serve as decomposition nuclei
4. **Temperature control:** ±1°C — overheating accelerates decomposition exponentially

**Bath decomposition** ("plate-out") — uncontrolled precipitation of copper powder throughout the bath — is catastrophic and requires complete bath dump, clean, and remake. Cost: $5,000–$15,000 per event including downtime.

#### 1.3.6 Equipment

- **Atotech:** Uniplate® Process Module for electroless copper — horizontal conveyorised; 6–12 chambers (cleaner → conditioner → micro-etch → pre-dip → catalyst → accelerator → electroless Cu → rinse)
- **MacDermid Enthone:** MACuPlex® and Udique® electroless copper processes — high-reliability formulations for aerospace/military (IPC Class 3)
- **Process tank material:** Polypropylene (PP) or PVDF lined tanks; PTFE heaters; CPVC piping

> [!NOTE]
> **Alternatives to Formaldehyde-Based Electroless Copper:** Due to formaldehyde's classification as a carcinogen (IARC Group 1), alternative reducing agents have been developed — notably glyoxylic acid (CHOCOOH) and hypophosphite. However, formaldehyde remains dominant due to its superior deposition quality and lower cost. Enhanced ventilation (slot exhaust, LEV) and bath enclosure are mandatory.

---

### 1.4 Photoresist Chemistry

Photoresists are radiation-sensitive polymeric materials that undergo chemical changes upon exposure to UV light, enabling selective patterning of underlying copper or other substrates through developing, etching, and stripping processes.

#### 1.4.1 Positive Photoresists — DNQ/Novolac System

In positive resists, **exposed areas become soluble** in the developer.

**Composition:**
- **Resin matrix:** Novolac resin — phenol-formaldehyde copolymer (Mw 5,000–30,000); soluble in aqueous base but dissolution rate is slow
- **Photoactive compound (PAC):** Diazonaphthoquinone (DNQ) — typically DNQ-5-sulfonate ester bonded to a polyhydroxybenzophenone ballast group
- **Solvent:** PGMEA (propylene glycol monomethyl ether acetate) for spin coating

**Photochemistry (Wolff Rearrangement):**

Upon UV exposure (i-line 365 nm or g-line 436 nm), DNQ undergoes:

$$\text{DNQ (diazonaphthoquinone)} \xrightarrow{h\nu} \text{Ketene intermediate} \xrightarrow{+\text{H}_2\text{O}} \text{Indene carboxylic acid}$$

1. DNQ absorbs UV → loses N₂ gas → forms a reactive carbene
2. Carbene rearranges (Wolff rearrangement) to a ketene
3. Ketene reacts with ambient water → indene carboxylic acid (ICA)

**Dissolution Rate Change:**
- Unexposed DNQ/novolac: dissolution rate ~1 nm/s in 2.38% TMAH (DNQ acts as dissolution inhibitor)
- Exposed (ICA/novolac): dissolution rate ~100–1000 nm/s (ICA acts as dissolution accelerator)
- Dissolution contrast ratio: 100:1 to 1000:1

**Developer:** 2.38% w/w tetramethylammonium hydroxide (TMAH) in DI water — this is the universal industry standard concentration, used for virtually all positive photoresists.

#### 1.4.2 Negative Photoresists

In negative resists, **exposed areas become insoluble** (cross-linked).

**Dry Film Photoresist (PCB Industry Standard):**
- Composition: Acrylate monomers + photoinitiator + binder polymer + PET carrier film + PE cover film
- Brand examples: DuPont Riston®, Hitachi Chemical RY-series, Asahi Kasei Sunfort®
- Thickness: 15–75 μm (standard: 25, 38, 50 μm)
- Lamination: Hot-roll laminator at 105–115°C, 3–5 bar pressure, speed 1–3 m/min
- Photoinitiator: Typically bis(2,4,6-trimethylbenzoyl)phenylphosphine oxide (BAPO) or similar Type I initiator
- Cross-linking mechanism: Free-radical polymerisation of multifunctional acrylate monomers upon UV exposure

**SU-8 (Thick-Film Negative Epoxy Resist):**
- Chemistry: EPON SU-8 epoxy resin (octafunctional bisphenol-A-formaldehyde novolac glycidyl ether) + triarylsulfonium hexafluoroantimonate photoacid generator (PAG)
- Mechanism: UV exposure generates strong acid (H⁺SbF₆⁻) → catalyses cationic ring-opening polymerisation of epoxide groups during post-exposure bake (PEB)
- Thickness: 1 μm to >300 μm in single coat; extreme aspect ratios >20:1
- Applications: MEMS structures, microfluidics, thick solder mask features

#### 1.4.3 UV Exposure Parameters

| Wavelength | Designation | Source | Primary Use |
|-----------|-------------|--------|-------------|
| 365 nm | i-line | Hg arc lamp | IC lithography (≥350 nm node), PCB |
| 405 nm | h-line | Hg arc lamp / LED | PCB, solder mask |
| 436 nm | g-line | Hg arc lamp | PCB inner/outer layers |
| Broadband | — | Hg arc lamp (350–450 nm) | Standard PCB |

**Resolution vs. Thickness:**

$$\text{Resolution} \approx k_1 \cdot \frac{\lambda}{\text{NA}} \quad \text{(for projection lithography)}$$

For contact/proximity printing (used in PCB):

$$\text{Resolution} \approx \sqrt{\lambda \cdot g}$$

Where *g* is the gap between mask and resist surface. At g = 25 μm and λ = 365 nm, minimum feature ≈ 3 μm (theoretical), but practical limit in PCB is ~25–50 μm due to diffraction, registration, and substrate flatness.

**Resist thickness impacts:**
- Thinner resist → better resolution (less diffraction within resist depth)
- Thicker resist → better etch resistance, but standing-wave effects, reduced contrast
- For 50/50 μm L/S: 25–38 μm dry film is optimal
- For 25/25 μm L/S: 15–20 μm dry film or liquid photoresist (LPI)

#### 1.4.4 Safety and Environmental

> [!WARNING]
> **Formaldehyde** (in novolac resin manufacture): OSHA PEL 0.75 ppm TWA, STEL 2 ppm; carcinogen (IARC Group 1). **PGMEA** (resist solvent): flammable (flash point 42°C), moderate toxicity — OSHA PEL 100 ppm. **TMAH** (developer): extremely toxic by ingestion/absorption — 1 mL of 25% TMAH can be lethal; neurotoxic. All resist stripping waste (NaOH or proprietary strippers) contains dissolved organics requiring chemical oxygen demand (COD) treatment before discharge.

---

### 1.5 ENIG Surface Finish (Electroless Nickel / Immersion Gold)

ENIG is the most widely used lead-free surface finish for solderable and wire-bondable PCBs, providing a flat, coplanar surface suitable for fine-pitch BGA and SMD components.

#### 1.5.1 Process Sequence

```
Acid Clean → Micro-etch → Catalyst (Pd) → Electroless Ni-P → 
Immersion Au → Rinse → Dry
```

#### 1.5.2 Electroless Nickel-Phosphorus (Ni-P) Deposition

**Reaction Chemistry (Hypophosphite Reduction):**

$$\text{Ni}^{2+} + \text{H}_2\text{PO}_2^- + \text{H}_2\text{O} \xrightarrow{\text{cat.}} \text{Ni}^0 + \text{H}_2\text{PO}_3^- + 2\text{H}^+$$

Simultaneously, phosphorus co-deposits:

$$\text{H}_2\text{PO}_2^- + \text{H}^+ \rightarrow \text{P}^0 + \text{H}_2\text{O} + \frac{1}{2}\text{H}_2$$

The deposit is a **Ni-P alloy** with 7–12 wt% phosphorus (mid-P). The phosphorus content critically affects corrosion resistance, solderability, and susceptibility to black pad.

**Bath Composition:**

| Component | Concentration | Function |
|-----------|--------------|----------|
| NiSO₄·6H₂O | 20–30 g/L Ni²⁺ | Nickel source |
| NaH₂PO₂·H₂O | 20–30 g/L | Reducing agent + P source |
| Complexing agents (lactic acid, glycolic acid) | 15–25 g/L | Prevent Ni(OH)₂ precipitation; control rate |
| Stabiliser (Pb²⁺ or thiourea, ppm) | 0.5–3 ppm | Prevent spontaneous decomposition |
| pH (adjusted with NH₄OH or NaOH) | 4.6–5.2 | Rate and P-content control |
| Temperature | 82–90°C | Deposition rate control |

**Deposition Rate:** 12–25 μm/hr at 85°C

**Target Thickness:** 3–6 μm Ni-P per IPC-4552 Rev. B

#### 1.5.3 Immersion Gold Deposition

Gold deposits via a **galvanic displacement** (immersion) reaction — Ni is oxidised to provide electrons for Au³⁺ reduction:

$$\text{Au}^{3+} + \frac{3}{2}\text{Ni}^0 \rightarrow \text{Au}^0 + \frac{3}{2}\text{Ni}^{2+}$$

This reaction is **self-limiting** — once the gold layer covers the nickel surface completely, the galvanic couple is broken and deposition stops. This inherently limits gold thickness to 0.05–0.10 μm (2–4 μ-inches).

**Bath:** Gold cyanide or gold sulfite complex, pH 4.5–5.5, temperature 80–90°C.

**Target Thickness:** 0.05–0.10 μm Au per IPC-4552 Rev. B (minimum 0.05 μm for solderability, maximum 0.10 μm to prevent gold embrittlement in solder joints).

#### 1.5.4 Black Pad Defect

**Black pad** is the most critical failure mode of ENIG — an interfacial corrosion defect that causes solder joint fracture at the Ni-P/Au interface.

**Mechanism:**
1. Excessive corrosive attack on the Ni-P surface during immersion gold deposition
2. Galvanic displacement preferentially attacks high-P phases (nickel phosphide, Ni₃P) at grain boundaries in the Ni-P deposit
3. Creates a porous, oxidised, phosphorus-enriched ("mud-flat cracking") layer at the Ni-Au interface
4. During soldering, the solder wets the gold but fails to bond to the corroded Ni surface → brittle fracture

**Root Causes:**
- Excessive gold bath aggressiveness (pH too low, temperature too high)
- High phosphorus content in Ni deposit (>12 wt% P) creating more reactive Ni₃P phases
- Excessive immersion time in Au bath
- Contamination of Ni surface (delay before Au immersion)

**Prevention:**
- Mid-P nickel (8–10 wt% P) — balance corrosion resistance vs. black pad susceptibility
- Controlled Au bath parameters (pH 4.8–5.2, temperature 83–87°C, immersion time 8–15 min)
- Minimise delay between Ni and Au steps (<60 seconds)
- Use of modern "non-aggressive" Au formulations (higher complexing, lower free Au³⁺)
- IPC-4552 Rev. B acceptance criteria: visual inspection, cross-section, XRF thickness

#### 1.5.5 Alternative Surface Finishes (Comparison)

| Finish | Thickness | Shelf Life | Cost (relative) | Solderability | Wire Bonding |
|--------|-----------|------------|-----------------|---------------|-------------|
| ENIG | 3–6μm Ni + 0.05–0.1μm Au | 12+ months | 1.0× (baseline) | Excellent | Yes (Au ball bond) |
| HASL (lead-free, SnCu) | 1–40 μm (variable) | 12 months | 0.5× | Excellent | No |
| OSP (Organic Solderability Preservative) | 0.2–0.5 μm | 6 months | 0.3× | Good (1–2 reflows) | No |
| Immersion Sn | 0.8–1.5 μm | 6 months | 0.6× | Good | No |
| Immersion Ag | 0.15–0.4 μm | 6 months (tarnish) | 0.5× | Good | No |
| ENEPIG | 3–6μm Ni + 0.05–0.15μm Pd + 0.03–0.05μm Au | 12+ months | 1.5× | Excellent | Yes (Au & Al wire) |
| Hard Au (electrolytic) | 0.5–2.5 μm Au over 2–5 μm Ni | 24+ months | 5–15× | N/A (contact pads) | Yes |

---

### 1.6 Permanganate Desmear

After mechanical drilling, the through-hole walls are coated with a **smear** — a thin layer of molten and re-deposited epoxy resin that was melted by the drill bit's frictional heat (>200°C at drill tip). This smear insulates the hole wall from the copper inner layers, preventing reliable interconnection. Permanganate desmear chemically removes this smear.

#### 1.6.1 Three-Step Process Chemistry

**Step 1 — Swell (Solvent Swell)**

$$\text{Epoxy resin} + \text{Organic solvent (glycol ether)} \rightarrow \text{Swollen, softened resin}$$

- Chemistry: Diethylene glycol monobutyl ether (butyl carbitol) in alkaline solution, or N-methyl-2-pyrrolidone (NMP)
- Purpose: Penetrates and swells the epoxy smear layer, making it accessible to permanganate oxidation
- Conditions: 70–80°C, 3–7 minutes immersion
- Does NOT attack glass fibres

**Step 2 — Etch (Permanganate Oxidation)**

$$\text{Epoxy (C-C, C-H bonds)} + \text{KMnO}_4 \xrightarrow{\text{NaOH}} \text{CO}_2 + \text{H}_2\text{O} + \text{MnO}_2 \downarrow$$

The oxidation state change of manganese:

$$\text{Mn}^{7+} \text{(MnO}_4^-\text{, purple)} \xrightarrow{\text{reduction}} \text{Mn}^{4+} \text{(MnO}_2\text{, brown)}$$

- Chemistry: KMnO₄ 55–75 g/L in NaOH 40–50 g/L
- Temperature: 75–85°C
- Time: 8–15 minutes
- pH: >13 (strongly alkaline — required for MnO₄⁻ stability)
- Consumption monitoring: Mn⁷⁺/Mn⁴⁺ ratio via ORP measurement; replenish permanganate when ORP drops below +200 mV (vs Ag/AgCl)

**Step 3 — Neutralise (Reduce Residual MnO₂)**

$$3\text{MnO}_2 + 4\text{HCl} + \text{Reducing agent} \rightarrow \text{Mn}^{2+} + \text{Cl}^- + \text{H}_2\text{O}$$

Or using a dedicated neutraliser:

$$\text{MnO}_2 + \text{H}_2\text{SO}_4 + \text{H}_2\text{O}_2 \rightarrow \text{MnSO}_4 + \text{O}_2 + \text{H}_2\text{O}$$

- Chemistry: Sulfuric acid (3–5%) + hydrogen peroxide (3–5%) or proprietary neutraliser (hydroxylamine sulfate)
- Purpose: Removes brown MnO₂ residue from hole walls and surface; prevents catalyst poisoning downstream
- Temperature: 40–50°C
- Time: 3–5 minutes

#### 1.6.2 Alternative — Plasma Desmear

For extreme aspect ratio holes (>15:1) or PTFE (Teflon) substrates where permanganate is ineffective:

- **Gas mixture:** CF₄/O₂ (typically 20/80 ratio) or CF₄/N₂/O₂
- **Mechanism:** O₂ plasma oxidises organic resin; CF₄ provides F radicals that attack glass
- **Parameters:** 100–500 W RF power, 100–500 mTorr pressure, 15–60 minutes
- **Equipment:** Nordson MARCH plasma systems (RIE or barrel reactor), Diener Plasma
- **Advantage:** Isotropic etch into deepest holes; no wet chemistry; effective on PTFE
- **Disadvantage:** Slower, expensive equipment, batch process (not inline)

---

### 1.7 RoHS/REACH Compliance in PCB Manufacturing

#### 1.7.1 Regulatory Framework

**RoHS (Restriction of Hazardous Substances) — EU Directive 2011/65/EU (RoHS 2):**

| Substance | Maximum Concentration (by weight in homogeneous material) |
|-----------|--------------------------------------------------------|
| Lead (Pb) | 0.1% (1000 ppm) |
| Mercury (Hg) | 0.1% |
| Cadmium (Cd) | 0.01% (100 ppm) |
| Hexavalent Chromium (Cr⁶⁺) | 0.1% |
| PBB (polybrominated biphenyls) | 0.1% |
| PBDE (polybrominated diphenyl ethers) | 0.1% |
| DEHP (bis(2-ethylhexyl) phthalate) | 0.1% |
| BBP (butyl benzyl phthalate) | 0.1% |
| DBP (dibutyl phthalate) | 0.1% |
| DIBP (diisobutyl phthalate) | 0.1% |

**REACH (Registration, Evaluation, Authorisation, Restriction of Chemicals) — EC 1907/2006:**
- SVHC (Substances of Very High Concern) Candidate List: >240 substances (as of 2025)
- Notification threshold: >0.1% w/w in any article
- PCB-relevant SVHCs: lead compounds, boric acid (flux), PFOS/PFOA (mist suppressors, now banned), certain flame retardants

#### 1.7.2 Lead-Free Solder Alloys

| Alloy | Composition | Melting Point | Key Properties |
|-------|------------|---------------|----------------|
| SAC305 | Sn96.5/Ag3.0/Cu0.5 | 217–220°C (near-eutectic) | Industry standard; good reliability; 15–30% more expensive than SnPb |
| SAC387 | Sn95.5/Ag3.8/Cu0.7 | 217°C (eutectic) | Slightly better wetting than SAC305 |
| SAC105 | Sn98.5/Ag1.0/Cu0.5 | 217–227°C | Lower Ag cost; reduced thermal fatigue but improved drop-shock performance |
| SnCu0.7 | Sn99.3/Cu0.7 | 227°C | Lowest cost Pb-free; wave soldering; dull joints |
| SnBi58 | Sn42/Bi58 | 138°C | Low-temperature soldering; brittle; used for heat-sensitive components |
| **Reference: SnPb** | Sn63/Pb37 | 183°C (eutectic) | Legacy standard; exempt uses only (military, medical, aerospace, automotive) |

**Reflow Profile Impact:** SAC305 requires peak reflow temperature of 240–250°C (vs. 215–225°C for SnPb), increasing thermal stress on components and laminates. This drives demand for higher-Tg laminate grades (Tg ≥ 170°C).

#### 1.7.3 Halogen-Free Laminates

**Definition (per IEC 61249-2-21 and IPC):** Total chlorine < 900 ppm, total bromine < 900 ppm, total (Cl + Br) < 1500 ppm.

Traditional FR-4 uses **DICY (dicyandiamide) cure** with **brominated epoxy** (tetrabromobisphenol-A, TBBPA) as flame retardant. Halogen-free alternatives use:

| Flame Retardant System | Mechanism | Dk/Df Impact | Tg | Examples |
|-----------------------|-----------|-------------|-----|---------|
| Phosphorus-containing | Char formation (condensed phase) | Slightly higher Dk | 150–175°C | Isola 370HR, Shengyi S1000-2M |
| Nitrogen-containing | Gas phase dilution | Minimal impact | 150–170°C | Nan Ya NP-175F |
| Phosphorus + Nitrogen synergistic | Both mechanisms | Low Dk | 170–200°C | Panasonic Megtron 6 (R-5775K) |
| Metal hydroxide filler | Endothermic decomposition | Higher Dk (filler) | Variable | Used in IMS/MCPCB |

#### 1.7.4 Testing Methods

| Method | Analyte | Sensitivity | Standard |
|--------|---------|------------|----------|
| XRF (X-ray fluorescence) | Pb, Hg, Cd, Cr, Br | ~10 ppm screening | IEC 62321-3-1 |
| ICP-OES (Inductively Coupled Plasma Optical Emission Spectrometry) | All metals | <1 ppm (after digestion) | IEC 62321-5 |
| GC-MS (Gas Chromatography Mass Spectrometry) | PBB, PBDE, phthalates | <10 ppm | IEC 62321-6, -8 |
| IC (Ion Chromatography) | Cl⁻, Br⁻ (halogens) | <10 ppm | IEC 62321-3-2 |
| UV-Vis spectrophotometry | Cr⁶⁺ | 0.1 ppm | IEC 62321-7-1 |

> [!TIP]
> XRF is a rapid, non-destructive screening tool suitable for incoming inspection. However, positive XRF results for Cr (which measures total Cr, not Cr⁶⁺) and Br (which cannot distinguish TBBPA from non-restricted brominated compounds) require confirmatory wet-chemistry analysis (ICP-OES, diphenylcarbazide for Cr⁶⁺, GC-MS for PBB/PBDE).

---

## 2. Semiconductor Physics — From Atoms to Transistors

This section presents the foundational solid-state physics that governs every transistor in modern integrated circuits — from the quantum mechanics of electrons in crystalline solids to the engineering of advanced FinFET and gate-all-around (GAA) nanosheet architectures at the 2 nm node and beyond.

---

### 2.1 Band Theory of Solids

#### 2.1.1 Origin of Energy Bands

When individual atoms form a crystalline solid, their discrete atomic energy levels broaden into **bands** due to the overlap and interaction of electron wavefunctions across ~10²³ atoms. The Pauli exclusion principle requires that no two electrons occupy the same quantum state, splitting each energy level into as many closely-spaced states as there are atoms.

**Key Bands:**

- **Valence Band (VB):** The highest energy band that is fully (or nearly fully) occupied by electrons at 0 K. These electrons participate in bonding.
- **Conduction Band (CB):** The next higher band, empty (or nearly empty) at 0 K. Electrons in this band are free to carry current.
- **Bandgap (Eg):** The energy gap between the top of the valence band and the bottom of the conduction band. No allowed electron states exist in the bandgap (in a perfect crystal).

#### 2.1.2 Classification by Bandgap

| Material | Bandgap Eg (eV) at 300K | Type | Crystal Structure |
|----------|------------------------|------|-------------------|
| Si (Silicon) | 1.12 | Indirect | Diamond cubic |
| Ge (Germanium) | 0.67 | Indirect | Diamond cubic |
| GaAs (Gallium Arsenide) | 1.42 | **Direct** | Zincblende |
| GaN (Gallium Nitride) | 3.4 | Direct | Wurtzite |
| SiC (4H polytype) | 3.26 | Indirect | Hexagonal |
| InP (Indium Phosphide) | 1.34 | Direct | Zincblende |
| Diamond (C) | 5.47 | Indirect | Diamond cubic |
| Cu (Copper) | 0 (metal) | — | FCC |

#### 2.1.3 Direct vs. Indirect Bandgap

- **Direct bandgap:** The conduction band minimum and valence band maximum occur at the same crystal momentum (k-vector), typically at the Γ point. An electron can transition between bands by absorbing or emitting a photon **without** requiring a phonon (lattice vibration) for momentum conservation. This makes direct-bandgap materials (GaAs, GaN, InP) efficient light emitters → **LEDs, laser diodes, photodetectors**.

- **Indirect bandgap:** The conduction band minimum and valence band maximum are at different k-values. Transitions require both a photon and a phonon for simultaneous energy and momentum conservation. This makes indirect-bandgap materials (Si, Ge, SiC) poor light emitters but they are unaffected in their utility for electronic devices (transistors, diodes, solar cells).

#### 2.1.4 Fermi Level and Density of States

**Fermi-Dirac Distribution:**

The probability that an electron state at energy *E* is occupied at temperature *T*:

$$f(E) = \frac{1}{1 + \exp\left(\frac{E - E_F}{k_B T}\right)}$$

Where *E_F* is the **Fermi level** — the energy at which the occupation probability is exactly 50%. At 0 K, all states below E_F are filled, all above are empty.

- **Intrinsic semiconductor:** E_F lies near the middle of the bandgap (slightly closer to CB if electron effective mass < hole effective mass)
- **N-type doped:** E_F shifts toward the conduction band
- **P-type doped:** E_F shifts toward the valence band
- **Heavily doped (degenerate):** E_F enters the band itself (metallic behaviour)

**Density of States (DOS):**

For a 3D parabolic band:

$$g(E) = \frac{4\pi (2m^*)^{3/2}}{h^3} \sqrt{E - E_c} \quad \text{(for conduction band)}$$

Where *m** is the effective mass — a parameter that encapsulates the curvature of the E-k relationship and makes electrons in a crystal behave like free particles with a modified mass:

$$\frac{1}{m^*} = \frac{1}{\hbar^2} \frac{d^2 E}{dk^2}$$

**Effective masses for silicon:**
- Electron longitudinal: $m_l^* = 0.98\, m_0$
- Electron transverse: $m_t^* = 0.19\, m_0$
- Heavy hole: $m_{hh}^* = 0.49\, m_0$
- Light hole: $m_{lh}^* = 0.16\, m_0$

Where $m_0 = 9.109 \times 10^{-31}$ kg is the free electron mass.

---

### 2.2 Doping of Semiconductors

#### 2.2.1 Intrinsic Carrier Concentration

In pure (intrinsic) silicon at thermal equilibrium, electron-hole pairs are generated by thermal excitation across the bandgap:

$$n_i = \sqrt{N_C \cdot N_V} \cdot \exp\left(\frac{-E_g}{2k_B T}\right)$$

At 300 K for Si: $n_i = 1.5 \times 10^{10}$ cm⁻³

Where:
- $N_C$ = effective density of states in CB ≈ $2.8 \times 10^{19}$ cm⁻³ (Si, 300K)
- $N_V$ = effective density of states in VB ≈ $1.04 \times 10^{19}$ cm⁻³ (Si, 300K)

#### 2.2.2 N-Type and P-Type Doping

**N-type donors** (Group V elements in Group IV semiconductors):

| Dopant | Ionisation Energy (meV) | Common Use |
|--------|------------------------|------------|
| Phosphorus (P) | 45 | Standard n-type; ion implantation and diffusion |
| Arsenic (As) | 54 | Shallow junctions (low diffusivity in Si) |
| Antimony (Sb) | 39 | Buried layers (very low diffusivity) |

Each donor atom contributes one electron to the conduction band (at room temperature, essentially 100% ionised since E_donor << k_BT at 300K = 26 meV).

**P-type acceptors** (Group III elements):

| Dopant | Ionisation Energy (meV) | Common Use |
|--------|------------------------|------------|
| Boron (B) | 45 | Standard p-type; most common acceptor |
| Gallium (Ga) | 72 | Less common; higher ionisation energy |
| Indium (In) | 160 | Deep acceptor; used in radiation detectors |
| Aluminium (Al) | 67 | Occasionally used |

#### 2.2.3 Carrier Concentration Relationships

**Mass-action law (valid at thermal equilibrium):**

$$n \cdot p = n_i^2$$

For n-type with donor concentration $N_D >> n_i$:

$$n \approx N_D, \quad p = \frac{n_i^2}{N_D}$$

For p-type with acceptor concentration $N_A >> n_i$:

$$p \approx N_A, \quad n = \frac{n_i^2}{N_A}$$

**Example:** Silicon doped with $N_D = 10^{16}$ cm⁻³ phosphorus at 300K:
- $n = 10^{16}$ cm⁻³
- $p = (1.5 \times 10^{10})^2 / 10^{16} = 2.25 \times 10^4$ cm⁻³
- Resistivity: $\rho = 1/(q \cdot n \cdot \mu_n) = 1/(1.6 \times 10^{-19} \times 10^{16} \times 1350) \approx 0.46$ Ω·cm

#### 2.2.4 Doping Methods

**Thermal Diffusion:**

Dopant atoms are introduced at the wafer surface (from gas-phase, solid, or liquid source) and driven into the silicon bulk by thermal energy at 900–1100°C.

Fick's second law governs the diffusion profile:

$$\frac{\partial C}{\partial t} = D \frac{\partial^2 C}{\partial x^2}$$

Where *D* is the temperature-dependent diffusion coefficient: $D = D_0 \exp(-E_a/k_BT)$

**Two limiting cases:**

1. **Constant source (pre-deposition):** Surface concentration held constant; profile is a complementary error function:
   $$C(x,t) = C_s \cdot \text{erfc}\left(\frac{x}{2\sqrt{Dt}}\right)$$

2. **Limited source (drive-in):** Fixed total dose *Q*; profile is Gaussian:
   $$C(x,t) = \frac{Q}{\sqrt{\pi D t}} \cdot \exp\left(\frac{-x^2}{4Dt}\right)$$

**Ion Implantation (Modern Standard):**

Ionised dopant atoms are accelerated to high energy (1 keV – 3 MeV) and physically implanted into the wafer.

| Parameter | Typical Range | Effect |
|-----------|--------------|--------|
| Energy | 1–200 keV (low energy), up to 3 MeV (retrograde wells) | Controls peak depth: $R_p$ (projected range) |
| Dose | 10¹¹ – 10¹⁶ ions/cm² | Controls peak concentration |
| Beam current | 0.1–30 mA | Throughput |
| Tilt angle | 7° (to avoid channelling) | Prevents ion channelling along crystal axes |

**As-implanted profile:** Approximately Gaussian centred at projected range $R_p$ with straggle $\Delta R_p$.

$$C(x) = \frac{\Phi}{\sqrt{2\pi} \Delta R_p} \cdot \exp\left(\frac{-(x - R_p)^2}{2 (\Delta R_p)^2}\right)$$

Post-implant anneal (900–1050°C, 10–60 sec in RTA, or spike anneal to 1050°C) is required to:
1. Repair crystal damage (amorphisation at high dose)
2. Electrically activate dopants (place them on substitutional lattice sites)

**Equipment:** Applied Materials VIISta® and Varian® ion implanter series; Axcelis Purion® series

---

### 2.3 PN Junction

#### 2.3.1 Depletion Region Formation

When P-type and N-type regions meet, majority carriers diffuse across the junction (electrons from N to P, holes from P to N), leaving behind **fixed** ionised dopant atoms:
- N-side: positive donor ions (ND⁺)
- P-side: negative acceptor ions (NA⁻)

This **space charge region** creates a built-in electric field that opposes further diffusion, establishing equilibrium.

**Built-in potential:**

$$V_{bi} = \frac{k_B T}{q} \ln\left(\frac{N_A \cdot N_D}{n_i^2}\right)$$

For Si at 300K with $N_A = 10^{17}$ cm⁻³, $N_D = 10^{16}$ cm⁻³:

$$V_{bi} = 0.0259 \cdot \ln\left(\frac{10^{17} \times 10^{16}}{(1.5 \times 10^{10})^2}\right) = 0.0259 \times \ln(4.44 \times 10^{12}) \approx 0.754 \text{ V}$$

**Depletion width:**

$$W = \sqrt{\frac{2 \epsilon_s}{q} \left(\frac{1}{N_A} + \frac{1}{N_D}\right)(V_{bi} - V)}$$

Where $\epsilon_s = \epsilon_0 \cdot \epsilon_r$ (for Si, $\epsilon_r = 11.7$).

The depletion region extends further into the more lightly doped side — for a one-sided junction (e.g., p⁺n), nearly all the depletion is in the n-region.

#### 2.3.2 Diode I-V Characteristic

**Shockley Diode Equation:**

$$I = I_s \left[\exp\left(\frac{qV}{nk_BT}\right) - 1\right]$$

Where:
- $I_s$ = reverse saturation current (typically 10⁻¹² to 10⁻¹⁵ A for Si diodes)
- $n$ = ideality factor: 1 for pure diffusion current, 2 for recombination-dominated current, typically 1.0–1.5
- $k_BT/q$ = thermal voltage $V_T$ ≈ 25.9 mV at 300K

**Forward bias (V > 0):** Exponential increase in current (injection of minority carriers)
**Reverse bias (V < 0):** Current ≈ $-I_s$ (small reverse saturation current from minority carrier drift)

#### 2.3.3 Breakdown Mechanisms

**Avalanche Breakdown:**
- Occurs in **lightly doped** junctions with wide depletion regions
- High electric field accelerates carriers → kinetic energy exceeds $E_g$ → impact ionisation creates electron-hole pairs → multiplicative chain reaction
- Breakdown voltage increases with decreasing doping and increasing bandgap
- Positive temperature coefficient (breakdown voltage increases with T)
- Typically $V_{BR}$ > 6 V

**Zener Breakdown:**
- Occurs in **heavily doped** junctions with narrow depletion regions
- Electric field > ~10⁶ V/cm causes quantum mechanical tunnelling of electrons directly from the valence band of the P-side to the conduction band of the N-side
- Negative temperature coefficient (breakdown voltage decreases with T)
- Typically $V_{BR}$ < 5 V

**Practical application:** Zener diodes are designed to operate in breakdown for voltage regulation; specified at breakdown voltage $V_Z$ from 2.4 V to >200 V.

#### 2.3.4 Junction Capacitance

**Depletion capacitance (reverse bias):**

$$C_j = \frac{C_{j0}}{(1 - V/V_{bi})^m}$$

Where $C_{j0}$ is the zero-bias capacitance and $m$ = 1/2 for abrupt junction, 1/3 for linearly graded junction.

This voltage-dependent capacitance is exploited in **varactor diodes** for voltage-controlled oscillators (VCOs).

**Diffusion capacitance (forward bias):**

$$C_d = \frac{\tau_T}{r_d} = \frac{\tau_T \cdot I}{V_T}$$

Where $\tau_T$ is the transit time and $r_d = V_T/I$ is the small-signal resistance. Dominant in forward bias; limits high-frequency performance.

---

### 2.4 MOSFET Operation

The Metal-Oxide-Semiconductor Field-Effect Transistor (MOSFET) is the fundamental building block of all digital integrated circuits, with over 100 billion transistors per chip in modern processors (Apple M4: ~28 billion; NVIDIA GB200: ~208 billion).

#### 2.4.1 Structure and Threshold Voltage

**Enhancement-mode NMOS structure:** P-type substrate, two n⁺ diffusions (source and drain), gate oxide (SiO₂ or high-k), and gate electrode (polysilicon or metal).

**Threshold voltage** — the gate voltage required to create a conducting channel (strong inversion):

$$V_{th} = V_{FB} + 2\phi_F + \frac{\sqrt{2 \epsilon_s q N_A (2\phi_F)}}{C_{ox}}$$

Where:
- $V_{FB}$ = flatband voltage (depends on work function difference and oxide charges)
- $\phi_F = (k_BT/q) \ln(N_A/n_i)$ = Fermi potential
- $C_{ox} = \epsilon_{ox}/t_{ox}$ = oxide capacitance per unit area
- $2\phi_F$ = surface potential for strong inversion

**Typical values:** $V_{th}$ = 0.3–0.7 V for modern CMOS (trend toward lower $V_{th}$ for lower supply voltage operation; multi-$V_{th}$ libraries: LVT, SVT, HVT for power optimisation).

#### 2.4.2 Regions of Operation

**Cutoff ($V_{GS} < V_{th}$):**
$$I_D = 0 \quad \text{(ideally; subthreshold leakage exists)}$$

**Linear / Triode ($V_{GS} > V_{th}$, $V_{DS} < V_{GS} - V_{th}$):**
$$I_D = \mu_n C_{ox} \frac{W}{L} \left[(V_{GS} - V_{th}) V_{DS} - \frac{V_{DS}^2}{2}\right]$$

Acts as a voltage-controlled resistor for small $V_{DS}$.

**Saturation ($V_{GS} > V_{th}$, $V_{DS} \geq V_{GS} - V_{th}$):**
$$I_D = \frac{\mu_n C_{ox}}{2} \frac{W}{L} (V_{GS} - V_{th})^2 (1 + \lambda V_{DS})$$

Where:
- $\mu_n$ = electron mobility (~400–500 cm²/V·s for modern strained-Si NMOS)
- $W/L$ = channel width-to-length ratio (geometry parameter)
- $\lambda$ = channel-length modulation parameter (1/V_A; typically 0.01–0.1 V⁻¹)

**Transconductance:**

$$g_m = \frac{\partial I_D}{\partial V_{GS}} = \mu_n C_{ox} \frac{W}{L} (V_{GS} - V_{th}) = \sqrt{2 \mu_n C_{ox} \frac{W}{L} I_D}$$

#### 2.4.3 Short-Channel Effects

As MOSFET gate length has scaled from micrometres (1970s) to nanometres (2020s), several parasitic effects degrade ideal behaviour:

**1. Drain-Induced Barrier Lowering (DIBL):**
- The drain depletion region extends toward the source, reducing the source-channel barrier
- Effect: $V_{th}$ decreases with increasing $V_{DS}$
- DIBL coefficient: $\Delta V_{th} / \Delta V_{DS}$ — typically 50–100 mV/V for planar 28nm; <20 mV/V for FinFETs

**2. Velocity Saturation:**
- At high lateral electric fields (>10⁴ V/cm in Si), carrier drift velocity saturates at $v_{sat} \approx 10^7$ cm/s
- The square-law I-V becomes linear: $I_{D,sat} = W \cdot C_{ox} \cdot v_{sat} \cdot (V_{GS} - V_{th})$ instead of quadratic
- Dominant effect in all modern (<100 nm) transistors

**3. Hot Carrier Injection (HCI):**
- High-energy ("hot") carriers near the drain gain sufficient energy to surmount the Si/SiO₂ barrier (~3.1 eV for electrons) and become trapped in the gate oxide
- Causes $V_{th}$ shift, $g_m$ degradation over time (reliability concern)
- Mitigated by: LDD (Lightly Doped Drain) structures, lower supply voltage

**4. Gate-Induced Drain Leakage (GIDL):**
- Band-to-band tunnelling (BTBT) at the gate-drain overlap region when gate voltage is low (or negative) and drain is high
- Major leakage mechanism in modern low-power transistors
- Exacerbated by thin gate oxides and high drain fields

**5. Subthreshold Leakage:**
- Current that flows when $V_{GS} < V_{th}$ — diffusion current (not drift) controlled
- Subthreshold swing: $SS = \frac{dV_{GS}}{d(\log_{10} I_D)} = \frac{k_BT}{q} \cdot \ln(10) \cdot (1 + C_d/C_{ox})$
- Fundamental limit: 60 mV/decade at 300K (Boltzmann tyranny)
- Modern FinFETs achieve 63–68 mV/decade; planar devices 80–100 mV/decade

---

### 2.5 FinFET → GAA Nanosheet Transistors

#### 2.5.1 Scaling Challenges — Why Planar Ended

At the 22 nm node (~2012), planar MOSFET gate control over the channel became insufficient:
- Gate only controls the top surface of the channel
- Short-channel effects (DIBL, subthreshold leakage) became unmanageable
- $V_{th}$ variation (random dopant fluctuation) dominated device matching

**Solution:** Wrap the gate around multiple sides of the channel to improve electrostatic control.

#### 2.5.2 FinFET Architecture

Introduced by Intel at 22 nm (2012), adopted industry-wide at 16/14 nm.

**Key Features:**
- Channel is a vertical **fin** of silicon (thin body), standing perpendicular to the substrate
- Gate wraps on **3 sides** of the fin (top + two sidewalls)
- Effective channel width per fin = 2 × fin height + fin width
- **Undoped** or lightly-doped fin → eliminates random dopant fluctuation

**Typical FinFET Parameters (5 nm node, ~2020):**

| Parameter | Value |
|-----------|-------|
| Fin pitch | 25–30 nm |
| Fin width | 5–7 nm |
| Fin height | 45–55 nm |
| Gate length | 12–16 nm (physical) |
| Gate pitch | 48–54 nm |
| Gate dielectric | HfO₂ (high-k) + SiO₂ interfacial layer |
| Gate metal | TiN/TaN work-function metal |
| EOT | 0.7–0.9 nm |
| Supply voltage (VDD) | 0.7–0.75 V |
| DIBL | <25 mV/V |
| Subthreshold swing | 63–68 mV/dec |

**Limitations of FinFET at sub-3 nm:**
- Fin width must be <5 nm for adequate gate control → quantisation effects, mobility degradation, fabrication variability
- Discrete fin count means W/L quantised — limited analogue design flexibility
- Drive current per fin decreasing as fins get thinner

#### 2.5.3 Gate-All-Around (GAA) Nanosheet Transistors

GAA wraps the gate on **all 4 sides** of the channel, using stacked horizontal nanosheets (or nanowires) of silicon.

**Fabrication Concept:**
1. Epitaxially grow alternating layers of Si and SiGe on the substrate (superlattice)
2. Pattern fins from the superlattice
3. Selectively etch away the SiGe layers (using HCl vapour or wet etch), releasing the Si sheets
4. Wrap high-k + metal gate around each released Si nanosheet

**Key Advantages over FinFET:**
- Full 360° gate wrap → superior electrostatic control
- Nanosheet width is adjustable (not fixed like fin height) → variable drive current without changing number of devices
- Better subthreshold swing (near-ideal 60–62 mV/dec)
- Lower DIBL (<10 mV/V achievable)
- Enables continued scaling below 3 nm

**Industry Adoption:**

| Company | Technology | Node | Transistor | Status (2025) |
|---------|-----------|------|------------|---------------|
| Samsung | SF3 (3GAE) | 3 nm | GAA MBCFET™ (Multi-Bridge Channel FET) | Production (2022) |
| Samsung | SF2 | 2 nm | GAA nanosheet (4-stack) | Production planned 2025 |
| TSMC | N3 | 3 nm | FinFET (FinFlex™) | Production (2022) |
| TSMC | N2 | 2 nm | GAA nanosheet | Risk production 2025, HVM 2026 |
| Intel | Intel 20A | ~2 nm equiv. | RibbonFET (GAA) + PowerVia (backside power) | Planned 2025 |
| Intel | Intel 18A | ~1.8 nm equiv. | RibbonFET + PowerVia | Planned 2025 |

**Intel RibbonFET:** Intel's implementation of GAA using 4 stacked nanoribbons, combined with **PowerVia** — backside power delivery network that removes power rails from the front-side metal stack, freeing routing resources and reducing IR drop.

**Typical GAA Nanosheet Parameters (TSMC N2, 2025–2026):**

| Parameter | Approximate Value |
|-----------|------------------|
| Nanosheet width | 25–50 nm (adjustable) |
| Nanosheet thickness | 5–7 nm |
| Number of stacked sheets | 3–4 |
| Gate length | 12–14 nm |
| Gate pitch | 44–48 nm |
| Contacted poly pitch (CPP) | 48 nm |
| Metal pitch (M1) | 22–24 nm |
| VDD | 0.65–0.70 V |
| Drive current (NMOS) | ~2.1 mA/μm |

#### 2.5.4 Beyond GAA — CFET and 2D Materials

**CFET (Complementary FET):** Stacks NMOS and PMOS transistors **vertically** on top of each other, potentially doubling logic density. Each transistor uses GAA nanosheets. Under research at imec; potential production at 1 nm and beyond (>2028).

**2D Channel Materials:** Monolayer MoS₂, WS₂ (TMDs — transition metal dichalcogenides) with atomic-scale thickness (~0.7 nm) offer ultimate channel thickness scaling. Gate control is maximised, but contact resistance and integration challenges remain.

---

### 2.6 Quantum Tunnelling and Gate Dielectrics

#### 2.6.1 Gate Oxide Scaling Crisis

As SiO₂ gate oxide thickness dropped below ~2 nm (at the 90 nm node, circa 2004), direct quantum mechanical tunnelling of electrons through the oxide became a dominant source of gate leakage current.

**Direct Tunnelling (thin barrier):**

$$J_{DT} \propto \exp\left(-\frac{4\pi t_{ox}}{h} \sqrt{2m^* q \phi_B}\right)$$

Where $t_{ox}$ is the oxide thickness, $m^*$ is the effective mass in the oxide, and $\phi_B$ is the barrier height (~3.1 eV for Si/SiO₂ interface for electrons). At $t_{ox}$ = 1.2 nm, gate leakage reaches ~10² A/cm² — unacceptable for mobile applications.

**Fowler-Nordheim Tunnelling (thick barrier, high field):**

$$J_{FN} = \frac{q^3 E_{ox}^2}{16\pi^2 \hbar \phi_B} \exp\left(-\frac{4(2m^*)^{1/2} \phi_B^{3/2}}{3q\hbar E_{ox}}\right)$$

This dominates when $E_{ox}$ > ~6 MV/cm and oxide thickness is >4 nm (e.g., in flash memory programming).

#### 2.6.2 High-k Dielectrics — The Solution

**Key insight:** The gate capacitance must be maintained or increased (for gate control), but the physical thickness must increase (to block tunnelling). This is achieved by using a dielectric with a higher dielectric constant (κ) than SiO₂ (κ = 3.9).

**Equivalent Oxide Thickness (EOT):**

$$\text{EOT} = t_{\text{high-k}} \times \frac{\kappa_{\text{SiO}_2}}{\kappa_{\text{high-k}}} = t_{\text{high-k}} \times \frac{3.9}{\kappa_{\text{high-k}}}$$

**Example:** 2 nm of HfO₂ (κ ≈ 25) gives EOT = 2 × 3.9/25 = 0.31 nm — providing the same gate capacitance as 0.31 nm of SiO₂ while being physically 2 nm thick (6× less tunnelling).

**High-k Material Comparison:**

| Material | κ value | Bandgap (eV) | Band Offset to Si (eV) | Status |
|----------|---------|-------------|----------------------|--------|
| SiO₂ | 3.9 | 9.0 | 3.1 (CB), 4.8 (VB) | Legacy (>65nm) |
| Si₃N₄ | 7.5 | 5.3 | 2.1 | Flash memory (ONO stack) |
| Al₂O₃ | 9.0 | 8.8 | 2.8 | DRAM capacitor |
| HfO₂ | ~25 | 5.8 | 1.5 | **Industry standard** since 45nm |
| ZrO₂ | ~25 | 5.8 | 1.4 | Used in DRAM |
| La₂O₃ | ~30 | 6.0 | 2.3 | Threshold voltage tuning layer |
| TiO₂ | ~80 | 3.5 | 0.0 | Too leaky (low bandgap) |

**High-k / Metal Gate (HKMG) Stack (modern):**
1. Chemical oxide SiO₂ (~0.3–0.5 nm) — interface quality
2. HfO₂ (~1.5–2.0 nm) — high-k dielectric
3. TiN or TaN (~2–5 nm) — work-function metal (adjustable via thickness, La/Al capping for NMOS/PMOS)
4. W or Co fill — low-resistance gate fill

**GIDL (Gate-Induced Drain Leakage):** High-k dielectrics exacerbate GIDL because the higher physical thickness creates a weaker gate-drain field at the overlap, but the high-k material's interface traps and lower bandgap can increase band-to-band tunnelling. GIDL is a significant power dissipation concern in modern DRAM and SRAM.

---

### 2.7 Wide-Bandgap Semiconductors

Wide-bandgap (WBG) semiconductors — primarily GaN (3.4 eV) and SiC (3.26 eV) — are enabling a revolution in power electronics, RF communications, and electric vehicles.

#### 2.7.1 GaN — High Electron Mobility Transistor (HEMT)

**AlGaN/GaN Heterojunction and 2DEG:**

When a thin layer of AlGaN (Al₀.₂₅Ga₀.₇₅N, bandgap ~4.0 eV) is grown on GaN:

1. **Spontaneous polarisation:** Both AlGaN and GaN are wurtzite crystals with inherent ionic polarisation along the c-axis, but with different magnitudes
2. **Piezoelectric polarisation:** The AlGaN layer is strained (lattice mismatch ~1%), creating additional polarisation
3. The net polarisation discontinuity at the interface creates a **sheet charge** of positive polarisation charge
4. Electrons from surface donor states accumulate at the interface to screen this charge, forming a **Two-Dimensional Electron Gas (2DEG)** — a thin (~5 nm) sheet of electrons with extraordinary carrier density (~10¹³ cm⁻²) and mobility (~2000 cm²/V·s)

**Key point:** The 2DEG exists **without any intentional doping** — it is induced purely by polarisation effects. This eliminates ionised impurity scattering, maintaining high mobility.

**GaN HEMT Device Parameters:**

| Parameter | Typical Value | Comparison (Si MOSFET) |
|-----------|--------------|----------------------|
| Breakdown field | ~3.3 MV/cm | ~0.3 MV/cm (10×) |
| Electron mobility (2DEG) | 1500–2000 cm²/V·s | 1350 cm²/V·s |
| Electron saturation velocity | 2.5 × 10⁷ cm/s | 10⁷ cm/s (2.5×) |
| Thermal conductivity | 1.3 W/cm·K | 1.5 W/cm·K |
| Bandgap | 3.4 eV | 1.12 eV |
| Johnson's FOM (f_T × V_BR) | 60× Si | 1× (reference) |
| Baliga's FOM (ε·μ·E_c³) | ~900× Si | 1× (reference) |

**Applications:**
- **Fast chargers (GaN on Si):** 65–300 W USB-C chargers (Anker, Apple, Belkin) — 50% smaller than Si equivalents
- **Data centre power supplies:** 48V-to-1V conversion at >95% efficiency
- **RF/5G base stations:** GaN-on-SiC HEMTs for 3.5 GHz and mmWave (28/39 GHz) power amplifiers — 10–50 W per device
- **EV on-board chargers and DC-DC converters:** 800V GaN systems

**Key Manufacturers:** GaN Systems (now part of Infineon), Navitas Semiconductor, EPC (Efficient Power Conversion), Texas Instruments, Transphorm (now Renesas)

#### 2.7.2 SiC — Power Electronics for EV and Industrial

**4H-SiC Material Properties:**

| Parameter | 4H-SiC | Si | Advantage Factor |
|-----------|--------|-----|-----------------|
| Bandgap | 3.26 eV | 1.12 eV | 2.9× |
| Breakdown field | 2.2–3.0 MV/cm | 0.3 MV/cm | 8–10× |
| Thermal conductivity | 3.7 W/cm·K | 1.5 W/cm·K | 2.5× |
| Saturated electron velocity | 2.0 × 10⁷ cm/s | 1.0 × 10⁷ cm/s | 2× |
| Maximum operating temperature | 500–600°C (theoretical) | 150–200°C | 3× |

**SiC Device Types:**

1. **SiC Schottky Barrier Diodes (SBDs):** Zero reverse recovery charge (Q_rr → 0), enabling switching frequencies >100 kHz at >600 V; reduced switching losses by 60–80% vs Si PiN diodes.

2. **SiC MOSFETs:** 650–3300 V ratings; R_DS(on) 5–20× lower than Si IGBTs at equivalent voltage; switching losses 50–80% lower. On-resistance has a positive temperature coefficient → inherently easy to parallel.

**SiC in Electric Vehicles:**

Tesla was the first to adopt SiC MOSFETs (STMicroelectronics) in the Model 3 main inverter (2018):
- 24 SiC MOSFET dies in a three-phase inverter module
- Enabled ~5% improvement in driving range (lower inverter losses)
- 800 V bus architecture (Porsche Taycan, Hyundai Ioniq 5/6, Lucid Air, Kia EV6) increasingly uses SiC for traction inverters

**SiC Wafer Challenge:**
- SiC substrates are expensive: 150 mm wafer ~$800–$1,500 (vs. ~$100 for 200 mm Si)
- Transition to 200 mm SiC wafers underway (Wolfspeed's John Palmour fab, Mohawk Valley, NY — operational 2024)
- Crystal growth is slow: Physical Vapour Transport (PVT) at 2000–2300°C; boule growth rate ~0.3 mm/hr; micropipe defect density <0.1 cm⁻²

**Key Manufacturers:** Wolfspeed (formerly Cree), STMicroelectronics, Infineon (acquired SiC tech), onsemi, ROHM, Bosch (2024 entry)

**Market Growth:** Power SiC device market projected from ~$4 billion (2024) to ~$15 billion (2030), driven by EV adoption (CAGR ~25%).

---

## 3. Materials Science — Substrates, Metals & Dielectrics

The performance, reliability, and manufacturability of PCBs and semiconductor packages are fundamentally determined by the materials selected — from the glass-reinforced laminate core to the copper metallisation and the dielectric layers of build-up substrates.

---

### 3.1 FR-4 Laminate

FR-4 (Flame Retardant, Type 4) is the most widely used substrate material in the global PCB industry, accounting for >80% of all rigid PCBs by area.

#### 3.1.1 Composition and Structure

FR-4 is a composite material consisting of:

1. **Reinforcement:** Woven E-glass fabric
   - E-glass composition: SiO₂ (52–56%), Al₂O₃ (12–16%), CaO (16–25%), B₂O₃ (5–10%), MgO (0–5%)
   - Fibre diameter: 5–9 μm
   - Weave styles: 106, 1067, 1080, 2116, 7628 (numbered per IPC-EG-140)
   - 1080 style: 60×47 yarns/inch, thickness ~0.065 mm, commonly used in thin multilayers
   - 7628 style: 44×32 yarns/inch, thickness ~0.18 mm, used in thick laminates

2. **Resin Matrix:** Epoxy resin system
   - **Difunctional epoxy:** DGEBA (diglycidyl ether of bisphenol-A) — standard, lower Tg
   - **Tetrafunctional/multifunctional epoxy:** Higher cross-link density → higher Tg
   - **Curing agent:** Dicyandiamide (DICY) — standard cure; phenolic/novolac — for high-Tg
   - **Flame retardant:** TBBPA (tetrabromobisphenol-A) for standard FR-4; phosphorus/nitrogen compounds for halogen-free grades

3. **Copper foil:** Bonded to one or both sides during lamination (0.5 oz to 3 oz standard)

#### 3.1.2 Key Properties

| Property | Standard FR-4 | Mid-Tg FR-4 | High-Tg FR-4 | High-Performance | Test Method |
|----------|--------------|-------------|-------------|-----------------|-------------|
| Glass Transition Tg (°C) | 130–140 | 150–160 | 170–180 | 180–210 | IPC-TM-650 2.4.25 (DSC/TMA) |
| Decomposition Td (°C, 5% wt loss) | >300 | >320 | >340 | >350 | TGA |
| CTE x,y (ppm/°C, below Tg) | 14–17 | 13–16 | 12–16 | 10–14 | TMA |
| CTE z (ppm/°C, below Tg) | 45–65 | 40–55 | 35–50 | 25–40 | TMA |
| Dk (at 1 GHz) | 4.2–4.7 | 4.0–4.5 | 4.0–4.5 | 3.5–4.2 | IPC-TM-650 2.5.5.9 |
| Df (at 1 GHz) | 0.018–0.025 | 0.015–0.022 | 0.013–0.020 | 0.008–0.015 | IPC-TM-650 2.5.5.9 |
| T260 (min) | >10 | >30 | >30 | >60 | IPC-TM-650 2.4.24.1 |
| T288 (min) | >5 | >15 | >15 | >30 | IPC-TM-650 2.4.24.1 |
| Peel Strength (lb/in) | 6–9 | 6–9 | 6–9 | 5–8 | IPC-TM-650 2.4.8 |
| Water Absorption (%) | 0.10–0.20 | 0.08–0.15 | 0.08–0.15 | 0.05–0.10 | IPC-TM-650 2.6.2.1 |
| CTI (Volts) | ≥175 (PLC 2) | ≥175 | ≥175 | ≥175 | IEC 60112 |
| Flammability | V-0 (UL-94) | V-0 | V-0 | V-0 | UL-94 |

**IPC-4101 Specification:** Defines slash sheets (e.g., /126 for standard FR-4, /129 for high-Tg, /130 for mid-Tg lead-free) that specify minimum requirements for each property.

#### 3.1.3 Manufacturers and Trade Names

| Manufacturer | Country | Key Products | Notes |
|-------------|---------|-------------|-------|
| Isola Group | USA/Germany | 370HR (Tg 180°C), IS680 (low-loss), Astra MT77 | High-performance and RF grades |
| Shengyi Technology | China | S1000-2M (Tg 175°C), S1000H (high-Tg HF), SY1141 | Largest global laminate producer |
| Nan Ya Plastics | Taiwan | NP-170F, NP-175F (halogen-free) | Part of Formosa Plastics Group |
| EMC (Elite Material Co.) | Taiwan | EM-370(D), EM-827, EM-891 | High-speed and HDI grades |
| Panasonic (MEGTRON) | Japan | Megtron 4 (Df 0.005), Megtron 6 (Df 0.004), Megtron 7 (Df 0.002) | Ultra-low loss for 25/56 Gbps |
| AGC (ex-Hitachi Chemical) | Japan | MCL-E-679F, MCL-HS200 | Server and networking grades |

> [!NOTE]
> The choice of FR-4 grade has direct impact on signal integrity: moving from standard FR-4 (Df 0.020) to Megtron 6 (Df 0.004) reduces insertion loss by ~80% at 10 GHz, which is the difference between functioning and non-functioning at 25+ Gbps data rates.

#### 3.1.4 Cost Comparison

| Grade | Relative Cost (vs standard FR-4) | Application |
|-------|--------------------------------|-------------|
| Standard FR-4 (Tg 135°C) | 1.0× | Consumer electronics, single-sided, LED |
| Mid-Tg FR-4 (Tg 150°C) | 1.1–1.3× | Automotive, industrial |
| High-Tg FR-4 (Tg 170°C+) | 1.3–1.6× | Lead-free assembly, servers |
| Low-loss / very low-loss | 2.0–4.0× | High-speed digital, networking |
| Ultra-low-loss (Megtron 6/7) | 4.0–8.0× | 56/112 Gbps, data centre switches |
| Rogers RO4003C | 8–12× | RF, microwave, radar |

---

### 3.2 Rogers High-Frequency Laminates

For RF, microwave, and millimetre-wave applications (above ~1 GHz), standard FR-4's high loss tangent (Df 0.018–0.025) causes unacceptable signal attenuation. Rogers Corporation laminates are the industry standard for these applications.

#### 3.2.1 Product Comparison

| Property | RO4003C™ | RO4350B™ | RT/duroid 5880 | RT/duroid 6002 | TMM® 10i |
|----------|----------|----------|---------------|---------------|---------|
| Dielectric constant Dk (10 GHz) | 3.38 ±0.05 | 3.48 ±0.05 | 2.20 ±0.02 | 2.94 ±0.04 | 9.80 ±0.25 |
| Dissipation factor Df (10 GHz) | 0.0027 | 0.0037 | 0.0009 | 0.0012 | 0.0020 |
| CTE x,y (ppm/°C) | 11, 14 | 10, 12 | 31, 48 | 16 | 18 |
| CTE z (ppm/°C) | 46 | 32 | 237 | 24 | 21 |
| Tg (°C) | >280 | >280 | — (PTFE, no Tg) | — (PTFE) | >400 (thermoset) |
| Thermal conductivity (W/mK) | 0.71 | 0.69 | 0.20 | 0.60 | 0.76 |
| Moisture absorption (%) | 0.06 | 0.06 | 0.02 | 0.02 | 0.20 |
| Resin system | Hydrocarbon/ceramic | Hydrocarbon/ceramic/glass | PTFE/glass microfibre | PTFE/ceramic | Thermoset ceramic |

**RO4003C and RO4350B** are thermoset ceramic-filled hydrocarbon laminates compatible with standard FR-4 fabrication processes (no special processing required — unlike PTFE materials). This dramatically reduces manufacturing complexity and cost.

**RT/duroid 5880** is a PTFE (Teflon)/glass microfibre laminate offering the lowest Dk and Df, making it ideal for millimetre-wave applications (77 GHz automotive radar, satellite antennas). However, PTFE processing is challenging:
- Requires sodium-naphthenate or plasma surface treatment for copper adhesion
- Cannot be drilled conventionally (smears; requires specialised bits or laser drilling)
- Lamination requires specialised press cycles (>350°C)

#### 3.2.2 Processing Considerations

| Consideration | FR-4 Process Compatible (RO4000 series) | PTFE (RT/duroid) |
|--------------|----------------------------------------|-----------------|
| Drilling | Standard CNC, entry/exit materials | Specialised (controlled feed rate; no smear) |
| Plating | Standard PTH process | Requires plasma etch or Na-naphthenate for adhesion |
| Etching | Standard CuCl₂ or FeCl₃ | Same |
| Lamination | 175–190°C, standard press | 350–400°C, extended cycle |
| Solder mask | Standard LPI | Limited adhesion; specialised mask or coverlay |
| Cost (18×24" panel) | $40–$80 (RO4350B) | $100–$400 (RT/duroid 5880) |

---

### 3.3 Copper Foil Types

#### 3.3.1 Electrodeposited (ED) vs. Rolled Annealed (RA)

| Property | Electrodeposited (ED) | Rolled Annealed (RA) |
|----------|---------------------|---------------------|
| Manufacturing | Electrolytic plating on rotating Ti drum | Mechanical rolling + annealing |
| Grain structure | Columnar (perpendicular to foil surface) | Elongated (parallel to rolling direction) |
| Surface roughness (drum side) | Higher (3–12 μm Rz depending on grade) | Lower (1–3 μm Rz) |
| Peel strength to laminate | Higher (mechanical interlocking) | Lower (requires surface treatment) |
| Ductility | Moderate | High (excellent flex fatigue) |
| Application | Rigid PCBs (>95% of market) | Flexible PCBs, high-frequency |
| Cost | Lower | 2–3× higher |

#### 3.3.2 Surface Roughness Profiles

Copper surface roughness directly impacts high-frequency performance through the **skin effect** and **conductor loss**:

**Skin depth:**

$$\delta = \sqrt{\frac{2\rho}{\omega\mu}} = \sqrt{\frac{\rho}{\pi f \mu_0}}$$

Where:
- $\rho$ = copper resistivity = $1.68 \times 10^{-8}$ Ω·m
- $f$ = frequency
- $\mu_0$ = permeability of free space = $4\pi \times 10^{-7}$ H/m

| Frequency | Skin Depth (μm) |
|-----------|-----------------|
| 1 MHz | 66 |
| 100 MHz | 6.6 |
| 1 GHz | 2.1 |
| 5 GHz | 0.93 |
| 10 GHz | 0.66 |
| 28 GHz | 0.40 |
| 77 GHz | 0.24 |

**Impact:** At 10 GHz, the skin depth is only 0.66 μm. If the copper surface roughness (Rz) is comparable to or larger than the skin depth, current must follow the tortuous surface profile, increasing effective path length and resistance. This increases insertion loss (conductor loss component).

**Roughness Grades:**

| Grade | Rz (μm) | Application | Trade Names |
|-------|---------|-------------|-------------|
| Standard (STD) | 6–12 | <1 GHz applications | — |
| Low-Profile (LP) | 4–7 | <5 GHz | — |
| Very Low-Profile (VLP) | 2–4 | 5–15 GHz | Mitsui Micro-Thin®, Circuit Foil TWS |
| Hyper Very Low-Profile (HVLP) | <2 | >15 GHz | Furukawa BHFX, Circuit Foil BHF |
| Ultra-Low-Profile | <1.5 | >25 GHz, mmWave | Mitsui MLS™, JX Nippon SP-TF |

> [!WARNING]
> Reducing surface roughness improves high-frequency performance but decreases peel strength (adhesion) to the laminate. This is the fundamental trade-off in copper foil selection. Modern solutions use chemical coupling treatments (silane or oxide-alternative treatments like Atotech BondFilm® or MacDermid Enthone MultiBond®) that provide adequate adhesion without roughness.

#### 3.3.3 Copper Weight and Thickness

| Designation | Thickness (μm) | Weight (oz/ft²) | Weight (g/m²) | Common Use |
|------------|----------------|-----------------|---------------|-----------|
| ¼ oz | 8.75 | 0.25 | 76 | HDI inner layers |
| ⅓ oz | 12 | 0.33 | 107 | mSAP seed layer |
| ½ oz | 17.5 | 0.5 | 152 | Standard inner layer |
| 1 oz | 35 | 1.0 | 305 | Standard outer layer |
| 2 oz | 70 | 2.0 | 610 | Power, high current |
| 3 oz | 105 | 3.0 | 915 | Heavy copper, busbars |
| 6–20 oz | 210–700 | 6–20 | — | Extreme current (power electronics) |

---

### 3.4 Prepreg Chemistry

**Prepreg** (pre-impregnated) is the bonding material used in multilayer PCB lamination — partially cured (B-stage) epoxy resin impregnated into glass fabric.

#### 3.4.1 Cure States

| Stage | State | Description | Characteristic |
|-------|-------|-------------|----------------|
| A-stage | Liquid | Uncured resin — liquid form as supplied | Fully soluble in solvents |
| **B-stage** | Semi-cured | Partially polymerised; solid but softens with heat; still reactive | The prepreg state |
| C-stage | Fully cured | Fully cross-linked; thermoset; does not soften | The laminated state |

#### 3.4.2 Key Parameters

| Parameter | Range | Impact |
|-----------|-------|--------|
| Resin Content (RC%) | 50–65% (by weight) | Higher RC = more resin flow; fill gaps better; higher Dk |
| Resin Flow | 15–35% (by area, per IPC-TM-650 2.3.17) | Must be sufficient to fill etch channels without resin starvation |
| Gel Time | 100–200 sec (at 171°C, per IPC-TM-650 2.3.18) | Time before resin gels; longer = more flow time |
| Volatile Content | <0.5% | Prevents delamination (blistering) |
| Glass Style | 106, 1080, 2116, 7628 | Determines thickness, Dk uniformity, and mechanical strength |

#### 3.4.3 Lamination Parameters

| Parameter | Typical Value | Notes |
|-----------|--------------|-------|
| Pressure | 250–450 psi (17–31 bar) | Higher for thicker boards; even distribution critical |
| Temperature | 175–190°C (peak) | Based on resin system Tg + cure kinetics |
| Ramp rate | 2–4°C/min | Controlled to prevent resin outflow before gelation |
| Dwell time at peak | 60–120 min | Ensures complete C-stage cure |
| Cool-down rate | 2–3°C/min (under pressure) | Prevents warpage from differential CTE |
| Vacuum | <25 mmHg during heat-up | Removes trapped air and volatiles |

**Equipment:** Hydraulic multilayer presses (Bürkle, Cedal, Lauffer) — hot press with water or oil heated platens; typical daylight opening for 24 × 30" panels. Books of 1–4 panels per opening, separated by stainless steel separator plates (0.8–1.5 mm thick, flatness <50 μm/m).

**Minimum Bond Ply Requirements:**
- Between two copper layers: minimum 1 ply of prepreg
- For standard inner layers with 1 oz Cu (35 μm etch channels): at least 2 plies of 1080 or 1 ply of 2116 to fill etch channels and provide adequate dielectric spacing
- IPC-6012 minimum dielectric spacing after lamination: 3.5 mil (89 μm) for Class 2, 3.0 mil (76 μm) for Class 3

---

### 3.5 Thermal Management Materials

#### 3.5.1 Thermal Vias

Thermal vias are copper-plated through-holes specifically designed to conduct heat vertically through the PCB:

| Parameter | Standard Thermal Via | Copper-Filled Via | Coin-Embedded |
|-----------|---------------------|-------------------|---------------|
| Diameter | 0.3 mm (12 mil) | 0.15–0.30 mm | N/A (Cu slug) |
| Pitch | 1.0–1.27 mm | 0.8–1.0 mm | — |
| Plating thickness | 25 μm | Fully filled (Cu or epoxy+Cu cap) | Solid copper |
| Thermal conductivity (single via) | ~2–3 W/mK (effective) | ~10–15 W/mK | ~390 W/mK (bulk Cu) |
| Array thermal resistance | 10–20 °C·cm²/W | 3–8 °C·cm²/W | <1 °C·cm²/W |
| Cost impact | Minimal | +15–30% | +50–200% |

**Design Rule:** For LED and power device thermal management, a common rule is 6–12 thermal vias per thermal pad, arranged in a grid with 1.0–1.27 mm pitch, staggered if necessary to avoid weakening the substrate.

#### 3.5.2 Insulated Metal Substrates (IMS / MCPCB)

IMS (also called Metal Core PCB — MCPCB) consists of:

1. **Metal base:** Aluminium alloy (5052-H32 or 6061-T6, 0.5–3.0 mm thick) or copper (for high-performance)
2. **Dielectric layer:** Thermally conductive, electrically insulating epoxy or ceramic-filled polymer (75–200 μm thick)
3. **Copper circuit layer:** Standard ED copper (35–105 μm)

| Parameter | Standard IMS | High-Performance IMS | Ceramic Substrate (DBC) |
|-----------|-------------|---------------------|----------------------|
| Dielectric thickness | 75–200 μm | 50–100 μm | — (Al₂O₃ or AlN, 0.25–1 mm) |
| Thermal conductivity of dielectric | 1–3 W/mK | 3–8 W/mK | 24–170 W/mK (AlN) |
| Breakdown voltage | >3 kV | >3 kV | >5 kV |
| Max operating temperature | 130–150°C | 150–200°C | >300°C |
| Cost | 2–5× FR-4 | 5–15× FR-4 | 20–100× FR-4 |

**Manufacturers:** Bergquist (Henkel), Laird Thermal Systems, Ventec VT-4B series, Totking

**Applications:** High-power LEDs (>3W per device), automotive headlamps, motor drivers, power modules, EV on-board chargers.

---

### 3.6 Low-CTE Materials

CTE (Coefficient of Thermal Expansion) mismatch between the PCB substrate and components (silicon die: CTE 2.6 ppm/°C, ceramic package: 6–7 ppm/°C, BGA solder balls: SnAgCu ~21 ppm/°C) is a primary driver of solder joint fatigue failure.

#### 3.6.1 Material Comparison

| Material | CTE x,y (ppm/°C) | Tg (°C) | Dk (1 GHz) | Key Feature |
|----------|-------------------|---------|-----------|-------------|
| Standard FR-4 | 14–17 | 130–140 | 4.5 | Low cost |
| High-Tg FR-4 | 12–16 | 170–180 | 4.3 | Lead-free compatible |
| Polyimide | 12–16 | 250+ | 3.4 | Extreme temperature resistance |
| BT Resin (Bismaleimide Triazine) | 12–15 | 185–220 | 3.7–4.0 | IC substrate standard |
| Cyanate Ester | 10–14 | 250–290 | 3.0–3.5 | Aerospace, low-moisture |
| PTFE composite | 10–15 | — | 2.2–3.0 | RF; high CTE z |
| CEM-3 (glass mat/epoxy) | 16–18 | 130 | 4.5 | Low-cost alternative to FR-4 |

**BT Resin (Mitsubishi Gas Chemical):**
- Standard substrate for BGA IC packages (especially wire-bond PBGA)
- Higher Tg (185–220°C) enables multiple reflow cycles without degradation
- Lower moisture absorption (0.1–0.2%) than FR-4 → fewer popcorn failures in packages
- Available as BT/glass laminate (similar processing to FR-4)

**CTE z-axis concern:** While x-y CTE is 12–17 ppm/°C (constrained by glass fabric), z-axis CTE is 40–65 ppm/°C below Tg and can reach 200–350 ppm/°C above Tg. This is the primary stress on plated through-hole barrel copper during thermal cycling → PTH fatigue failure is the dominant reliability failure mode in multilayer PCBs.

---

### 3.7 Advanced Substrates — ABF (Ajinomoto Build-up Film)

#### 3.7.1 Overview

ABF is the dominant build-up dielectric material for high-density IC packaging substrates (flip-chip BGA packages for CPUs, GPUs, networking ASICs, and AI accelerators).

**Manufacturer:** Ajinomoto Fine-Techno (a subsidiary of Ajinomoto Group, Japan) — holds ~90% market share for IC substrate build-up films.

**What it is:** ABF is a thin-film (~15–45 μm per layer), unreinforced (no glass fabric) epoxy-based dielectric applied by vacuum lamination. After curing, it forms a smooth, uniform dielectric layer that enables laser-drilled microvias and fine-line copper patterning.

#### 3.7.2 Properties

| Property | ABF GX-T31 | ABF GZ41 | ABF GX-92 (latest gen) | FR-4 (reference) |
|----------|-----------|---------|----------------------|------------------|
| Dk (5.8 GHz) | 3.2 | 3.0 | 2.8 | 4.5 |
| Df (5.8 GHz) | 0.008 | 0.005 | 0.003 | 0.020 |
| CTE (below Tg) | 35–45 ppm/°C | 30–40 | 25–35 | 14–17 |
| Tg | 195–210°C | 200–215°C | >220°C | 130–180°C |
| Young's modulus | 4–7 GPa | 5–8 GPa | 6–9 GPa | 20–25 GPa |
| Film thickness | 15–45 μm | 15–40 μm | 15–35 μm | N/A |
| Minimum L/S | 8/8 μm | 5/5 μm | **2/2 μm** | 50/50 μm |
| Microvia diameter | 50–80 μm (laser) | 40–60 μm | 30–40 μm | 100–150 μm |

#### 3.7.3 Process Integration

```
Core substrate (BT or glass-core) → Vacuum laminate ABF film → 
Cure (190–200°C, 60–90 min) → CO₂ laser drill microvias → 
Desmear (permanganate or plasma) → Electroless Cu seed → 
Pattern plating (SAP or mSAP) → Strip/Etch → 
Repeat for next build-up layer
```

**Applications:**
- **Intel/AMD CPU packages:** Flip-chip BGA with 12–16 ABF build-up layers (6–8 per side), >6,000 solder balls, package size 45×45 to 77×77 mm
- **NVIDIA GPU packages:** Large package substrates for H100, B200 (CoWoS interposer + ABF substrate)
- **Networking ASICs:** Broadcom Memory, Marvell, Cisco — high-layer-count ABF substrates with 2/2 μm L/S

**Supply Constraint:** ABF supply has been a significant bottleneck in the semiconductor industry (2020–2023), as demand from AI/HPC chips (with very large packages requiring more ABF area) outstripped Ajinomoto's production capacity. Ajinomoto has expanded capacity at its Kawasaki and Southeast Asian plants.

> [!IMPORTANT]
> ABF substrates represent a critical convergence point between PCB manufacturing and semiconductor packaging (advanced packaging, chiplets, 2.5D/3D integration). Understanding ABF processing is essential as the distinction between "PCB fab" and "substrate fab" blurs at the high end. Companies like Ibiden, Shinko Electric, Unimicron, AT&S, and Kinsus operate advanced ABF substrate facilities with cleanroom environments approaching semiconductor fab standards (Class 100–1000).

---

## 4. Optics & Photonics — Patterning & Imaging

Optics and photonics underpin every step of pattern transfer in PCB and semiconductor fabrication — from UV exposure of photoresist to laser drilling of microvias to EUV lithography of sub-2 nm transistor features. This section covers the physics, equipment, and engineering of these critical imaging technologies.

---

### 4.1 Photolithography Fundamentals

#### 4.1.1 Resolution Equation

The minimum feature size resolvable by a projection lithographic system is governed by the **Rayleigh criterion**:

$$R_{\min} = k_1 \cdot \frac{\lambda}{\text{NA}}$$

Where:
- $R_{\min}$ = minimum resolvable half-pitch (nm)
- $k_1$ = process factor (theoretical minimum 0.25; practical limit ~0.28 with single exposure; 0.5 for relaxed processes)
- $\lambda$ = exposure wavelength (nm)
- NA = numerical aperture of the projection lens

**Depth of Focus (DOF):**

$$\text{DOF} = k_2 \cdot \frac{\lambda}{\text{NA}^2}$$

Higher NA improves resolution but reduces DOF — a fundamental trade-off. Resist thickness must be less than DOF.

#### 4.1.2 Illumination Sources

| Source | Wavelength (nm) | Resolution Limit (k₁=0.35, NA=0.93) | Application Era |
|--------|----------------|--------------------------------------|----------------|
| Mercury g-line | 436 | — | PCB, >500 nm nodes |
| Mercury i-line | 365 | — | PCB, 350–250 nm nodes |
| KrF excimer | 248 (DUV) | ~93 nm | 250–130 nm nodes |
| ArF excimer | 193 (DUV) | ~73 nm | 130–65 nm nodes |
| ArF immersion | 193 (water n=1.44) | ~51 nm (with immersion NA=1.35) | 65–7 nm (with multi-patterning) |
| EUV | 13.5 | ~5 nm | ≤7 nm (single patterning), ≤2 nm |

#### 4.1.3 Exposure Methods for PCB

**Contact Printing:**
- Mask placed directly on photoresist surface
- Resolution: ~2 μm (limited by diffraction at mask-resist interface)
- Disadvantage: Mask damage, defects, particles; short mask life
- Use: Rare in production; prototyping only

**Proximity Printing:**
- Small gap (10–50 μm) between mask and resist
- Resolution: $\approx \sqrt{\lambda \cdot g}$ ≈ 3–5 μm at g = 25 μm
- Disadvantage: Lower resolution than contact; gap uniformity critical
- Use: Legacy PCB production

**Projection Printing:**
- Lens system images mask onto wafer with demagnification (4× or 5×)
- Resolution: Determined by Rayleigh equation
- Use: All modern semiconductor lithography (stepper/scanner)

**PCB Industry:** Predominantly uses contact or proximity printing with film phototools or, increasingly, Direct Laser Imaging (DLI) — eliminating the mask entirely.

#### 4.1.4 Mask / Reticle Fabrication

**Semiconductor Masks (Chrome-on-Glass):**
- Substrate: Fused silica (quartz), 6" × 6" × 0.25" (152 × 152 × 6.35 mm)
- Absorber: 70–100 nm chromium (Cr) or chrome oxynitride (CrON)
- Patterning: Electron-beam lithography (e-beam, 50 keV) — write time 6–24 hours per mask
- CD accuracy: ±1–2 nm (3σ) at mask level (0.25–0.5 nm at wafer level with 4× demagnification)
- Cost: $50,000–$300,000 per mask (DUV); $300,000–$700,000 per mask (EUV with multilayer absorber)
- Equipment: JEOL JBX-8100FS, NuFlare EBM-9500

**PCB Phototools (Film):**
- Material: Silver halide (AgBr/AgCl) on polyester (PET) base, 7 mil thick
- Resolution: 50–100 μm features (adequate for standard PCB)
- Dimensional stability: ±10–25 μm (affected by humidity and temperature)
- Cost: $5–$50 per phototool; limited life (50–200 exposures)
- Trend: Rapidly being replaced by DLI in advanced PCB fabs

---

### 4.2 Extreme Ultraviolet (EUV) Lithography

EUV lithography is the most advanced and expensive patterning technology in human history, enabling the manufacture of transistors at the 7 nm node and below.

#### 4.2.1 Physics and Source

**Wavelength:** 13.5 nm — technically in the extreme ultraviolet / soft X-ray region of the electromagnetic spectrum.

**Why 13.5 nm?** This wavelength is chosen because it corresponds to a strong emission line of multiply-ionised tin (Sn) plasma **and** is near the peak reflectivity of Mo/Si multilayer mirrors.

**Laser-Produced Plasma (LPP) Source:**

1. **Tin droplet generation:** A droplet generator produces ~50,000 tin (Sn) droplets per second, each ~25 μm diameter, falling in a vacuum chamber
2. **Pre-pulse laser:** A low-power CO₂ laser pulse hits each droplet, expanding it into a ~300 μm flat disc (pancake shape) — increases absorption efficiency
3. **Main pulse laser:** A high-power CO₂ laser (~25 kW pulsed) strikes the flattened tin, heating it to ~500,000 K plasma
4. **EUV emission:** The Sn⁸⁺ to Sn¹⁴⁺ ions emit photons at 13.5 nm (2% bandwidth)
5. **Collection:** An ellipsoidal collector mirror (Mo/Si multilayer) captures and focuses the EUV light

**Source Power Evolution:**

| Generation | Source Power (at IF) | Wafers/Hour | Year |
|-----------|---------------------|-------------|------|
| NXE:3100 (pilot) | 10 W | <10 | 2012 |
| NXE:3300B | 80 W | ~100 | 2015 |
| NXE:3400B | 250 W | 125–145 | 2017–2020 |
| NXE:3400C | 250 W | 160–170 | 2020–2022 |
| NXE:3600D | 400 W (target) | >200 | 2022–2024 |
| NXE:3800E | 500+ W (target) | >220 | 2024–2025 |

**Conversion Efficiency:** Only ~5–6% of the CO₂ laser power is converted to in-band (13.5 nm ±1%) EUV radiation — the rest is debris, out-of-band radiation, and heat. This is why source power has been the biggest challenge.

#### 4.2.2 Mo/Si Multilayer Mirrors

Since all materials absorb EUV, **no refractive optics** (lenses) can be used. The entire optical train is reflective:

- **Structure:** Alternating layers of Molybdenum (Mo, ~2.8 nm) and Silicon (Si, ~4.1 nm), for a bilayer period of ~6.9 nm (= λ/2 for constructive interference at 13.5 nm at near-normal incidence)
- **Number of bilayers:** 40–50
- **Peak reflectivity:** ~67–70% per mirror surface
- **Total mirrors in optical column:** 6 mirrors in NXE:3400 → Total transmission: 0.70⁶ ≈ 11.8% of source light reaches wafer

> [!IMPORTANT]
> The low optical throughput (~12%) is why source power must be so high. Even 500 W at source delivers only ~60 W at the wafer. Each mirror surface must be atomically smooth (roughness <0.1 nm RMS) and contamination-free — a single monolayer of carbon contamination can reduce reflectivity by ~1% per mirror.

#### 4.2.3 EUV Mask (Reflective)

Unlike DUV masks (transmissive), EUV masks are **reflective**:

- Substrate: Ultra-low thermal expansion material (ULE glass, Corning, CTE <5 ppb/°C)
- Multilayer reflector: 40 bilayers of Mo/Si on mask surface
- Absorber: TaBN or Ru-based, ~60–70 nm thick, patterned by e-beam
- Pellicle: Extremely thin (50 nm) membrane to protect mask from particles — development by ASML, EUV-transparent materials (polysilicon, SiN, carbon nanotube); still challenging due to heat load from EUV absorption

#### 4.2.4 Machine: ASML Twinscan NXE:3800E

| Parameter | NXE:3800E |
|-----------|-----------|
| Wavelength | 13.5 nm |
| Numerical Aperture | 0.33 |
| Resolution (k₁ = 0.33) | ~13 nm half-pitch (single exposure) |
| Field size | 26 × 33 mm |
| Wafer stage accuracy | <1.0 nm overlay |
| Source power | 500+ W |
| Throughput | >220 WPH (300mm wafers) |
| Weight | ~180 tonnes |
| Footprint | ~150 m² |
| Power consumption | ~1.5 MW |
| Price | **>$200 million** per tool |
| Vacuum requirement | <10⁻² Pa (entire optical path) |
| Cleanroom class | Class 1 (ISO 3) |

---

### 4.3 High-NA EUV — ASML EXE:5200B

High-NA EUV is the successor to standard EUV, designed to extend EUV lithography to the 2 nm node and beyond **without multi-patterning**.

#### 4.3.1 Key Innovations

**Numerical Aperture Increase:** 0.55 NA (vs. 0.33 NA in standard EUV)

$$R_{\min} = 0.28 \times \frac{13.5}{0.55} = 6.9 \text{ nm half-pitch}$$

This represents a ~40% resolution improvement vs. standard EUV (13 nm → 8 nm half-pitch).

**Anamorphic Optics:**
- Standard EUV uses 4× demagnification in both x and y
- High-NA uses **4× demagnification in x, 8× demagnification in y** (anamorphic)
- This is necessary because the larger NA requires a larger lens aperture, which would exceed practical mirror sizes with symmetric 4× demagnification
- The 8× demagnification in the scan direction halves the field size in y → **26 × 16.5 mm field** (vs. 26 × 33 mm for standard EUV)
- Stitching may be required for large chips

#### 4.3.2 ASML EXE:5200B Specifications

| Parameter | EXE:5200B | NXE:3800E (comparison) |
|-----------|-----------|----------------------|
| NA | 0.55 | 0.33 |
| Resolution (half-pitch) | ~8 nm | ~13 nm |
| Field size | 26 × 16.5 mm | 26 × 33 mm |
| Magnification | 4× × 8× (anamorphic) | 4× × 4× |
| Source power | 500+ W | 500+ W |
| Throughput target | 185 WPH | >220 WPH |
| Number of mirrors | 8 (larger, aspherical) | 6 |
| Wafer stage | Dual-stage | Dual-stage |
| Weight | ~250 tonnes | ~180 tonnes |
| Price | **>$380 million** per tool |  >$200 million |
| First shipment | **Q2 2025 (Intel, TSMC)** | Production |

**Impact:** High-NA EUV enables single-exposure patterning of 8 nm half-pitch metal lines — critical for Metal 1 and Metal 2 layers at the 2 nm node and below. Without High-NA, these features would require EUV double-patterning (two separate EUV exposures + etch steps), roughly doubling cost and halving throughput.

> [!NOTE]
> As of early 2025, ASML has shipped the first EXE:5200B tools to Intel (Oregon) and TSMC (Tainan). These initial tools are being used for process development and qualification. Volume production use is expected from 2026–2027.

---

### 4.4 Direct Laser Imaging (DLI)

DLI replaces traditional film phototools with a computer-controlled laser (or LED array via DMD) that directly writes the circuit pattern onto the photoresist — eliminating the cost, registration errors, and handling damage associated with film.

#### 4.4.1 Technology Approaches

**1. Laser Direct Imaging (Raster Scan):**
- UV laser (405 nm violet laser diode or 355 nm Nd:YAG) scans across the panel in a raster pattern
- Modulated on/off per pixel
- Resolution: 10–25 μm pixel size
- Speed: Limited by raster scanning; slower for large panels
- Used for fine features requiring high resolution

**2. DMD (Digital Micromirror Device) Based:**
- Uses Texas Instruments DLP™ chip — an array of ~2 million individually addressable micromirrors (each ~13 μm)
- UV LED or laser illuminates the DMD; each mirror either reflects light toward the panel (pixel ON) or away (pixel OFF)
- Projection optics focus the DMD image onto the resist with 2–10× demagnification
- Multiple DMD heads scan across the panel (stitched imaging)
- Much higher throughput than single-beam laser scanning

#### 4.4.2 Equipment Specifications

| System | Manufacturer | Light Source | Resolution | Throughput | Key Features |
|--------|-------------|-------------|-----------|-----------|-------------|
| Nuvogo 800 | Orbotech (KLA) | 405 nm LED + DMD | 10 μm pixel | 100+ panels/hr (24×18") | Multi-head DMD; dual-side alignment |
| Nuvogo 1000 | Orbotech (KLA) | 405 nm LED + DMD | 7.5 μm pixel | 120+ panels/hr | Highest throughput DLI |
| UV-P300 | Limata (Germany) | 405 nm laser diode | 10 μm | 50+ panels/hr | Compact; inner/outer layer |
| DI-AI | Miva Technologies (Israel) | 375/405 nm | 15 μm | 40+ panels/hr | AI-based alignment |
| Ledia 6Hs | SCREEN (Japan) | 405 nm LED | 10 μm | 80+ panels/hr | Solder mask and legend |

#### 4.4.3 Advantages of DLI vs. Film Phototool

| Factor | Film Phototool | DLI |
|--------|---------------|-----|
| Film cost | $5–$50 per film | None (data-driven) |
| Film storage | Climate-controlled storage required | Not applicable |
| Registration accuracy | ±15–25 μm (film stretch, humidity) | ±5–10 μm (CCD camera alignment) |
| Dimensional stability | Affected by temperature, humidity | Digital — inherently stable |
| Revision changes | New film required ($, time) | Software update (minutes) |
| Minimum feature | 50–75 μm (practical) | 25–40 μm |
| Yield impact (particles/scratches) | Film defects → yield loss | No physical mask → eliminated |
| Capital cost | Low ($50K–$200K for exposure unit) | High ($500K–$2M per DLI system) |

> [!TIP]
> The break-even point for DLI vs. film typically occurs at 500–1,000 panel types per year. For high-mix production (many different designs), DLI's elimination of film cost and changeover time provides rapid ROI (typically 1–3 years). For high-volume, single-design production, film may still be economical.

---

### 4.5 Laser Drilling

Laser drilling is the primary method for creating microvias (blind vias connecting adjacent layers) in HDI PCBs and advanced substrates.

#### 4.5.1 Laser Types and Parameters

| Parameter | CO₂ Laser | UV Laser (Nd:YAG 3rd harmonic) | Excimer (KrF) |
|-----------|----------|-------------------------------|--------------|
| Wavelength | 10.6 μm (far infrared) | 355 nm (UV) | 248 nm (UV) |
| Via diameter range | 75–300 μm | 25–100 μm | 10–50 μm |
| Typical via diameter | 100–150 μm | 30–75 μm | 25–50 μm |
| Drilling speed | 1,000–5,000 holes/sec | 500–2,000 holes/sec | Batch (mask-based) |
| Material interaction | Absorbs in epoxy/glass; reflects off copper | Absorbs in copper AND epoxy | Ablates all materials |
| Copper removal | **No** — requires window opening (etch or UV pre-drill) | **Yes** — direct copper ablation | Yes |
| Beam profile | Gaussian (TEM₀₀) | Gaussian | Flat-top (homogenised) |
| Pulse energy | 0.5–10 mJ | 0.01–0.5 mJ | 100–500 mJ/cm² |
| Pulse width | 5–50 μs | 5–50 ns | 10–30 ns |
| HAZ (heat-affected zone) | Larger (~20–50 μm) | Smaller (~5–15 μm) | Minimal (~2–5 μm) |
| Capital cost | $300K–$800K | $500K–$1.5M | $1M–$3M |

#### 4.5.2 CO₂ Laser Drilling — The Workhorse

CO₂ lasers at 10.6 μm wavelength are the most common via-drilling tools in PCB manufacturing:

**Physics:** The 10.6 μm wavelength is strongly absorbed by organic dielectrics (epoxy, polyimide, ABF) but **reflected** by copper (copper reflectivity >98% at 10.6 μm). This means CO₂ lasers cannot drill through copper directly.

**Process Flow for Blind Via:**
1. **Conformal mask etch:** Chemically etch a window in the top copper layer at the via location (using photoresist patterning + CuCl₂ etch)
2. **CO₂ laser drill:** Laser pulses ablate the exposed dielectric material down to the next copper layer (which acts as a natural stop layer)
3. **Desmear:** Permanganate or plasma desmear to clean the via bottom
4. **Metallisation:** Electroless copper + electrolytic copper plating

**Typical Parameters (100 μm via in 60 μm dielectric):**
- Pulse count: 1–3 pulses per via
- Pulse energy: 1–5 mJ
- Pulse duration: 10–30 μs
- Drilling speed: 1,500–3,000 vias/second
- Beam positioning: Galvanometer scanner (galvo) with f-theta lens

#### 4.5.3 UV Laser Drilling — For Fine Microvias

UV lasers (355 nm, 3rd harmonic of Nd:YAG or Nd:YVO₄) can ablate **both copper and dielectric**, enabling direct drilling without a copper window:

**Physics:** At 355 nm, copper absorptivity is ~30–40% (vs. <2% at 10.6 μm). With sufficient fluence (>3 J/cm²), the UV laser can ablate copper via multi-photon absorption and thermal vaporisation.

**Key Advantage:** No conformal mask step required → simpler process, tighter registration

**Equipment:**
- **Mitsubishi ML605GTX:** CO₂ + UV hybrid — dual-head system with CO₂ for large vias and UV for fine vias on the same machine; processes panels up to 620 × 560 mm
- **ESI (MKS Instruments) UV series:** Dedicated UV laser drilling systems for IC substrates and HDI
- **LPKF MicroLine 6000:** UV laser system for prototyping and small-series production
- **Hitachi Via Mechanics (now Konica Minolta):** LC-2K series — high-speed CO₂ systems

#### 4.5.4 Beam and Drilling Quality

**Gaussian Beam Profile:**

$$I(r) = I_0 \exp\left(\frac{-2r^2}{w^2}\right)$$

Where *w* is the beam waist radius (1/e² intensity point).

**Implications:**
- Centre of beam has highest fluence → drills deepest
- Edges have lower fluence → may not fully ablate material
- Result: Tapered via sidewalls (typically 70–85° wall angle)
- For straighter walls: beam shaping (top-hat profile), trepanning (circular beam scanning), or multiple pulse strategy

**Heat-Affected Zone (HAZ):**
- CO₂ (thermal process): HAZ 20–50 μm — resin around via is charred/degraded
- UV (partially photo-ablative): HAZ 5–15 μm — cleaner via walls
- Excimer (photo-ablative): HAZ <5 μm — cleanest, but slowest and most expensive

> [!WARNING]
> **Laser Safety:** CO₂ lasers (Class 4, invisible beam at 10.6 μm) and UV lasers (Class 4, partially visible) present serious eye and skin hazards. All laser drilling systems are enclosed in interlocked Class 1 enclosures. Maintenance access requires laser safety training (ANSI Z136.1), laser safety officer (LSO) certification, and OD 5+ protective eyewear specific to the laser wavelength.

---

### 4.6 Optical Proximity Correction (OPC)

#### 4.6.1 The Problem — Sub-Wavelength Printing

When feature sizes approach or fall below the exposure wavelength, diffraction and optical proximity effects cause the printed pattern to deviate from the designed pattern:

- **Line-end shortening:** Lines print shorter than designed
- **Corner rounding:** Sharp corners print rounded
- **Iso-dense bias:** Isolated lines print wider/narrower than dense (arrayed) lines at the same nominal width
- **Bridging/necking:** Adjacent features interact optically, causing shorts or opens

#### 4.6.2 OPC Techniques

**Rule-Based OPC:**
- Apply pre-defined geometric corrections based on pattern context:
  - **Serifs:** Small square additions at outer corners to counteract corner rounding
  - **Hammerheads:** T-shaped extensions at line ends to counteract line-end shortening
  - **Biasing:** Widening or narrowing features based on pitch (iso-dense correction)
- Simple, fast, but limited accuracy for complex patterns

**Model-Based OPC (MB-OPC):**
- Uses a calibrated physical/empirical model of the entire optical + resist + etch system
- Optical model: Captures lens aberrations, illumination coherence, polarisation
- Resist model: Simulates photoacid diffusion (for chemically amplified resists), PEB kinetics
- Etch model: Captures pattern-dependent etch bias
- Iterative simulation: Adjusts mask pattern pixel-by-pixel until simulated wafer pattern matches design target
- Computationally intensive: Hours to days on HPC clusters for a single reticle

**Inverse Lithography Technology (ILT):**
- Treats the mask as an optimisation variable
- Uses inverse mathematical optimisation (often gradient descent) to find the mask pattern that produces the desired wafer pattern
- Produces complex, "unintuitive" mask shapes (curves, sub-resolution assist features)
- Produces superior results but extremely computationally expensive
- Applied selectively to critical layers (contact, metal 1, via)
- Companies: Synopsys (Proteus™ ILT), Siemens EDA (Calibre™), ASML (FlexRay e-beam for curvilinear masks)

**Computational Cost:**

| OPC Type | Compute Time (per layer) | Accuracy | Mask Complexity |
|----------|------------------------|----------|-----------------|
| Rule-based | Minutes | ±5–10 nm | Low (Manhattan geometry) |
| Model-based | 4–24 hours (HPC cluster) | ±2–5 nm | Medium |
| ILT | 24–96 hours (HPC cluster) | ±1–2 nm | High (curvilinear) |

> [!NOTE]
> The shift to curvilinear masks (ILT) is enabled by multi-beam e-beam mask writers (e.g., IMS Nanofabrication MBMW-101, now owned by ASML). Traditional Gaussian-beam e-beam writers would take impractically long to write curvilinear patterns, but multi-beam writers (262,144 parallel beamlets) can write them in similar time to Manhattan patterns.

---

### 4.7 Automated Optical Inspection (AOI)

AOI is used at multiple points in PCB and SMT manufacturing to detect defects — opens, shorts, missing features, misregistration, contamination, component placement errors, and solder defects.

#### 4.7.1 Optical System Architecture

**Telecentric Lenses:**
- Provide **constant magnification** regardless of object distance (depth)
- Essential for accurate dimensional measurement of PCB features with varying topology
- Large aperture → expensive (telecentric lenses for 24" PCB panels: $10,000–$50,000)

**Illumination:**

| Technique | Description | Detects |
|-----------|-------------|---------|
| Direct (on-axis) | LED ring at camera axis; specular reflection from flat surfaces | Surface defects, contamination |
| Dark-field (off-axis) | Light at oblique angle; only scattered/reflected light enters camera | Edge defects, scratches, particle contamination |
| Multi-angle | Multiple LED rings at different angles (e.g., 30°, 60°, 85°) | 3D-like surface characterisation |
| Multi-colour (RGB) | Red, Green, Blue LEDs illuminate sequentially | Material discrimination (copper vs. resist vs. substrate) |
| UV illumination | 365–405 nm | Fluorescence detection (conformal coating, solder mask) |
| Structured light (fringe projection) | Projected sinusoidal fringe patterns | 3D height measurement (solder paste, component coplanarity) |

#### 4.7.2 2D vs. 3D AOI

| Feature | 2D AOI | 3D AOI |
|---------|--------|--------|
| Measurement | X-Y dimensional inspection | X-Y-Z (includes height/volume) |
| Technology | High-resolution area cameras + multi-angle LEDs | Structured light (fringe projection) + phase-shift analysis |
| Height accuracy | None (inferred from shadow) | ±1–5 μm |
| Solder joint inspection | Qualitative (colour, shape) | Quantitative (volume, height, wetting angle) |
| Component inspection | Presence, orientation, polarity | Coplanarity, lifted leads, tombstoning |
| Speed | 20–100 cm²/sec | 15–80 cm²/sec |
| Cost | $100K–$300K | $250K–$600K |

#### 4.7.3 Equipment Manufacturers and Models

| Manufacturer | Model | Type | Key Specifications |
|-------------|-------|------|-------------------|
| **Koh Young** (South Korea) | Zenith 2 | 3D AOI | 8-projection moiré; 10 μm resolution; 3D solder inspection; AI-based programming |
| **Koh Young** | Meister S | 3D SPI (solder paste inspection) | ±1.5% volume accuracy; 20+ cm²/sec |
| **Orbotech (KLA)** | VisionPro | 2D AOI (PCB inner/outer layer) | 5–15 μm resolution; pattern comparison + CAM reference |
| **Orbotech (KLA)** | Ultra Dimension | 3D AOI (bare board) | Structured light; detects over/under-etch, resin voids |
| **CyberOptics** | SQ3000 | 3D AOI/SPI/CMM | Multi-Reflection Suppression (MRS™); 10 μm resolution; inline |
| **Mirtec** | MV-6 OMNI | 3D AOI | 15 MP CoaXPress camera; 25 μm/pixel; 8-direction light |
| **Viscom** | X8011-II | 3D AOI + AXI (X-ray) | Combined optical + X-ray for hidden solder joints (BGA, QFN) |
| **GÖPEL electronic** | THT-Line | 3D AOI | Specialised for through-hole solder inspection |

#### 4.7.4 Image Processing Algorithms

Modern AOI systems use a combination of:

1. **Template matching:** Golden board comparison — captured image compared pixel-by-pixel to a reference image from a known-good board. Fast but sensitive to normal variation.

2. **Design rule checking (DRC):** CAM data (Gerber/ODB++) defines expected features; AOI measures width, spacing, area, and verifies against design rules. More robust than template matching.

3. **Machine learning / Deep learning:**
   - **Defect classification:** CNN (Convolutional Neural Networks) trained on defect image libraries to classify defect types (open, short, pinhole, mouse-bite, etc.)
   - **False call reduction:** AI models reduce false positive rates from 5–15% (rule-based) to <1% (ML-based), dramatically reducing operator verification time
   - **Auto-programming:** AI-assisted recipe generation reduces setup time from hours to minutes

4. **Multi-spectral analysis:** Different materials (copper, resist, epoxy, solder mask) have different spectral signatures under multi-wavelength illumination → material-aware defect detection.

#### 4.7.5 AOI Placement in Manufacturing Flow

| Process Stage | AOI Type | Purpose |
|--------------|----------|---------|
| After inner layer etch | Bare board 2D AOI | Detect opens, shorts before lamination (irreversible step) |
| After outer layer etch | Bare board 2D AOI | Detect outer layer defects |
| After solder mask | 2D AOI or DLI built-in inspection | Solder mask registration, coverage |
| After solder paste printing | 3D SPI | Paste volume, height, area, offset, bridging |
| After component placement (pre-reflow) | 3D AOI | Component presence, orientation, polarity, offset |
| After reflow soldering | **3D AOI** | Solder joint quality, tombstoning, insufficient/excess solder, bridging |
| After wave/selective soldering | 3D AOI | THT solder fill, bridging |

> [!IMPORTANT]
> **Inner-layer AOI is the single most impactful inspection step** in multilayer PCB manufacturing. Defects found after inner-layer etch can be repaired or the layer scrapped (cost: $1–$5). The same defect found after lamination (a 12+ layer multilayer) means scrapping the entire board (cost: $50–$500+). Inner-layer AOI yields 99.5%+ escape rate (defects caught / total defects).

---

### 4.8 Safety, Environmental, and Cleanroom Considerations

#### 4.8.1 Cleanroom Requirements

| Application | Cleanroom Class (ISO 14644-1) | Particles ≥0.5μm per m³ | Typical Environment |
|------------|------------------------------|-------------------------|-------------------|
| Standard PCB fabrication | Class 10,000 (ISO 7) | 352,000 | Enclosed yellow-room |
| HDI / mSAP PCB | Class 1,000 (ISO 6) | 35,200 | Temperature ±1°C, humidity ±3% RH |
| IC substrate (ABF) | Class 100–1,000 (ISO 5–6) | 3,520–35,200 | Near-semiconductor grade |
| DUV lithography (IC fab) | Class 10 (ISO 4) | 352 | Full gowning, air shower |
| EUV lithography | Class 1 (ISO 3) | 35 | Ultra-clean; particle budget per wafer pass |

**Yellow-room requirement:** Photoresist-handling areas use yellow (low-actinic) lighting that filters out UV and blue wavelengths (<500 nm) to prevent inadvertent resist exposure. Standard fluorescent lights emit significant UV that would fog photoresist.

#### 4.8.2 Chemical Safety Summary

| Chemical | Hazard | OSHA PEL | PPE Required | First Aid |
|----------|--------|----------|-------------|-----------|
| H₂SO₄ (conc.) | Corrosive; severe burns | 1 mg/m³ (mist) | Face shield, acid apron, butyl gloves | Flush 20 min; medical attention |
| HCl (conc.) | Corrosive; respiratory irritant | 5 ppm (ceiling) | Respirator, face shield, acid suit | Flush; fresh air; medical |
| HCHO (formaldehyde) | Carcinogen (IARC Group 1) | 0.75 ppm TWA | Full-face respirator, ventilation | Fresh air; medical |
| KMnO₄ | Strong oxidiser | 5 mg/m³ (Mn) | Gloves, goggles, ventilation | Flush; do not induce vomiting |
| TMAH (25%) | Extremely toxic (lethal at 1 mL) | Not established (treat as toxic) | Full gown, double gloves, face shield | Emergency medical; decontaminate |
| NMP (N-methyl-2-pyrrolidone) | Reproductive toxin | 1 ppm (EU OEL) | Gloves (nitrile), ventilation | Skin: wash; Ingestion: medical |

#### 4.8.3 Environmental and Waste Management

| Waste Stream | Source | Treatment | Regulatory |
|-------------|--------|-----------|-----------|
| Spent acid copper etchant | CuCl₂/HCl etch line | Electrowinning Cu recovery; neutralise acid | EPA hazardous waste; Cu discharge limit <3 mg/L |
| Spent electroless Cu bath | Formaldehyde, Cu, EDTA | Oxidise HCHO (Fenton's reagent); precipitate Cu; COD treatment | HCHO discharge limit <1 mg/L |
| Permanganate waste | MnO₂ sludge | Filter; neutralise; MnSO₄ to waste treatment | Mn discharge limit <2 mg/L |
| Developer waste (TMAH) | Photoresist developing | Neutralise; COD treatment; biological treatment | COD limits vary by jurisdiction |
| Tin/lead strip waste | Legacy SnPb strip | Pb precipitation (as PbSO₄ or PbCO₃); hazardous waste | Pb discharge limit <0.1 mg/L |
| Spent gold bath (ENIG) | Au cyanide or sulfite | Precious metal recovery; cyanide destruction (alkaline chlorination) | CN discharge limit <0.1 mg/L |
| Rinse water | All wet processes | Counter-current rinsing (water reduction 70–90%); ion exchange; RO | Total metals, pH, COD limits |

> [!TIP]
> Modern PCB facilities target **zero liquid discharge (ZLD)** through closed-loop water recycling, ion exchange, reverse osmosis, and evaporation. Water consumption in a well-designed facility can be reduced from 50–100 m³/day to <10 m³/day for equivalent throughput. Capital cost for ZLD systems: $500K–$2M depending on scale.

---

*End of Section 1: SCIENCE — PCB & Chip Manufacturing*

*This section covered the core scientific disciplines underlying modern electronics manufacturing: the chemistry of electroplating, etching, and surface finishing; the solid-state physics of semiconductor devices from band theory to GAA nanosheet transistors; the materials science of substrates and dielectrics; and the optics and photonics of lithographic patterning from UV exposure to High-NA EUV.*
