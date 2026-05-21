# Comprehensive Guide to PCB and Chip Manufacturing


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



# Section 2: Mathematics for PCB & Chip Manufacturing

> Mathematics is the foundational language of electronics manufacturing. From predicting signal behavior on a 40-layer HDI board to modeling defect densities across a 300 mm wafer, every aspect of modern PCB and semiconductor fabrication relies on rigorous mathematical frameworks. This section provides an exhaustive treatment of the four major mathematical disciplines—Signal & System Mathematics, Electromagnetic Mathematics, Statistics & Process Control, and Numerical Methods—each presented with full derivations, practical calculations, and direct relevance to manufacturing processes.

---

## 1. Signal & System Mathematics — Core for Signal Integrity

Signal integrity (SI) engineering is fundamentally a mathematical discipline. When a digital signal travels along a PCB trace at 28 Gbps or transitions through a BGA package, its behavior is governed by transforms, transfer functions, and impedance models. This section covers the mathematical toolkit every SI engineer must master.

---

### 1.1 Fourier Transform

#### 1.1.1 Continuous Fourier Transform (CFT)

The Fourier Transform decomposes any time-domain signal into its constituent sinusoidal frequencies. For a continuous-time signal f(t), the Fourier Transform is defined as:

```
F(ω) = ∫₋∞^∞ f(t) · e^(−jωt) dt
```

where:
- `F(ω)` is the frequency-domain representation (complex-valued spectrum)
- `ω = 2πf` is the angular frequency in rad/s
- `j = √(−1)` is the imaginary unit
- `e^(−jωt) = cos(ωt) − j·sin(ωt)` (Euler's formula)

The inverse Fourier Transform recovers the original signal:

```
f(t) = (1/2π) ∫₋∞^∞ F(ω) · e^(jωt) dω
```

**Physical Interpretation:** The Fourier integral essentially computes the correlation between f(t) and each sinusoid e^(−jωt). If f(t) contains energy at frequency ω, the integral yields a large magnitude |F(ω)|. The phase ∠F(ω) encodes the time-shift of that frequency component.

#### 1.1.2 Properties Essential for SI Engineering

| Property | Time Domain | Frequency Domain | SI Application |
|---|---|---|---|
| Linearity | a·f₁(t) + b·f₂(t) | a·F₁(ω) + b·F₂(ω) | Superposition of multiple aggressor signals |
| Time Shifting | f(t − t₀) | F(ω)·e^(−jωt₀) | Propagation delay along traces |
| Frequency Shifting | f(t)·e^(jω₀t) | F(ω − ω₀) | Modulated carrier signals in RF PCBs |
| Convolution | f₁(t) * f₂(t) | F₁(ω)·F₂(ω) | Channel response = Input × Transfer function |
| Differentiation | df/dt | jω·F(ω) | Faster edges → more HF content |
| Time Scaling | f(at) | (1/|a|)·F(ω/a) | Clock scaling and frequency multiplication |
| Duality | F(t) | 2π·f(−ω) | Reciprocal relationship in filter design |

#### 1.1.3 Fourier Analysis of Digital Signals

A practical digital signal on a PCB is not an ideal square wave—it is a **trapezoidal waveform** with finite rise time (tᵣ) and fall time (t_f). For a periodic trapezoidal pulse train with amplitude A, period T, pulse width τ, and rise/fall time tᵣ:

The Fourier series representation is:

```
f(t) = a₀ + Σ(n=1 to ∞) [aₙ cos(nω₀t) + bₙ sin(nω₀t)]
```

where ω₀ = 2π/T is the fundamental angular frequency.

The magnitude of the nth harmonic coefficient for a trapezoidal wave is:

```
|cₙ| = (2Aτ/T) · |sinc(nπτ/T)| · |sinc(nπtᵣ/T)|
```

where sinc(x) = sin(x)/x.

**Key observations for SI engineers:**

1. **First envelope null** occurs at f₁ = 1/τ (determined by pulse width)
2. **Second envelope null** occurs at f₂ = 1/tᵣ (determined by rise time)
3. Harmonics roll off at **−20 dB/decade** between f₁ and f₂
4. Harmonics roll off at **−40 dB/decade** above f₂

##### Numerical Example: 1 GHz Clock Signal

Consider a 1 GHz clock signal (T = 1 ns, 50% duty cycle so τ = 0.5 ns) with a rise time tᵣ = 50 ps:

```
Fundamental frequency:    f₀ = 1 GHz
First null:               f₁ = 1/τ = 1/0.5 ns = 2 GHz
Second null:              f₂ = 1/tᵣ = 1/50 ps = 20 GHz
```

This means the signal has significant spectral energy up to **20 GHz**, requiring PCB traces to faithfully transmit up to the 20th harmonic. The trace, via, and connector must exhibit controlled impedance and low loss to at least 20 GHz for clean signal transmission.

#### 1.1.4 Bandwidth Estimation: The 0.35/tᵣ Rule

For a system with a single-pole roll-off (first-order low-pass response), the 3 dB bandwidth is approximated by:

```
BW₃dB ≈ 0.35 / tᵣ
```

where tᵣ is the 10%–90% rise time of the step response.

**Derivation:** For a first-order RC low-pass filter with time constant τ_RC:
- Step response: v(t) = V₀(1 − e^(−t/τ_RC))
- 10% point: t₁₀ = −τ_RC · ln(0.9) = 0.105 τ_RC
- 90% point: t₉₀ = −τ_RC · ln(0.1) = 2.303 τ_RC
- Rise time: tᵣ = t₉₀ − t₁₀ = 2.197 τ_RC ≈ 2.2 τ_RC
- 3 dB frequency: f₃dB = 1/(2π τ_RC)
- Therefore: BW = 1/(2π · tᵣ/2.2) = 2.2/(2π · tᵣ) ≈ 0.35/tᵣ

**Practical example:** A DDR5 data signal with tᵣ = 40 ps requires:
```
BW₃dB ≈ 0.35 / 40 ps = 8.75 GHz
```

The fifth harmonic of the Nyquist frequency for DDR5-4800 (2.4 GHz Nyquist) is 12 GHz, consistent with the bandwidth requirement. The PCB substrate (e.g., Megtron 6 with Df = 0.004 at 10 GHz) must support this bandwidth.

For a Gaussian response (more accurate for multi-pole systems):
```
BW₃dB ≈ 0.34 / tᵣ
```

For a Bessel-Thomson response:
```
BW₃dB ≈ 0.36 / tᵣ
```

#### 1.1.5 DFT and FFT Algorithms

In practice, signals are sampled by oscilloscopes and analyzers, requiring the **Discrete Fourier Transform (DFT)**:

```
X[k] = Σ(n=0 to N−1) x[n] · e^(−j2πkn/N)    for k = 0, 1, ..., N−1
```

where:
- x[n] is the sampled signal (N points)
- X[k] is the kth frequency bin
- Frequency resolution: Δf = fs/N = 1/(N·Δt) where fs is the sampling rate

The inverse DFT:
```
x[n] = (1/N) Σ(k=0 to N−1) X[k] · e^(j2πkn/N)
```

**Computational complexity:**
- Direct DFT: O(N²) complex multiplications
- FFT (Cooley-Tukey, 1965): O(N log₂ N) complex multiplications

##### The Cooley-Tukey Radix-2 Decimation-in-Time FFT

The algorithm exploits the periodicity and symmetry of the twiddle factor W_N = e^(−j2π/N):

**Step 1:** Split x[n] into even and odd indexed subsequences:
```
x_even[m] = x[2m]       m = 0, 1, ..., N/2 − 1
x_odd[m]  = x[2m + 1]   m = 0, 1, ..., N/2 − 1
```

**Step 2:** Compute N/2-point DFTs of each:
```
X_even[k] = DFT{x_even[m]}
X_odd[k]  = DFT{x_odd[m]}
```

**Step 3:** Combine using the butterfly operation:
```
X[k]       = X_even[k] + W_N^k · X_odd[k]
X[k + N/2] = X_even[k] − W_N^k · X_odd[k]
```

where W_N^k = e^(−j2πk/N) is the twiddle factor.

**Computational savings:** For N = 1024 points:
- Direct DFT: 1,048,576 complex multiplications
- FFT: 5,120 complex multiplications (~200× faster)

Modern oscilloscopes (Keysight UXR series, Tektronix DPO70000SX) implement real-time FFT on FPGAs or ASICs to provide live spectral analysis of signals up to 70 GHz bandwidth.

#### 1.1.6 Parseval's Theorem

Parseval's theorem states that the total energy of a signal is preserved across domains:

```
∫₋∞^∞ |f(t)|² dt = (1/2π) ∫₋∞^∞ |F(ω)|² dω
```

For the discrete case:
```
Σ(n=0 to N−1) |x[n]|² = (1/N) Σ(k=0 to N−1) |X[k]|²
```

**SI Application:** Parseval's theorem validates that the total power measured in time domain (e.g., from an oscilloscope) equals the total power measured in frequency domain (e.g., from a spectrum analyzer). This is critical when computing total radiated power for EMC compliance per CISPR 32 / FCC Part 15.

**Practical verification:** If you measure 50 mW total power at a test point with an oscilloscope, the integrated power spectral density from a spectrum analyzer at the same point must also yield 50 mW (within instrument accuracy ±0.5 dB).

#### 1.1.7 Windowing Functions

When computing the DFT of a finite-length signal, the implicit rectangular truncation causes **spectral leakage**—energy from one frequency bin spreading into adjacent bins. Window functions reduce this leakage at the cost of wider main lobe:

| Window Function | Main Lobe Width (bins) | First Sidelobe (dB) | Sidelobe Roll-off (dB/oct) | Best For |
|---|---|---|---|---|
| Rectangular | 2 | −13.3 | −6 | Transient signals, exact frequency known |
| Hanning (Hann) | 4 | −31.5 | −18 | General spectral analysis |
| Hamming | 4 | −42.7 | −6 | Narrowband signal detection |
| Blackman | 6 | −58.1 | −18 | High dynamic range measurements |
| Blackman-Harris | 8 | −92.0 | −6 | Spurious-free dynamic range (SFDR) |
| Kaiser (β=6) | ~5 | −44.0 | −6 | Adjustable trade-off (via β) |
| Flat-top | 10 | −44.0 | −6 | Amplitude-accurate measurements |

**Mathematical definitions:**

**Hanning window:**
```
w[n] = 0.5 · (1 − cos(2πn/(N−1)))    n = 0, 1, ..., N−1
```

**Hamming window:**
```
w[n] = 0.54 − 0.46 · cos(2πn/(N−1))
```

**Blackman window:**
```
w[n] = 0.42 − 0.5 · cos(2πn/(N−1)) + 0.08 · cos(4πn/(N−1))
```

**Application in SI:** When analyzing jitter spectra from a high-speed serial link (e.g., PCIe 6.0 at 64 GT/s), the Hanning or Blackman-Harris window is applied before computing the FFT to accurately resolve spectral peaks of random jitter (RJ) and deterministic jitter (DJ) components. The flat-top window is used when accurate amplitude measurement is critical, such as measuring EMI peaks for FCC compliance.

---

### 1.2 Laplace Transform

#### 1.2.1 Definition and Region of Convergence

The **bilateral Laplace Transform** of a function f(t) is:

```
F(s) = ∫₋∞^∞ f(t) · e^(−st) dt
```

For causal signals (f(t) = 0 for t < 0), the **unilateral Laplace Transform** is used:

```
F(s) = ∫₀^∞ f(t) · e^(−st) dt = L{f(t)}
```

where s = σ + jω is the complex frequency variable:
- σ (real part): exponential decay/growth rate
- jω (imaginary part): oscillation frequency

The **Region of Convergence (ROC)** is the set of s values for which the integral converges:
- For causal systems: ROC is to the right of all poles (Re{s} > σ_max)
- For stable systems: ROC includes the jω axis

#### 1.2.2 Essential Transform Pairs for Circuit Analysis

| Time Domain f(t) | Laplace Domain F(s) | Circuit Application |
|---|---|---|
| δ(t) (impulse) | 1 | Impulse response testing |
| u(t) (step) | 1/s | Power-on transient, step response |
| t · u(t) (ramp) | 1/s² | Linearly increasing current |
| e^(−at) · u(t) | 1/(s + a) | RC discharge, decay |
| sin(ωt) · u(t) | ω/(s² + ω²) | Sinusoidal steady-state |
| cos(ωt) · u(t) | s/(s² + ω²) | Clock signals |
| e^(−at) sin(ωt) · u(t) | ω/((s+a)² + ω²) | Underdamped RLC response |
| t^n · u(t) | n!/s^(n+1) | Polynomial excitation |
| e^(−at) cos(ωt) · u(t) | (s+a)/((s+a)² + ω²) | Damped oscillation |

#### 1.2.3 Transfer Function H(s)

For a Linear Time-Invariant (LTI) system, the transfer function relates output Y(s) to input X(s):

```
H(s) = Y(s) / X(s) = N(s) / D(s)
```

where N(s) and D(s) are polynomials in s.

##### Example: RLC Low-Pass Filter (Common in PDN Analysis)

Consider a series RLC circuit with output across the capacitor:

```
           R           L
Vin ──┤──/\/\/──┤──ΩΩΩΩ──┤──┬── Vout
                              │
                              C
                              │
                             GND
```

Using voltage divider in s-domain:

```
H(s) = Vout(s)/Vin(s) = (1/sC) / (R + sL + 1/sC)
     = 1 / (s²LC + sRC + 1)
     = (1/LC) / (s² + (R/L)s + 1/LC)
     = ωn² / (s² + 2ζωns + ωn²)
```

where:
- Natural frequency: ωn = 1/√(LC)
- Damping ratio: ζ = (R/2)√(C/L) = R/(2ωnL)

**Practical design example — PDN decoupling:**

For a 100 nF decoupling capacitor (MLCC) with ESR = 10 mΩ and ESL = 0.5 nH:
```
ωn = 1/√(0.5 nH × 100 nF) = 1/√(5 × 10⁻¹⁷) = 1.414 × 10⁸ rad/s
fn = ωn/(2π) = 22.5 MHz (self-resonant frequency)
ζ = (0.01)/(2 × 1.414 × 10⁸ × 0.5 × 10⁻⁹) = 0.0707
```

Since ζ << 1, the response is heavily underdamped—the capacitor provides excellent decoupling near 22.5 MHz but exhibits a sharp impedance peak at its anti-resonance with neighboring capacitors. This is why PDN design requires multiple capacitor values to cover the full frequency range (100 kHz to 1 GHz).

#### 1.2.4 Pole-Zero Analysis

**Poles** are the roots of the denominator D(s) = 0. They determine system stability and transient behavior.

**Zeros** are the roots of the numerator N(s) = 0. They shape the frequency response magnitude.

| Pole Location | System Behavior | Physical Interpretation |
|---|---|---|
| Left half-plane (LHP), real | Exponential decay | Overdamped RC circuit |
| LHP, complex conjugate pair | Damped oscillation | Underdamped RLC circuit |
| jω axis | Sustained oscillation | Ideal LC tank (no losses) |
| Right half-plane (RHP) | Exponential growth | Unstable – oscillator or latch-up |
| Origin (s = 0) | Integrator (ramp) | Ideal capacitor voltage |

#### 1.2.5 Stability Criteria

##### Routh-Hurwitz Criterion

For a characteristic polynomial:
```
D(s) = aₙsⁿ + aₙ₋₁sⁿ⁻¹ + ... + a₁s + a₀
```

The Routh array is constructed as:

```
sⁿ    │  aₙ    aₙ₋₂   aₙ₋₄   ...
sⁿ⁻¹  │  aₙ₋₁  aₙ₋₃   aₙ₋₅   ...
sⁿ⁻²  │  b₁    b₂     b₃     ...
sⁿ⁻³  │  c₁    c₂     c₃     ...
  ⋮    │  ⋮     ⋮      ⋮
s⁰    │  ...
```

where:
```
b₁ = (aₙ₋₁ · aₙ₋₂ − aₙ · aₙ₋₃) / aₙ₋₁
b₂ = (aₙ₋₁ · aₙ₋₄ − aₙ · aₙ₋₅) / aₙ₋₁
```

**Stability condition:** The system is stable if and only if all elements in the first column of the Routh array are positive (no sign changes). The number of sign changes equals the number of RHP poles.

**Application:** In voltage regulator design on PCBs, the feedback loop transfer function must be stable. A typical LDO regulator with output capacitor ESR creates a zero that affects stability. Routh-Hurwitz analysis or Bode plot analysis confirms the phase margin (≥ 45° recommended) and gain margin (≥ 10 dB recommended).

##### Nyquist Stability Criterion

For a closed-loop system with open-loop transfer function G(s)H(s), the Nyquist criterion states:

```
Z = N + P
```

where:
- Z = number of closed-loop RHP poles (must be 0 for stability)
- N = number of clockwise encirclements of the (−1, 0) point by the Nyquist plot
- P = number of open-loop RHP poles

The Nyquist plot traces G(jω)H(jω) in the complex plane as ω varies from −∞ to +∞.

**PCB application:** Power distribution network (PDN) impedance analysis involves checking that the impedance seen by the IC at its power pins does not violate the target impedance Z_target = V_ripple / I_transient. The PDN can exhibit resonances that create stability issues in voltage regulator loops—Nyquist analysis ensures the regulator remains stable with the actual PCB PDN impedance.

#### 1.2.6 Transient Response Analysis

**Step Response** of a second-order system H(s) = ωn²/(s² + 2ζωns + ωn²):

For **underdamped** (0 < ζ < 1):
```
y(t) = 1 − (e^(−ζωnt) / √(1−ζ²)) · sin(ωd·t + φ)
```
where ωd = ωn√(1−ζ²) is the damped natural frequency and φ = arctan(√(1−ζ²)/ζ).

Key transient parameters:
```
Rise time:      tᵣ ≈ (π − arccos(ζ)) / ωd
Peak time:      tp = π / ωd
Overshoot:      Mp = e^(−πζ/√(1−ζ²)) × 100%
Settling time:  ts ≈ 4/(ζωn) for 2% criterion
```

**Numerical example — PCB transmission line step response:**

A 50 Ω microstrip trace (length = 15 cm, εeff = 3.5) driven by a buffer with 100 ps rise time, terminated with 55 Ω (slight mismatch):

```
Propagation delay:  td = L√(εeff)/c = 0.15 × √3.5 / (3×10⁸) = 0.935 ns
Reflection coeff:   Γ = (55−50)/(55+50) = 0.0476
Round-trip time:    2td = 1.87 ns
```

The step response shows a reflected wave arriving at 2td = 1.87 ns with amplitude 0.0476 × V_step, creating a small overshoot. For DDR5 interfaces (V_OH = 0.4V nominal), this reflection of ~19 mV is within the noise margin but must be verified.

#### 1.2.7 Inverse Laplace Transform Using Partial Fractions

To find the time-domain response from a transfer function:

**Step 1:** Express F(s) as partial fractions.

**Step 2:** Use known transform pairs to invert each term.

##### Example: Step response of overdamped RLC circuit

Given:
```
Vout(s) = (1/s) · ωn² / (s² + 2ζωns + ωn²)
```

For ζ > 1 (overdamped), factor the denominator:
```
s² + 2ζωns + ωn² = (s + p₁)(s + p₂)
```
where p₁ = ωn(ζ + √(ζ²−1)) and p₂ = ωn(ζ − √(ζ²−1))

Partial fraction expansion:
```
Vout(s) = A/s + B/(s + p₁) + C/(s + p₂)
```

Solving for coefficients and inverting:
```
vout(t) = 1 − [p₂/(p₂−p₁)]·e^(−p₁t) + [p₁/(p₂−p₁)]·e^(−p₂t)
```

This double-exponential response is characteristic of heavily damped power delivery networks and intentionally overdamped termination networks used in DDR memory interfaces.

---

### 1.3 Z-Transform

#### 1.3.1 Definition and Properties

The Z-Transform converts a discrete-time signal x[n] into a complex frequency-domain representation:

```
X(z) = Σ(n=−∞ to ∞) x[n] · z^(−n)
```

For causal signals (x[n] = 0 for n < 0):
```
X(z) = Σ(n=0 to ∞) x[n] · z^(−n) = x[0] + x[1]z⁻¹ + x[2]z⁻² + ...
```

where z = re^(jΩ) is the complex variable (Ω = normalized digital frequency).

The inverse Z-Transform:
```
x[n] = (1/2πj) ∮_C X(z) · z^(n−1) dz
```

#### 1.3.2 Relationship Between Transforms

| Transform | Domain | Variable | Application |
|---|---|---|---|
| Fourier | Continuous time → Continuous freq | ω (real) | Analog spectral analysis |
| Laplace | Continuous time → Complex freq | s = σ + jω | Analog system analysis |
| DTFT | Discrete time → Continuous freq | Ω (real) | Sampled signal spectra |
| Z-Transform | Discrete time → Complex freq | z = re^(jΩ) | Digital system analysis |

The relationship between s-domain and z-domain:
```
z = e^(sT)    (exact mapping, where T = sampling period)
```

On the jω-axis: z = e^(jωT), which traces the unit circle |z| = 1.

| s-plane Region | z-plane Region | Stability |
|---|---|---|
| Left half-plane (σ < 0) | Inside unit circle (|z| < 1) | Stable |
| jω-axis (σ = 0) | Unit circle (|z| = 1) | Marginally stable |
| Right half-plane (σ > 0) | Outside unit circle (|z| > 1) | Unstable |

#### 1.3.3 Essential Z-Transform Pairs

| x[n] | X(z) | ROC | Application |
|---|---|---|---|
| δ[n] | 1 | All z | Unit impulse response |
| u[n] | z/(z−1) | |z| > 1 | DC offset, step input |
| aⁿ u[n] | z/(z−a) | |z| > |a| | Exponential decay |
| n·aⁿ u[n] | az/(z−a)² | |z| > |a| | Linear ramp |
| sin(Ω₀n) u[n] | z·sin(Ω₀)/(z²−2z·cos(Ω₀)+1) | |z| > 1 | Sinusoidal test signal |

#### 1.3.4 Digital Filter Design

Digital filters are central to modern mixed-signal PCB design, implemented in FPGAs and DSPs on the board.

##### FIR (Finite Impulse Response) Filters

Transfer function:
```
H(z) = Σ(k=0 to M) bₖ z^(−k) = b₀ + b₁z⁻¹ + b₂z⁻² + ... + bₘz⁻ᴹ
```

Properties:
- **Always stable** (no poles except at z = 0)
- **Linear phase** achievable (symmetric coefficients: bₖ = bₘ₋ₖ)
- Requires higher order than IIR for equivalent roll-off
- No feedback path → no limit cycle oscillation

**Application:** FIR equalization filters in FPGA-based high-speed serial transceivers (e.g., Xilinx GTY running at 32.75 Gbps for PCIe 5.0). The transmitter implements a 3-tap FIR pre-emphasis filter:

```
y[n] = c₋₁·x[n+1] + c₀·x[n] + c₁·x[n−1]
```

Typical coefficient values for 10-inch FR-4 trace at 12.5 Gbps:
```
c₋₁ = −0.1  (pre-cursor tap)
c₀  = 0.8   (main cursor)
c₁  = −0.1  (post-cursor tap)
```

These values are determined by channel loss characterization and are programmed via register writes to the transceiver IP.

##### IIR (Infinite Impulse Response) Filters

Transfer function:
```
H(z) = [Σ(k=0 to M) bₖ z^(−k)] / [1 + Σ(k=1 to N) aₖ z^(−k)]
```

Properties:
- Can be unstable (poles must be inside unit circle)
- Sharper roll-off for given order
- Cannot achieve perfectly linear phase
- Feedback path → potential limit cycle oscillation

**Application:** IIR filters model the continuous-time behavior of analog circuits (e.g., PLL loop filters on PCB). The bilinear transform maps an analog prototype H(s) to digital H(z):

```
s → (2/T) · (z−1)/(z+1)
```

This mapping preserves stability (LHP poles → inside unit circle) and is used extensively in SPICE-to-VHDL conversion for mixed-signal simulation.

#### 1.3.5 Application to High-Speed ADC/DAC Systems

In modern PCB designs featuring high-speed ADCs (e.g., Texas Instruments ADC12DJ5200 at 10.4 GSPS) and DACs (e.g., Analog Devices AD9164 at 12 GSPS), Z-transform analysis is essential for:

1. **Quantization noise analysis:** The quantization error e[n] has a uniform distribution with power spectral density:
   ```
   Sqq(f) = Δ²/(12·fs)   [V²/Hz]
   ```
   where Δ = V_FSR / 2^N is the LSB size.

2. **Noise shaping in ΔΣ ADCs:** The noise transfer function NTF(z) = (1 − z⁻¹)^L (Lth-order modulator) pushes quantization noise to higher frequencies:
   ```
   |NTF(e^(jΩ))| = |2 sin(Ω/2)|^L
   ```

3. **Reconstruction filter design:** DAC output spectra contain images at multiples of fs. The sinc roll-off of the zero-order hold gives:
   ```
   H_ZOH(f) = T · sinc(fT) · e^(−jπfT)
   ```
   A digital sinc⁻¹ compensation filter followed by an analog Butterworth or Chebyshev reconstruction filter removes these images.

4. **Sample-rate conversion:** Multirate DSP techniques (decimation, interpolation) use polyphase FIR filters analyzed in the z-domain.

---

### 1.4 Convolution

#### 1.4.1 Continuous-Time Convolution

For a Linear Time-Invariant (LTI) system with impulse response h(t), the output y(t) for any input x(t) is:

```
y(t) = x(t) * h(t) = ∫₋∞^∞ x(τ) · h(t − τ) dτ
```

**Physical interpretation:** The system's response to an arbitrary input is the weighted sum of all shifted impulse responses, where the weight at each time τ is the input amplitude x(τ).

Properties of convolution:

| Property | Expression | SI Application |
|---|---|---|
| Commutative | x * h = h * x | Order of cascaded networks doesn't matter |
| Associative | (x * h₁) * h₂ = x * (h₁ * h₂) | Cascade analysis of trace + via + connector |
| Distributive | x * (h₁ + h₂) = x * h₁ + x * h₂ | Superposition of multiple paths |
| Identity | x * δ = x | Ideal (lossless) channel |
| Time shift | x(t) * δ(t−t₀) = x(t−t₀) | Pure delay (ideal transmission line) |

#### 1.4.2 Convolution in Frequency Domain

The convolution theorem converts the integral into simple multiplication:

```
y(t) = x(t) * h(t)  ↔  Y(ω) = X(ω) · H(ω)
```

This is the foundation of **frequency-domain channel simulation**:

1. Compute FFT of input signal: X(f) = FFT{x(t)}
2. Multiply by channel transfer function: Y(f) = X(f) · H(f)
3. Compute IFFT to get output: y(t) = IFFT{Y(f)}

This approach is vastly faster than time-domain convolution for long impulse responses and is used by tools like Keysight ADS, Cadence Sigrity, and Ansys HFSS.

#### 1.4.3 Reflection in Transmission Lines

When a signal propagates along a transmission line with impedance discontinuities, the reflected wave is the convolution of the incident wave with the reflection impulse response:

```
V_reflected(t) = V_incident(t) * Γ(t)
```

For a single discontinuity (e.g., a via stub), Γ(t) is a delayed and scaled version of the impulse:
```
Γ(t) = Γ₀ · δ(t − 2td)
```

For distributed discontinuities (e.g., a non-uniform trace), Γ(t) becomes a continuous function that must be computed numerically.

##### Numerical Example: Via Stub Reflection

Consider a 10-mil via stub (typical in a 12-layer PCB where signal transitions from layer 3 to layer 10):

```
Via stub length:     L_stub = 40 mil = 1.016 mm
Stub propagation:    td_stub ≈ L_stub/(c/√εr) ≈ 1.016mm/(3×10⁸/√4.2) = 7.0 ps (one way)
Stub resonance:      f_res = c/(4·L_stub·√εr) = 3×10⁸/(4×1.016×10⁻³×√4.2) = 36.1 GHz
```

At f_res = 36.1 GHz, the stub acts as a quarter-wave resonator creating a complete null in the transmission. For 28 Gbps NRZ signals (with spectral content to ~28 GHz), this stub must be back-drilled to ≤5 mil residual length, pushing f_res above 100 GHz.

#### 1.4.4 Deconvolution for TDR Analysis

Time Domain Reflectometry (TDR) sends a step signal v_step(t) into a transmission line and measures the reflected waveform v_TDR(t). The impedance profile Z(x) along the line is extracted via deconvolution:

```
Γ(t) = v_TDR(t) ⊘ v_step(t)
```

where ⊘ denotes deconvolution (inverse convolution).

In the frequency domain:
```
Γ(f) = V_TDR(f) / V_step(f)
```

**Challenge:** Division in frequency domain amplifies noise at frequencies where V_step(f) is small. Solutions include:

1. **Wiener deconvolution:** Γ̂(f) = V_TDR(f) · V*_step(f) / (|V_step(f)|² + SNR⁻¹)
2. **Regularization:** Add a small constant ε to the denominator
3. **Windowing:** Apply a low-pass window to suppress high-frequency noise

Modern TDR instruments (e.g., Tektronix DSA8300 with 80E10B module, 12 ps rise time) implement these deconvolution algorithms internally to achieve spatial resolution of ~1.8 mm in FR-4.

---

### 1.5 Complex Impedance

#### 1.5.1 Impedance of Basic Elements

In the phasor (frequency) domain, the impedance of each passive element is:

```
Resistor:    Z_R = R                    (real, frequency-independent)
Inductor:    Z_L = jωL = j2πfL         (imaginary, increases with frequency)
Capacitor:   Z_C = 1/(jωC) = −j/(2πfC) (imaginary, decreases with frequency)
```

General series impedance:
```
Z = R + jωL + 1/(jωC)
```

The magnitude and phase:
```
|Z| = √(R² + (ωL − 1/(ωC))²)
∠Z = arctan((ωL − 1/(ωC)) / R)
```

#### 1.5.2 Resonance Condition

At resonance, the inductive and capacitive reactances cancel:

```
ωL = 1/(ωC)
```

Solving for the resonant angular frequency:
```
ωr = 1/√(LC)
fr = 1/(2π√(LC))
```

At resonance:
- Series RLC: Z = R (minimum impedance, maximum current)
- Parallel RLC: Z = L/(RC) (maximum impedance, minimum current)

##### Practical Example: MLCC Capacitor Self-Resonance

A 100 nF 0402 MLCC capacitor (e.g., Murata GRM155R71C104KA88) has:
- Capacitance: C = 100 nF
- ESR: R ≈ 15 mΩ (at SRF)
- ESL: L ≈ 0.45 nH (0402 package)

```
SRF = 1/(2π√(0.45 nH × 100 nF)) = 1/(2π√(4.5×10⁻¹⁷))
    = 1/(2π × 6.71×10⁻⁹) = 23.7 MHz
```

Below SRF: capacitor behaves capacitively (impedance decreases with frequency)
At SRF: impedance = ESR = 15 mΩ (minimum)
Above SRF: capacitor behaves inductively (impedance increases with frequency)

This is why PDN decoupling requires **multiple capacitor values**: large values (10 μF, 4.7 μF) for low-frequency decoupling (100 kHz–1 MHz), medium values (100 nF, 10 nF) for mid-frequency (1 MHz–100 MHz), and small values (100 pF, 10 pF) for high-frequency (>100 MHz).

#### 1.5.3 Quality Factor (Q)

The quality factor quantifies the sharpness of resonance (ratio of energy stored to energy dissipated per cycle):

```
Q = ωr × (Peak energy stored) / (Average power dissipated)
```

For a series RLC circuit:
```
Q = ωrL/R = 1/(ωrCR) = (1/R)√(L/C)
```

For a parallel RLC circuit:
```
Q = R/(ωrL) = ωrCR = R√(C/L)
```

Alternative bandwidth definition:
```
Q = fr/BW₃dB = fr/(f₂ − f₁)
```

where f₁ and f₂ are the half-power frequencies.

**PCB design implications:**

| Q Value | Behavior | PCB Context |
|---|---|---|
| Q < 0.5 | Overdamped | Intentionally damped termination networks |
| Q = 0.707 | Maximally flat (Butterworth) | Ideal PDN impedance profile |
| Q = 1 | Underdamped, ~16% overshoot | Moderate ringing on signal traces |
| Q > 5 | Highly resonant | PDN anti-resonance peaks, EMI issues |
| Q > 50 | Very sharp resonance | Crystal oscillator, SAW filter |

#### 1.5.4 Smith Chart Representation

The Smith chart is a graphical tool mapping complex impedance to reflection coefficient:

```
Γ = (Z − Z₀) / (Z + Z₀)
```

where Z₀ is the reference impedance (typically 50 Ω).

Key Smith chart features:

| Location on Chart | Γ Value | Impedance | Physical Meaning |
|---|---|---|---|
| Center | 0 | Z₀ (50 Ω) | Perfect match |
| Right edge | +1 | Open circuit (∞) | Unterminated trace |
| Left edge | −1 | Short circuit (0) | Grounded trace |
| Top half | Im(Γ) > 0 | Inductive | Via, bondwire, trace inductance |
| Bottom half | Im(Γ) < 0 | Capacitive | Pad, plane capacitance |
| Unit circle | |Γ| = 1 | Purely reactive | Lossless LC elements |

**Impedance transformation along a transmission line:**

```
Z_in = Z₀ · (Z_L + jZ₀ tan(βl)) / (Z₀ + jZ_L tan(βl))
```

where l is the line length and β = 2π/λ is the phase constant. On the Smith chart, this corresponds to rotating clockwise by an angle 2βl from the load impedance point.

**Practical application:** When designing a 50 Ω microstrip trace that connects to a QFN package pad (which has capacitive impedance due to pad parasitics ~0.3 pF), the Smith chart shows how the impedance transforms along the trace length. If the trace length is λ/4 at the signal frequency, the capacitive load transforms to an inductive input impedance—potentially creating a resonance issue.

#### 1.5.5 Impedance Matching Techniques

| Technique | Application | Bandwidth | Complexity |
|---|---|---|---|
| Series resistor | Source termination | DC to moderate | Very low |
| Parallel resistor | End termination | DC to high | Low |
| L-network (L+C) | Narrowband RF matching | Narrow | Low |
| Pi-network | Wider band RF matching | Moderate | Medium |
| T-network | Wider band RF matching | Moderate | Medium |
| Transformer | Broadband impedance scaling | Wide | Medium |
| Tapered transmission line | Ultra-wideband matching | Very wide | High |
| Quarter-wave transformer | Narrowband, single frequency | Narrow | Low (geometry only) |

---

### 1.6 S-Parameters (Scattering Parameters)

#### 1.6.1 Definition and Physical Meaning

S-parameters describe the behavior of an N-port network in terms of incident and reflected power waves. For an N-port network:

```
b = S · a
```

where:
- a = [a₁, a₂, ..., aₙ]ᵀ are the incident wave amplitudes
- b = [b₁, b₂, ..., bₙ]ᵀ are the reflected/transmitted wave amplitudes
- S is the N×N scattering matrix

The normalized waves are defined as:
```
aᵢ = (Vᵢ + Z₀·Iᵢ) / (2√(Re{Z₀}))
bᵢ = (Vᵢ − Z₀*·Iᵢ) / (2√(Re{Z₀}))
```

For a 2-port network:
```
[b₁]   [S₁₁  S₁₂] [a₁]
[b₂] = [S₂₁  S₂₂] [a₂]
```

#### 1.6.2 Physical Interpretation of 2-Port S-Parameters

| Parameter | Formula | Name | Physical Meaning | Typical PCB Spec |
|---|---|---|---|---|
| S₁₁ | b₁/a₁ (a₂=0) | Input return loss | Reflection at port 1 | < −15 dB for connectors |
| S₂₁ | b₂/a₁ (a₂=0) | Forward transmission | Insertion loss/gain | > −3 dB at Nyquist freq |
| S₁₂ | b₁/a₂ (a₁=0) | Reverse transmission | Reverse isolation | < −20 dB for directional couplers |
| S₂₂ | b₂/a₂ (a₁=0) | Output return loss | Reflection at port 2 | < −15 dB for connectors |

**Return loss** (positive dB convention):
```
RL = −20 log₁₀|S₁₁|  [dB]
```

**Insertion loss** (positive dB convention):
```
IL = −20 log₁₀|S₂₁|  [dB]
```

**VSWR** (Voltage Standing Wave Ratio):
```
VSWR = (1 + |S₁₁|) / (1 − |S₁₁|)
```

| VSWR | |S₁₁| | Return Loss (dB) | % Power Reflected |
|---|---|---|---|
| 1.0 | 0.000 | ∞ | 0% |
| 1.2 | 0.091 | 20.8 | 0.83% |
| 1.5 | 0.200 | 14.0 | 4.0% |
| 2.0 | 0.333 | 9.5 | 11.1% |
| 3.0 | 0.500 | 6.0 | 25.0% |
| ∞ | 1.000 | 0.0 | 100% |

#### 1.6.3 S-Parameter Properties

**Reciprocity (passive networks):** S₁₂ = S₂₁ (and generally Sᵢⱼ = Sⱼᵢ)

**Unitarity (lossless networks):** Sᴴ · S = I (the S-matrix is unitary)
- This means: |S₁₁|² + |S₂₁|² = 1 for a lossless 2-port
- All incident power is either reflected or transmitted

**Lossy networks:** |S₁₁|² + |S₂₁|² < 1 (some power is dissipated)

#### 1.6.4 Mixed-Mode S-Parameters

For differential signaling (the dominant signaling mode in modern high-speed design: USB, PCIe, Ethernet), mixed-mode S-parameters decompose the 4-port response into differential (D) and common-mode (C) behaviors:

```
[b_d1]   [SDD11  SDD12  SDC11  SDC12] [a_d1]
[b_d2] = [SDD21  SDD22  SDC21  SDC22] [a_d2]
[b_c1]   [SCD11  SCD12  SCC11  SCC12] [a_c1]
[b_c2]   [SCD21  SCD22  SCC21  SCC22] [a_c2]
```

| Parameter | Description | Design Target |
|---|---|---|
| SDD21 | Differential insertion loss | Per IEEE/ANSI specification |
| SDD11 | Differential return loss | < −10 dB typically |
| SCC21 | Common-mode insertion loss | As low as possible |
| SCC11 | Common-mode return loss | < −10 dB |
| SDC21 | Differential to common-mode conversion (EMI) | < −30 dB (critical for EMI) |
| SCD21 | Common-mode to differential conversion (noise susceptibility) | < −30 dB |

**Mode conversion** (SDC and SCD) occurs due to:
- Length mismatch between P and N traces (intra-pair skew)
- Asymmetric routing near reference plane edges
- Different via pad sizes for P and N
- Asymmetric component pin placement

**IPC-TM-650 2.5.5.12** specifies measurement methods for differential impedance and mixed-mode S-parameters.

#### 1.6.5 Conversion Between Network Parameters

| From → To | S → Z | S → Y |
|---|---|---|
| Formula (2-port) | Z = Z₀(I + S)(I − S)⁻¹ | Y = (1/Z₀)(I − S)(I + S)⁻¹ |

**ABCD (Transmission) Parameters** — useful for cascading networks:

```
[V₁]   [A  B] [V₂]
[I₁] = [C  D] [I₂]
```

For cascaded networks: [ABCD]_total = [ABCD]₁ · [ABCD]₂ · ... · [ABCD]ₙ

**Conversion from S to ABCD:**
```
A = ((1+S₁₁)(1−S₂₂) + S₁₂S₂₁) / (2S₂₁)
B = Z₀ · ((1+S₁₁)(1+S₂₂) − S₁₂S₂₁) / (2S₂₁)
C = (1/Z₀) · ((1−S₁₁)(1−S₂₂) − S₁₂S₂₁) / (2S₂₁)
D = ((1−S₁₁)(1+S₂₂) + S₁₂S₂₁) / (2S₂₁)
```

This conversion is implemented in tools like Keysight ADS, MATLAB RF Toolbox, and scikit-rf (Python).

#### 1.6.6 VNA Measurement and Calibration

**Vector Network Analyzer (VNA)** measures S-parameters by:
1. Generating a swept-frequency RF signal (source)
2. Measuring reflected (S₁₁) and transmitted (S₂₁) waves
3. Computing magnitude and phase at each frequency point

Common VNA instruments for PCB/SI work:

| Instrument | Frequency Range | Dynamic Range | Ports | Typical Use |
|---|---|---|---|---|
| Keysight E5071C ENA | 9 kHz – 8.5 GHz | 123 dB | 2 or 4 | General PCB SI |
| Keysight N5227B PNA | 10 MHz – 67 GHz | 122 dB | 2 or 4 | High-speed serial links |
| Rohde & Schwarz ZNB40 | 100 kHz – 40 GHz | 130 dB | 2 or 4 | Backplane, connector |
| Copper Mountain TR1300/1 | 300 kHz – 1.3 GHz | 100 dB | 2 | Low-cost lab use |

##### TRL Calibration (Thru-Reflect-Line)

TRL calibration is preferred for PCB measurements because it uses PCB-based standards rather than coaxial standards, removing the effects of connectors and launches:

**Thru:** Direct connection of port 1 to port 2 (zero-length or known-length trace)
```
[S]_thru = [0  e^(−γl_T); e^(−γl_T)  0]  (for zero-length: [0 1; 1 0])
```

**Reflect:** Known reflection at each port (open or short)
```
Γ_reflect = ±1 (sign must be known, magnitude need not be exact)
```

**Line:** A transmission line of known length (different from Thru by λ/4 ± 90° at center frequency)
```
Phase difference between Line and Thru: 20° ≤ Δφ ≤ 160°
```

The TRL calibration algorithm solves for the error model parameters (12 error terms for 2-port) and de-embeds the fixture/launch effects.

**Bandwidth limitation:** The Line standard has a usable bandwidth of approximately 8:1 frequency ratio. For wider bandwidth, multiple Line standards or multiline TRL (e.g., Keysight's implementation) are used.

**Alternative calibration methods:**
- SOLT (Short-Open-Load-Thru): Uses coaxial standards, simpler but less accurate for PCB
- LRM (Line-Reflect-Match): Good for on-wafer probing
- Unknown Thru: Only requires approximate knowledge of the thru connection
- AFR (Automatic Fixture Removal): Algorithmic de-embedding used by Keysight and Molex

---

## 2. Electromagnetic Mathematics — Fields, Waves & Transmission

Every trace on a PCB is a transmission line. Every via is a waveguide transition. Every plane pair is a parallel-plate resonator. Understanding electromagnetic field theory is not optional for modern PCB design—it is essential. This section provides the mathematical framework for analyzing electromagnetic phenomena in PCB and IC packaging.

---

### 2.1 Maxwell's Equations

#### 2.1.1 Differential Form

Maxwell's equations in their differential (point) form are the fundamental laws governing all electromagnetic phenomena:

**1. Gauss's Law for Electric Fields:**
```
∇ · D = ρ_v
```
- The divergence of the electric flux density D equals the volume charge density ρ_v
- Sources of D-field lines are electric charges
- Integral form: ∮_S D · dS = Q_enc (total charge enclosed)

**2. Gauss's Law for Magnetic Fields:**
```
∇ · B = 0
```
- The divergence of the magnetic flux density B is always zero
- No magnetic monopoles exist; B-field lines always form closed loops
- Integral form: ∮_S B · dS = 0

**3. Faraday's Law of Induction:**
```
∇ × E = −∂B/∂t
```
- A time-varying magnetic field creates a circulating electric field
- Basis for inductors, transformers, and electromagnetic interference
- Integral form: ∮_C E · dl = −d/dt ∫_S B · dS = −dΦ_B/dt

**4. Ampère's Law (with Maxwell's correction):**
```
∇ × H = J + ∂D/∂t
```
- Circulating magnetic field is created by conduction current J and displacement current ∂D/∂t
- Maxwell's addition of ∂D/∂t unified electricity and magnetism and predicted electromagnetic waves
- Integral form: ∮_C H · dl = I_enc + d/dt ∫_S D · dS

where:
```
E = Electric field intensity [V/m]
H = Magnetic field intensity [A/m]
D = Electric flux density [C/m²]
B = Magnetic flux density [T or Wb/m²]
J = Current density [A/m²]
ρ_v = Volume charge density [C/m³]
```

#### 2.1.2 Constitutive Relations

The material properties link D to E and B to H:

```
D = ε₀εᵣE = εE        (permittivity)
B = μ₀μᵣH = μH        (permeability)
J = σE                 (Ohm's law, microscopic form)
```

where:
- ε₀ = 8.854 × 10⁻¹² F/m (permittivity of free space)
- μ₀ = 4π × 10⁻⁷ H/m (permeability of free space)
- εᵣ = relative permittivity (dielectric constant)
- μᵣ = relative permeability (≈ 1 for PCB materials)
- σ = conductivity [S/m]

**PCB material properties:**

| Material | εᵣ (at 1 GHz) | tan δ (at 1 GHz) | σ (S/m) | Application |
|---|---|---|---|---|
| FR-4 (standard) | 4.2–4.5 | 0.020–0.025 | — | Consumer electronics |
| FR-4 (mid-loss) | 4.0–4.2 | 0.010–0.015 | — | Networking, servers |
| Megtron 6 (Panasonic) | 3.71 | 0.004 | — | 25+ Gbps serial links |
| Megtron 7 (Panasonic) | 3.37 | 0.002 | — | 56+ Gbps serial links |
| Rogers RO4350B | 3.66 | 0.004 | — | RF, microwave |
| Rogers RT/duroid 5880 | 2.20 | 0.0009 | — | High-frequency RF |
| Copper (annealed) | — | — | 5.8 × 10⁷ | Traces, planes |
| Solder (SAC305) | — | — | 7.0 × 10⁶ | BGA balls, joints |

#### 2.1.3 Wave Equation Derivation

Starting from Maxwell's equations in a source-free (ρ_v = 0, J = 0), linear, homogeneous, isotropic medium:

Take the curl of Faraday's law:
```
∇ × (∇ × E) = −∂/∂t (∇ × B) = −μ ∂/∂t (∇ × H)
```

Substitute Ampère's law (∇ × H = ε ∂E/∂t):
```
∇ × (∇ × E) = −με ∂²E/∂t²
```

Using the vector identity ∇ × (∇ × E) = ∇(∇ · E) − ∇²E and noting ∇ · E = 0:
```
∇²E = με ∂²E/∂t²
```

Similarly for H:
```
∇²H = με ∂²H/∂t²
```

These are the **vector wave equations**. The phase velocity of the wave is:
```
v = 1/√(με) = c/√(εᵣμᵣ) = c/√εᵣ  (for non-magnetic materials)
```

where c = 1/√(μ₀ε₀) = 2.998 × 10⁸ m/s.

In FR-4 (εᵣ ≈ 4.2):
```
v = c/√4.2 = 3×10⁸/2.049 = 1.464 × 10⁸ m/s ≈ 5.84 in/ns ≈ 148 mm/ns
```

This means a signal travels approximately **6 inches per nanosecond** in FR-4—a fundamental number for PCB timing analysis.

#### 2.1.4 Plane Wave Solutions

For a uniform plane wave propagating in the +z direction:

```
E(z,t) = E₀ cos(ωt − βz) x̂
H(z,t) = (E₀/η) cos(ωt − βz) ŷ
```

where:
- β = ω√(με) = ω/v = 2π/λ is the phase constant
- η = √(μ/ε) is the intrinsic impedance of the medium
- η₀ = √(μ₀/ε₀) = 377 Ω (free space)

In phasor notation:
```
Ẽ(z) = E₀ e^(−jβz) x̂
H̃(z) = (E₀/η) e^(−jβz) ŷ
```

For a lossy medium (σ ≠ 0), the propagation constant becomes complex:
```
γ = α + jβ = jω√(με) · √(1 − jσ/(ωε))
```

where α is the attenuation constant [Np/m] and β is the phase constant [rad/m].

#### 2.1.5 Poynting Vector

The instantaneous power flow density is given by the Poynting vector:
```
S = E × H    [W/m²]
```

The time-averaged power density:
```
S_avg = (1/2) Re{Ẽ × H̃*}
```

For a plane wave:
```
S_avg = (|E₀|²)/(2η) ẑ    [W/m²]
```

**Application:** The Poynting vector determines radiated power from PCB structures (edge radiation from microstrip, via fence radiation, connector launch radiation). EMC analysis uses the Poynting vector to compute total radiated power (TRP) and compare against FCC Part 15 Class B limits.

#### 2.1.6 Boundary Conditions

At the interface between two media (medium 1 and medium 2):

| Boundary Condition | Equation | Physical Meaning |
|---|---|---|
| Tangential E continuous | n̂ × (E₂ − E₁) = 0 | E_t is continuous across boundary |
| Normal D discontinuous | n̂ · (D₂ − D₁) = ρ_s | Normal D jumps by surface charge density |
| Tangential H discontinuous | n̂ × (H₂ − H₁) = J_s | Tangential H jumps by surface current |
| Normal B continuous | n̂ · (B₂ − B₁) = 0 | Normal B is continuous across boundary |

**At a perfect conductor surface** (σ → ∞):
```
E_tangential = 0     (conductor is equipotential)
H_tangential = J_s   (surface current supports magnetic field)
D_normal = ρ_s       (surface charge on conductor)
B_normal = 0         (no magnetic flux enters conductor)
```

These boundary conditions are critical for understanding:
- Signal current flow on trace surfaces (skin effect)
- Return current on reference plane surfaces
- Shielding effectiveness of copper pours and cages
- Cavity resonances between power/ground plane pairs

---

### 2.2 Transmission Line Equations

#### 2.2.1 Telegrapher's Equations

A transmission line is modeled as a distributed circuit with per-unit-length parameters:
- R = series resistance per unit length [Ω/m]
- L = series inductance per unit length [H/m]
- G = shunt conductance per unit length [S/m]
- C = shunt capacitance per unit length [F/m]

Applying KVL and KCL to an infinitesimal section Δz yields the **Telegrapher's equations**:

**Time domain:**
```
∂V(z,t)/∂z = −R·I(z,t) − L·∂I(z,t)/∂t
∂I(z,t)/∂z = −G·V(z,t) − C·∂V(z,t)/∂t
```

**Frequency domain (phasor):**
```
dV(z)/dz = −(R + jωL)·I(z)
dI(z)/dz = −(G + jωC)·V(z)
```

Combining these by differentiating and substituting:
```
d²V(z)/dz² = (R + jωL)(G + jωC)·V(z) = γ²·V(z)
d²I(z)/dz² = γ²·I(z)
```

These are second-order ODEs with solutions:
```
V(z) = V₊ e^(−γz) + V₋ e^(+γz)
I(z) = (V₊/Z₀) e^(−γz) − (V₋/Z₀) e^(+γz)
```

where:
- V₊ e^(−γz): forward-traveling wave
- V₋ e^(+γz): backward-traveling wave (reflection)

#### 2.2.2 Propagation Constant

```
γ = α + jβ = √((R + jωL)(G + jωC))
```

**Attenuation constant** α [Np/m or dB/m]:
- Conductor loss: αc ≈ R/(2Z₀) [for low-loss lines]
- Dielectric loss: αd ≈ (G·Z₀)/2 = (πf√εᵣ · tan δ)/c

**Phase constant** β [rad/m]:
```
β = ω√(LC) = ω/vp = 2π/λ
```

**Phase velocity:**
```
vp = ω/β = 1/√(LC) = c/√(εeff)
```

**Group velocity** (velocity of energy/information):
```
vg = dω/dβ
```

For a dispersive medium: vg ≠ vp (the signal envelope travels at a different speed than the carrier). This occurs in microstrip lines where εeff varies with frequency, causing signal distortion at high data rates.

**Wavelength:**
```
λ = 2π/β = vp/f
```

At 10 GHz in FR-4 (εeff ≈ 3.3 for microstrip):
```
λ = c/(f·√εeff) = 3×10⁸/(10×10⁹ × √3.3) = 16.5 mm
```

The "electrically short" rule of thumb: a trace is considered electrically short (lumped element) if its length l < λ/10. At 10 GHz, this is l < 1.65 mm—meaning virtually every trace on a modern high-speed PCB must be treated as a transmission line.

#### 2.2.3 Lossless vs Lossy Analysis

| Parameter | Lossless (R=0, G=0) | Low-Loss Approximation | General Lossy |
|---|---|---|---|
| γ | jω√(LC) | (R/(2Z₀) + GZ₀/2) + jω√(LC) | √((R+jωL)(G+jωC)) |
| Z₀ | √(L/C) (real) | √(L/C) · (1 − j(R/(2ωL) − G/(2ωC))) | √((R+jωL)/(G+jωC)) |
| vp | 1/√(LC) (constant) | ≈ 1/√(LC) | ω/Im{γ} (frequency-dependent) |
| α | 0 | R/(2Z₀) + GZ₀/2 | Re{γ} |

**Practical note:** For PCB traces operating below 5 GHz, the low-loss approximation is typically adequate. Above 5 GHz, frequency-dependent loss (skin effect for R(f), dielectric loss for G(f)) must be modeled accurately. Tools like Ansys HFSS, Cadence Sigrity, and Keysight ADS use full lossy models with causal dielectric models (Djordjevic-Sarkar wide-band Debye model).

#### 2.2.4 RLGC Extraction from Physical Geometry

The per-unit-length RLGC parameters are determined by the cross-sectional geometry of the transmission line:

**For Microstrip** (trace width W, height h above ground plane, trace thickness t):

Inductance per unit length:
```
L = (μ₀/(2π)) · ln(2h/w_eff)    [H/m] (approximate for w/h < 1)
```

Capacitance per unit length:
```
C = εeff · ε₀ / (Z₀_vacuum / (c₀))    or    C = ε₀εeff · w_eff / h    [F/m] (for w/h > 1)
```

Resistance per unit length (DC + AC):
```
R_dc = ρ/(W·t)    [Ω/m]
R_ac(f) = ρ/(W·δ) = √(πfμρ)/W    [Ω/m] (for f >> f_skin)
```

where f_skin = ρ/(πμt²) is the frequency at which skin depth equals trace thickness.

Conductance per unit length:
```
G = 2πfC · tan δ    [S/m]
```

**For a 5 mil wide, 0.7 mil thick copper trace, 4 mil above ground, εᵣ = 4.2:**
```
Approximate Z₀ ≈ 50 Ω (typical target)
L ≈ 350 nH/m
C ≈ 140 pF/m
R_dc ≈ 14.3 Ω/m
R_ac at 1 GHz ≈ 32 Ω/m
G at 1 GHz (tan δ = 0.02) ≈ 0.018 S/m
```

Modern field solvers (Ansys Q3D, Cadence Clarity 3D Solver, Siemens HyperLynx) extract RLGC parameters directly from 2D cross-section or 3D geometry models with much higher accuracy than closed-form formulas.

---

### 2.3 Characteristic Impedance

#### 2.3.1 General Definition

```
Z₀ = √((R + jωL) / (G + jωC))
```

For a lossless line (R = 0, G = 0):
```
Z₀ = √(L/C)    [purely real]
```

#### 2.3.2 Microstrip Impedance (Hammerstad-Jensen Formula)

The Hammerstad-Jensen closed-form expressions (IPC-2141A referenced) for microstrip impedance:

**Effective dielectric constant:**
```
εeff = (εᵣ + 1)/2 + ((εᵣ − 1)/2) · (1 + 12h/W)^(−0.5)    for W/h ≥ 1
εeff = (εᵣ + 1)/2 + ((εᵣ − 1)/2) · [(1 + 12h/W)^(−0.5) + 0.04(1 − W/h)²]    for W/h < 1
```

**Characteristic impedance:**
```
For W/h ≤ 1:
Z₀ = (60/√εeff) · ln(8h/W + W/(4h))

For W/h > 1:
Z₀ = (120π/(√εeff)) / [W/h + 1.393 + 0.667·ln(W/h + 1.444)]
```

##### Numerical Example: 50 Ω Microstrip Design

Given: εᵣ = 4.2 (FR-4), h = 4 mil (dielectric thickness)

Target: Z₀ = 50 Ω

**Iteration 1:** Try W = 7 mil (W/h = 1.75 > 1):
```
εeff = (4.2 + 1)/2 + ((4.2 − 1)/2) · (1 + 12 × 4/7)^(−0.5)
     = 2.6 + 1.6 · (1 + 6.857)^(−0.5)
     = 2.6 + 1.6 · (7.857)^(−0.5)
     = 2.6 + 1.6 · 0.3568
     = 2.6 + 0.571 = 3.171

Z₀ = (120π / √3.171) / [7/4 + 1.393 + 0.667·ln(7/4 + 1.444)]
   = (376.99 / 1.781) / [1.75 + 1.393 + 0.667·ln(3.194)]
   = 211.7 / [1.75 + 1.393 + 0.667 × 1.161]
   = 211.7 / [1.75 + 1.393 + 0.774]
   = 211.7 / 3.917
   = 54.0 Ω
```

**Iteration 2:** Try W = 7.5 mil:
```
εeff ≈ 3.21  (recalculated)
Z₀ ≈ 50.3 Ω  ✓
```

So a **7.5 mil wide trace on 4 mil FR-4 (εᵣ = 4.2) gives approximately 50 Ω microstrip impedance**. This matches typical PCB fabrication stack-up design targets.

**Accuracy:** Hammerstad-Jensen formulas are accurate to within ~1% for the impedance calculation. For production PCBs, 2D field solvers (Polar Instruments Si9000, Cadence PowerSI) provide ±0.5 Ω accuracy.

#### 2.3.3 Stripline Impedance Formula

For a centered stripline (trace of width W centered between two ground planes separated by distance b, trace thickness t):

```
Z₀ = (60/√εᵣ) · ln(4b / (π · d_e))
```

where the effective trace diameter d_e accounts for width and thickness:
```
d_e = 0.67 · W · (0.8 + t/W)    for W/(b−t) < 0.35
```

More accurate formula (Cohn):
```
Z₀ = (30π/√εᵣ) · (b − t) / (W_eff + 0.441·(b − t))    for W/(b−t) > 0.35
```

where W_eff = W + Δt with Δt = (t/π)(1 + ln(4πW/t)) being the effective width increase due to fringing.

**Key advantage of stripline:** εeff = εᵣ (no air/dielectric boundary), so the propagation velocity is constant and there is no dispersion. This makes stripline preferred for high-speed clocks and timing-critical signals.

#### 2.3.4 Coplanar Waveguide (CPW) Impedance

For a coplanar waveguide with ground (CPWG), the impedance depends on the trace width W, gap S between trace and coplanar ground, and height h above the bottom ground plane:

```
Z₀ = (30π / √εeff) · K(k') / K(k)
```

where:
- K(k) is the complete elliptic integral of the first kind
- k = W / (W + 2S)
- k' = √(1 − k²)
- εeff depends on both h and the CPW geometry

CPW is increasingly used in mmWave PCB designs (5G at 28 GHz and 39 GHz) because the impedance is less sensitive to dielectric thickness variations and offers better high-frequency performance.

#### 2.3.5 Impedance Calculator Comparison

| Method | Accuracy | Speed | 3D Effects | Frequency Dependence |
|---|---|---|---|---|
| Closed-form (Hammerstad-Jensen) | ±1–3% | Instantaneous | No | Limited |
| 2D Field Solver (Si9000, Polar) | ±0.5% | Seconds | Partial (fringing) | Basic |
| 2.5D Solver (Cadence PowerSI) | ±0.2% | Minutes | Via/plane effects | Full |
| 3D Full-wave Solver (HFSS, CST) | ±0.1% | Hours | Complete | Full |

**IPC-2141A** provides guidelines for characteristic impedance design and specifies that PCB manufacturers must meet impedance tolerance of ±10% for standard and ±5% for controlled impedance boards, verified by TDR coupon testing per IPC-TM-650 2.5.5.7.

---

### 2.4 Skin Effect

#### 2.4.1 Skin Depth Derivation

Starting from Maxwell's equations in a good conductor (σ >> ωε):

The wave equation inside the conductor becomes:
```
∇²E = jωμσE
```

For a plane wave penetrating the conductor surface (z-direction into conductor):
```
d²E/dz² = jωμσ · E
```

Solution:
```
E(z) = E₀ · e^(−z/δ) · e^(−jz/δ)
```

where the **skin depth** δ is:
```
δ = √(2 / (ωμσ)) = √(2ρ / (ωμ)) = √(ρ / (πfμ))    [meters]
```

where ρ = 1/σ is the resistivity.

The current density decays exponentially:
```
J(z) = J₀ · e^(−z/δ) · e^(−jz/δ)
```

At z = δ: |J| = J₀/e ≈ 0.368·J₀ (37% of surface value)
At z = 3δ: |J| ≈ 0.050·J₀ (5% of surface value)
At z = 5δ: |J| ≈ 0.007·J₀ (0.7%, essentially zero)

#### 2.4.2 Skin Depth Values for Copper

For copper: ρ = 1.724 × 10⁻⁸ Ω·m, μ = μ₀ = 4π × 10⁻⁷ H/m:

```
δ_Cu = √(ρ / (πfμ₀)) = √(1.724×10⁻⁸ / (π·f·4π×10⁻⁷))
     = 66.1 / √f    [μm, with f in Hz]
     = 2.09 / √(f_GHz)    [μm, with f in GHz]
```

| Frequency | Skin Depth δ (μm) | Typical PCB Copper (1 oz = 35 μm) | Effect |
|---|---|---|---|
| 60 Hz | 8,530 | δ >> t | Uniform current, DC behavior |
| 1 kHz | 2,090 | δ >> t | Still essentially DC |
| 1 MHz | 66.1 | δ > t | Current starting to concentrate |
| 10 MHz | 20.9 | δ ≈ 0.6t | Noticeable skin effect |
| 100 MHz | 6.61 | δ ≈ 0.19t | Strong skin effect |
| 1 GHz | 2.09 | δ ≈ 0.06t | Current in thin surface layer |
| 10 GHz | 0.661 | δ ≈ 0.019t | Extreme skin effect |
| 100 GHz | 0.209 | δ ≈ 0.006t | Only surface atoms carry current |

#### 2.4.3 AC Resistance Increase

The AC resistance of a strip conductor (width W, thickness t):

**For f << f_skin** (where f_skin = ρ/(πμ₀t²)):
```
R_ac ≈ R_dc = ρ / (W·t)    [Ω/m]
```

**For f >> f_skin:**
```
R_ac = ρ / (W·δ) = √(πfμ₀ρ) / W    [Ω/m]
```

The ratio:
```
R_ac/R_dc = t / δ = t · √(πfμ₀/ρ)    (for t >> δ)
```

**Numerical example:** 5 mil (127 μm) wide, 1.4 mil (35 μm) thick copper trace at 5 GHz:
```
δ at 5 GHz = 2.09/√5 = 0.935 μm
R_dc = 1.724×10⁻⁸ / (127×10⁻⁶ × 35×10⁻⁶) = 3.88 Ω/m
R_ac = 1.724×10⁻⁸ / (127×10⁻⁶ × 0.935×10⁻⁶) = 145.1 Ω/m
R_ac/R_dc = 37.4×   (37× increase!)
```

This dramatic increase in resistance at high frequencies is a major contributor to insertion loss in PCB traces. It is why signal traces in high-speed designs must be wider (lower R_ac) and why surface roughness matters (see below).

#### 2.4.4 Surface Roughness Impact

Real copper on PCBs is not smooth. The copper foil manufacturing process (electrodeposition or rolling) creates surface roughness that increases AC resistance beyond the smooth-conductor skin effect prediction.

##### Hammerstad-Bekkadal Model

The simplest roughness correction multiplies the smooth-conductor loss by a factor K_SR:

```
K_SR = 1 + (2/π) · arctan(1.4 · (Δ/δ)²)
```

where Δ is the RMS surface roughness.

Range: 1 ≤ K_SR ≤ 2 (maximum 2× increase).

For standard ED copper foil: Δ ≈ 5–7 μm (Rz ≈ 10 μm)
For RTF (Reverse Treat Foil): Δ ≈ 2–3 μm (Rz ≈ 5 μm)
For HVLP (Hyper Very Low Profile): Δ ≈ 0.5–1.5 μm (Rz ≈ 2–3 μm)

**At 10 GHz (δ = 0.66 μm):**
```
Standard ED foil (Δ = 6 μm):   K_SR = 1 + (2/π)·arctan(1.4·(6/0.66)²) = 1 + 0.637·arctan(115.7) ≈ 2.0
HVLP foil (Δ = 1 μm):          K_SR = 1 + (2/π)·arctan(1.4·(1/0.66)²) = 1 + 0.637·arctan(3.21) ≈ 1.51
```

This shows that **standard copper foil nearly doubles the conductor loss at 10 GHz**, while HVLP foil adds only 51%. For 28 Gbps+ designs, HVLP copper (e.g., Mitsui BF-TZ-H, MLS SA-NPZ-H) is mandatory.

##### Huray Snowball Model (More Accurate)

The Huray model represents surface roughness as a distribution of copper spheres (snowball model):

```
K_Huray = 1 + (3/2) · S_r · [1 − e^(−1.6(δ/r)^0.7)]
```

where:
- S_r = N_sphere · (4πr²)/(W·unit length) is the roughness surface ratio
- r is the average sphere radius
- N_sphere is the number of spheres per unit area

The Huray model captures the frequency dependence more accurately than Hammerstad-Bekkadal and is implemented in most modern SI tools (Ansys HFSS, Cadence Sigrity, Keysight ADS).

#### 2.4.5 Proximity Effect in Differential Pairs

When two conductors carry current in opposite directions (differential pair), the mutual inductance between them causes current to concentrate on the facing edges. This **proximity effect** increases the effective resistance beyond what skin effect alone predicts.

For a differential pair with trace width W, separation S, and height h:

```
R_diff ≈ 2 · R_single · K_prox
```

where K_prox depends on the S/W and h/W ratios. For closely-spaced pairs (S < 2W):
```
K_prox ≈ 1.1 to 1.5  (typical range for PCB differential pairs)
```

This proximity effect also slightly reduces the differential impedance:
```
Z_diff = 2Z₀ · (1 − k_coupling)
```

where k_coupling increases as spacing S decreases. The coupling coefficient k is related to the odd-mode impedance: Z_odd = Z₀(1 − k), Z_even = Z₀(1 + k).

---

### 2.5 Return Current Path

#### 2.5.1 Image Plane Theory

For a microstrip transmission line, the return current flows on the ground plane directly beneath the signal trace. The electromagnetic field pattern is equivalent to two traces in free space: the actual trace and its **image** reflected through the ground plane.

The image current is:
- Equal in magnitude to the signal current
- Located at distance 2h below the signal trace (where h is the dielectric height)
- Flowing in the opposite direction

The inductance per unit length is determined by the signal-image pair:
```
L = (μ₀/π) · ln(2h/r_eff)    [H/m]
```

where r_eff is the effective radius of the trace.

#### 2.5.2 Current Follows Path of Least Inductance at High Frequency

This is one of the most important principles in PCB design, and it stems directly from electromagnetic theory:

**At DC (or low frequency f << f_transition):**
- Return current distributes to minimize resistance (I²R loss)
- Current spreads across the entire ground plane
- The resistance of the return path dominates

**At high frequency (f >> f_transition):**
- Return current concentrates directly beneath the signal trace
- Current follows the path of minimum loop inductance (minimum ½LI² energy storage)
- The return current density distribution mirrors the signal trace

The transition frequency is approximately:
```
f_transition ≈ R_plane / (2π · L_plane)
```

For a typical ground plane (copper, thickness = 1 oz):
```
f_transition ≈ 1–10 kHz (extremely low!)
```

This means that **for virtually all signal frequencies of interest (>100 kHz), the return current is concentrated directly under the signal trace**.

The return current density on the ground plane directly below a microstrip trace is approximately:
```
J_return(x) = (I / π) · h / (x² + h²)
```

where x is the lateral distance from the trace center and h is the dielectric height. This is a Lorentzian distribution with FWHM = 2h.

**Rule of thumb:** ~95% of the return current flows within ±3h of the trace center on the ground plane. For h = 4 mil, this means the return current is concentrated within ±12 mil (±0.3 mm) laterally.

#### 2.5.3 Ground Bounce Mechanism

Ground bounce occurs when transient currents through package lead inductance create voltage drops on the ground network:

```
V_bounce = L_eff · dI/dt
```

where L_eff is the effective ground inductance (package lead + via + plane) and dI/dt is the rate of current change during switching.

**Numerical example:** An FPGA with 200 I/Os switching simultaneously:
```
Per-pin switching current: ΔI = 10 mA
Rise time: tᵣ = 100 ps
dI/dt per pin = 10 mA / 100 ps = 10⁸ A/s
Total dI/dt = 200 × 10⁸ = 2 × 10¹⁰ A/s
Package ground inductance: L_pkg = 0.5 nH (BGA package)

V_bounce = 0.5 nH × 2 × 10¹⁰ = 10 V  (!!!)
```

This unacceptable result shows why modern BGAs require hundreds of ground balls and decoupling capacitors with low-inductance connections. The actual bounce is mitigated by:
1. Many parallel ground paths (N ground balls → L_eff = L_pkg/N)
2. On-die decoupling capacitance
3. Close placement of decoupling capacitors (< 1 mm from BGA edge)

#### 2.5.4 Split Plane Discontinuities and Slot Antenna Effect

When a signal trace crosses a gap (slot) in its reference plane, the return current cannot follow directly and must detour around the slot. This creates:

1. **Increased loop inductance:** The return current path lengthens, increasing L_loop
2. **Impedance discontinuity:** Z₀ changes at the slot, causing reflection
3. **Radiation:** The slot acts as a **slot antenna** (Babinet's principle), radiating energy

The radiated power from a slot antenna of length l_slot and width w_slot:
```
P_rad ∝ (V_slot)² · (l_slot/λ)² / (120π)
```

At frequencies where l_slot ≈ λ/2, the slot becomes a resonant antenna with maximum radiation—a severe EMI problem.

**Design rule:** Never route high-speed signals across split planes. If a signal must change reference planes, use a closely-spaced via pair (signal via + return via within 50 mil) and stitch the planes together with decoupling capacitors.

#### 2.5.5 Stitching Vias for Return Current

When a signal transitions between layers with different reference planes (e.g., from a trace referenced to plane L2 to a trace referenced to plane L5), the return current must also transition. **Stitching vias** (also called return vias or ground vias) provide this path:

**Placement rule:** Return via should be within 50 mil (1.27 mm) of the signal via, ideally within 20 mil (0.5 mm) for signals above 5 GHz.

**Via inductance:**
```
L_via ≈ (μ₀·h_via)/(2π) · [ln(2h_via/r_via) − 1]
```

For a typical via (h = 62 mil, r = 5 mil):
```
L_via ≈ (4π×10⁻⁷ × 1.575×10⁻³)/(2π) · [ln(2 × 62/5) − 1]
     ≈ 3.15 × 10⁻¹⁰ · [ln(24.8) − 1]
     ≈ 0.315 nH · [3.21 − 1]
     ≈ 0.696 nH
```

The impedance of this via at 5 GHz:
```
Z_via = 2πf × L_via = 2π × 5×10⁹ × 0.696×10⁻⁹ = 21.9 Ω
```

This significant impedance motivates the use of multiple return vias in parallel to reduce the effective inductance.

---

### 2.6 Crosstalk

#### 2.6.1 Coupling Mechanisms

Crosstalk between parallel PCB traces arises from two electromagnetic coupling mechanisms:

**Capacitive (electric field) coupling:**
```
I_cap = Cm · dV_aggressor/dt
```
where Cm is the mutual capacitance per unit length [F/m].

**Inductive (magnetic field) coupling:**
```
V_ind = Lm · dI_aggressor/dt
```
where Lm is the mutual inductance per unit length [H/m].

The total crosstalk is the superposition of both mechanisms.

#### 2.6.2 NEXT (Near-End Crosstalk) and FEXT (Far-End Crosstalk)

For two coupled transmission lines of length l, with per-unit-length mutual capacitance Cm and mutual inductance Lm:

**Backward Crosstalk Coefficient (Kb):**
```
Kb = (Cm/C + Lm/L) / 4 = (Cm · Z₀ / (2ε_eff·ε₀) + Lm / (2Z₀·μ₀)) / 4
```

Simplified for weak coupling:
```
Kb ≈ (1/4) · (Lm/L₀ + Cm/C₀)
```

where L₀ and C₀ are the self-inductance and self-capacitance per unit length.

**NEXT voltage** (at the near end, port 1 of victim):
```
V_NEXT = Kb · V_aggressor · [1 − e^(−2l/v·1/τ)]
```

For electrically short lines (l < vτ/2):
```
V_NEXT ≈ Kb · (2l/v) · dV_aggressor/dt · (1/4)
```

For electrically long lines, NEXT saturates at:
```
V_NEXT_max = Kb · V_aggressor
```

The saturation length (critical length):
```
l_sat = v · tᵣ / 2
```

For tᵣ = 100 ps in FR-4: l_sat = 1.464×10⁸ × 100×10⁻¹² / 2 = 7.3 mm ≈ 0.29 inch

**Forward Crosstalk Coefficient (Kf):**
```
Kf = (Cm/C − Lm/L) / 2
```

**FEXT voltage** (at the far end, port 2 of victim):
```
V_FEXT = Kf · l · dV_aggressor/dt
```

**Key difference between NEXT and FEXT:**
- NEXT saturates with length (constant amplitude for l > l_sat)
- FEXT grows linearly with coupled length (does not saturate)
- In microstrip: both capacitive and inductive crosstalk exist (Kf ≠ 0)
- In stripline: Kf ≈ 0 (capacitive and inductive coupling cancel in homogeneous medium)

| Property | NEXT | FEXT |
|---|---|---|
| Appears at | Near end of victim | Far end of victim |
| Duration | 2·td (round trip) | Same as aggressor edge |
| Length dependence | Saturates at l_sat | Grows linearly with l |
| Stripline | Non-zero (Kb > 0) | ≈ 0 (Kf ≈ 0) |
| Microstrip | Non-zero | Non-zero |
| Polarity | Same as aggressor edge | Opposite to aggressor edge (for typical Kf > 0) |

#### 2.6.3 Coupled Line Analysis

For a pair of coupled microstrip lines, the even-mode and odd-mode impedances are:

```
Z_even = Z₀ · (1 + k_L + k_C) / √((1 + k_L)(1 + k_C))
Z_odd  = Z₀ · (1 − k_L − k_C) / √((1 − k_L)(1 − k_C))
```

where k_L = Lm/L₀ and k_C = Cm/C₀ are the inductive and capacitive coupling coefficients.

The differential impedance:
```
Z_diff = 2 · Z_odd
```

The common-mode impedance:
```
Z_comm = Z_even / 2
```

**Design target:** For 100 Ω differential pairs (USB, PCIe, Ethernet), Z_odd must be 50 Ω, which requires careful selection of trace width, spacing, and dielectric height.

#### 2.6.4 Spacing Rules

**3W Rule:** Space traces center-to-center by 3× the trace width to reduce crosstalk by ~70% (approximately −10 dB NEXT reduction).

**5W Rule:** Space traces by 5W for ~90% crosstalk reduction (approximately −20 dB NEXT reduction). This is recommended for clock signals and reset lines.

**Quantitative analysis:** For two 5 mil microstrip traces, 4 mil above ground:

| Center-to-Center Spacing | Kb (NEXT) | Approximate Crosstalk |
|---|---|---|
| 7 mil (1.4W, edge-to-edge = 2 mil) | 0.08–0.12 | −18 to −22 dB |
| 10 mil (2W, edge-to-edge = 5 mil) | 0.04–0.06 | −24 to −28 dB |
| 15 mil (3W, edge-to-edge = 10 mil) | 0.01–0.02 | −34 to −40 dB |
| 25 mil (5W, edge-to-edge = 20 mil) | < 0.005 | > −46 dB |

**Guard traces:** A grounded guard trace between aggressor and victim can reduce crosstalk by an additional 10–20 dB if the guard trace is stitched to ground with vias every λ/10.

---

## 3. Statistics & Process Control — Yield, Quality & Reliability

Manufacturing is inherently statistical. No two PCBs or semiconductor devices are identical—variations in etching, plating, exposure, temperature, and material properties create distributions of outcomes. Statistical methods transform these variations from uncontrolled chaos into managed, predictable processes.

---

### 3.1 Yield Modelling

#### 3.1.1 Poisson Defect Model

The simplest yield model assumes defects are randomly distributed across the wafer/panel area with a uniform defect density D (defects/cm²). The probability of zero defects in a die/unit of area A is:

```
Y = e^(−AD)
```

**Derivation:** If defects follow a Poisson distribution with mean λ = AD:
```
P(k defects) = (λ^k · e^(−λ)) / k!
P(0 defects) = e^(−λ) = e^(−AD)
```

##### Numerical Example: Semiconductor Die Yield

A 200 mm² die on a process with D = 0.5 defects/cm²:
```
Y = e^(−2.0 × 0.5) = e^(−1.0) = 0.368 = 36.8%
```

If defect density improves to D = 0.1 defects/cm²:
```
Y = e^(−2.0 × 0.1) = e^(−0.2) = 0.819 = 81.9%
```

This shows why defect density reduction is the primary driver of semiconductor profitability—reducing D by 5× more than doubles the yield.

##### Numerical Example: PCB Panel Yield

A 18" × 24" PCB panel with 20 boards per panel, each board area = 20 in² ≈ 129 cm²:

For PCB manufacturing, typical defect densities:
```
Inner layer defects: D_inner ≈ 0.005–0.05 defects/cm² (depends on technology)
Outer layer defects: D_outer ≈ 0.01–0.1 defects/cm²
Via defects:         D_via ≈ 0.001–0.01 per via
```

For a board with D = 0.02 defects/cm²:
```
Y_board = e^(−129 × 0.02) = e^(−2.58) = 0.076 = 7.6%
```

This unrealistically low yield from the Poisson model demonstrates its limitation: the Poisson model assumes uniform defect density, which is pessimistic because real defects tend to **cluster**.

#### 3.1.2 Negative Binomial (Compound Poisson) Yield Model

Real defects cluster due to localized contamination, particle sources, or process excursions. The negative binomial model introduces a clustering parameter α:

```
Y = (1 + AD/α)^(−α)
```

where α is the cluster parameter:
- α → ∞: reduces to Poisson model (random distribution)
- α = 1: maximum clustering (geometric distribution)
- Typical semiconductor values: α = 0.5–5
- Typical PCB values: α = 1–10

**For the same die (A = 2 cm², D = 0.5/cm², α = 2):**
```
Y = (1 + 2.0 × 0.5/2)^(−2) = (1 + 0.5)^(−2) = (1.5)^(−2) = 0.444 = 44.4%
```

This is significantly higher than the Poisson prediction (36.8%) because clustering means many defects hit the same die, leaving other dies defect-free.

#### 3.1.3 Murphy's Model

Murphy's model integrates over a triangular distribution of defect densities:

```
Y = ((1 − e^(−AD)) / (AD))²
```

This model is more optimistic than Poisson but more pessimistic than negative binomial for typical clustering values. It is widely used as a quick estimation tool.

#### 3.1.4 Seeds Model

```
Y = e^(−AD) / (1 + AD)
```

Seeds model accounts for the observation that some chips fail due to gross defects (complete failure) while others fail due to parametric defects. It provides an intermediate estimate.

#### 3.1.5 Yield Model Comparison

| Model | Formula | Yield (AD = 1) | Yield (AD = 2) | Best For |
|---|---|---|---|---|
| Poisson | e^(−AD) | 36.8% | 13.5% | Simple estimation, worst case |
| Murphy | ((1−e^(−AD))/(AD))² | 39.9% | 18.7% | Quick engineering estimate |
| Seeds | e^(−AD)/(1+AD) | 18.4% | 6.8% | Conservative estimate |
| Negative Binomial (α=1) | (1+AD)^(−1) | 50.0% | 33.3% | High clustering |
| Negative Binomial (α=2) | (1+AD/2)^(−2) | 44.4% | 25.0% | Moderate clustering |
| Negative Binomial (α=5) | (1+AD/5)^(−5) | 40.2% | 17.8% | Low clustering |

#### 3.1.6 Yield Learning Curves

Yield improves over time as defect reduction strategies take effect. The learning curve follows a power law:

```
D(t) = D₀ · (t/t₀)^(−b)
```

where:
- D₀ is the initial defect density
- b is the learning rate (typically 0.3–0.7 for semiconductor fabs)
- t is cumulative production volume or time

For semiconductor fabs:
- Intel historically achieves b ≈ 0.5 (50% yield improvement for each doubling of cumulative volume)
- TSMC advanced nodes (5 nm, 3 nm) start with Y ≈ 30–50% and mature to Y > 80% within 12–18 months

---

### 3.2 Process Capability

#### 3.2.1 Process Capability Index (Cp)

Cp measures the process's potential capability—the ratio of the specification width to the process variation:

```
Cp = (USL − LSL) / (6σ)
```

where:
- USL = Upper Specification Limit
- LSL = Lower Specification Limit
- σ = process standard deviation (estimated from sample data as s)

**Interpretation:**

| Cp | σ Level | PPM Outside Spec | Process Rating |
|---|---|---|---|
| 0.33 | ±1σ | 317,311 | Not capable |
| 0.67 | ±2σ | 45,500 | Poor |
| 1.00 | ±3σ | 2,700 | Marginally capable |
| 1.33 | ±4σ | 63 | Capable (PCB target) |
| 1.67 | ±5σ | 0.57 | Highly capable (IC target) |
| 2.00 | ±6σ | 0.002 (3.4 DPMO*) | Six Sigma |

*Note: The famous "3.4 DPMO" for Six Sigma includes a ±1.5σ long-term process shift.

#### 3.2.2 Process Capability Index (Cpk)

Cpk accounts for process centering:

```
Cpk = min((USL − μ) / (3σ), (μ − LSL) / (3σ))
```

where μ is the process mean.

**Key relationships:**
- If process is centered: Cpk = Cp
- Cpk ≤ Cp always
- Cpk = 0 means the process mean is at one specification limit
- Cpk < 0 means the process mean is outside specification limits

##### Numerical Example: PCB Trace Width Control

Specification: trace width = 5.0 mil ± 0.5 mil (LSL = 4.5, USL = 5.5)

Process data (n = 50 measurements):
```
μ = 5.1 mil (process is shifted high by 0.1 mil)
σ = 0.12 mil
```

```
Cp = (5.5 − 4.5) / (6 × 0.12) = 1.0 / 0.72 = 1.39
Cpk = min((5.5 − 5.1)/(3 × 0.12), (5.1 − 4.5)/(3 × 0.12))
    = min(0.4/0.36, 0.6/0.36)
    = min(1.11, 1.67)
    = 1.11
```

**Assessment:** Cp = 1.39 indicates the process variation is adequate, but Cpk = 1.11 is below the 1.33 target because the process is off-center. The etch process needs re-centering (adjusting etch chemistry concentration or spray pressure) to shift the mean toward 5.0 mil.

#### 3.2.3 Performance Indices (Pp and Ppk)

While Cp/Cpk use within-subgroup variation (short-term σ), Pp/Ppk use overall variation (long-term σ):

```
Pp = (USL − LSL) / (6σ_overall)
Ppk = min((USL − μ) / (3σ_overall), (μ − LSL) / (3σ_overall))
```

where σ_overall includes batch-to-batch, shift-to-shift, and operator-to-operator variations.

Typically: Pp < Cp and Ppk < Cpk (long-term variation is larger than short-term).

The ratio Pp/Cp ≈ Ppk/Cpk indicates the proportion of variation due to within-subgroup vs between-subgroup sources. A ratio close to 1.0 means the process is consistent over time.

#### 3.2.4 Six Sigma and DPMO

**Six Sigma** targets Cp = 2.0 (process spread occupies half the specification width):

```
At ±6σ centered: P(defect) = 2 × Φ(−6) = 2 × 10⁻⁹ = 2 ppb (parts per billion)
```

With a ±1.5σ long-term shift:
```
P(defect) = Φ(−4.5) + Φ(−7.5) ≈ 3.4 × 10⁻⁶ = 3.4 DPMO
```

**DPMO (Defects Per Million Opportunities):**
```
DPMO = (Number of defects × 10⁶) / (Number of units × Opportunities per unit)
```

| Industry | Typical Sigma Level | DPMO | Cpk |
|---|---|---|---|
| PCB fabrication (standard) | 3–4σ | 2,700–63 | 1.0–1.33 |
| PCB fabrication (advanced HDI) | 4–5σ | 63–0.57 | 1.33–1.67 |
| Semiconductor (mature node) | 5–6σ | 0.57–0.002 | 1.67–2.0 |
| Automotive electronics | ≥ 4σ | ≤ 63 | ≥ 1.33 |
| Medical electronics | ≥ 5σ | ≤ 0.57 | ≥ 1.67 |

---

### 3.3 Control Charts

#### 3.3.1 Shewhart X-bar and R Charts

The X-bar chart monitors the process mean over time; the R chart monitors process variation.

**Construction:**

1. Collect k subgroups of size n (typically n = 3 to 5, k ≥ 25)
2. For each subgroup i, compute:
   - X̄ᵢ = (1/n) Σ xᵢⱼ (subgroup mean)
   - Rᵢ = max(xᵢⱼ) − min(xᵢⱼ) (subgroup range)

3. Compute overall statistics:
   - X̄̄ = (1/k) Σ X̄ᵢ (grand mean)
   - R̄ = (1/k) Σ Rᵢ (average range)

4. Compute control limits:

**X-bar chart:**
```
UCL = X̄̄ + A₂ · R̄
CL  = X̄̄
LCL = X̄̄ − A₂ · R̄
```

**R chart:**
```
UCL = D₄ · R̄
CL  = R̄
LCL = D₃ · R̄
```

**Control chart constants (selected values):**

| n | A₂ | D₃ | D₄ | d₂ |
|---|---|---|---|---|
| 2 | 1.880 | 0 | 3.267 | 1.128 |
| 3 | 1.023 | 0 | 2.574 | 1.693 |
| 4 | 0.729 | 0 | 2.282 | 2.059 |
| 5 | 0.577 | 0 | 2.114 | 2.326 |
| 6 | 0.483 | 0 | 2.004 | 2.534 |
| 7 | 0.419 | 0.076 | 1.924 | 2.704 |
| 10 | 0.308 | 0.223 | 1.777 | 3.078 |

The process standard deviation is estimated as: σ̂ = R̄/d₂

##### Numerical Example: Copper Plating Thickness Monitoring

Monitoring copper plating thickness (target: 25 μm ± 5 μm):

5 subgroups of n = 4 measurements (μm):

```
Subgroup 1: 24.2, 25.1, 24.8, 25.3  → X̄₁ = 24.85, R₁ = 1.1
Subgroup 2: 25.5, 25.8, 25.2, 25.0  → X̄₂ = 25.38, R₂ = 0.8
Subgroup 3: 24.0, 24.5, 24.8, 24.3  → X̄₃ = 24.40, R₃ = 0.8
Subgroup 4: 25.1, 25.3, 24.9, 25.0  → X̄₄ = 25.08, R₄ = 0.4
Subgroup 5: 24.6, 24.8, 25.0, 24.7  → X̄₅ = 24.78, R₅ = 0.4

X̄̄ = (24.85 + 25.38 + 24.40 + 25.08 + 24.78) / 5 = 24.90 μm
R̄ = (1.1 + 0.8 + 0.8 + 0.4 + 0.4) / 5 = 0.70 μm

For n = 4: A₂ = 0.729, D₃ = 0, D₄ = 2.282

X-bar chart:
  UCL = 24.90 + 0.729 × 0.70 = 25.41 μm
  CL  = 24.90 μm
  LCL = 24.90 − 0.729 × 0.70 = 24.39 μm

R chart:
  UCL = 2.282 × 0.70 = 1.60 μm
  CL  = 0.70 μm
  LCL = 0 × 0.70 = 0 μm (no lower limit)

σ̂ = R̄/d₂ = 0.70/2.059 = 0.340 μm
```

**Assessment:** All X̄ values fall within control limits. The process is in statistical control with σ̂ = 0.34 μm, giving:
```
Cp = (30 − 20) / (6 × 0.34) = 10/2.04 = 4.90
Cpk = min((30 − 24.90)/(3 × 0.34), (24.90 − 20)/(3 × 0.34))
    = min(5.10/1.02, 4.90/1.02) = min(5.0, 4.8) = 4.8
```

Excellent capability—the plating process is well within specification.

#### 3.3.2 Attribute Control Charts

**p-chart** (fraction defective): For monitoring the proportion of defective boards/wafers:
```
CL = p̄ = (Total defective) / (Total inspected)
UCL = p̄ + 3√(p̄(1−p̄)/n)
LCL = p̄ − 3√(p̄(1−p̄)/n)   (or 0 if negative)
```

**c-chart** (defect count): For monitoring number of defects per unit:
```
CL = c̄ = (Total defects) / (Number of units)
UCL = c̄ + 3√c̄
LCL = c̄ − 3√c̄   (or 0 if negative)
```

**Application:** In AOI (Automated Optical Inspection) on PCB production lines, the c-chart tracks defects per board to detect process degradation in real-time. A typical PCB AOI system (e.g., Orbotech Ultra Dimension, Koh Young Zenith) can inspect 30–50 cm²/s and flag process shifts within minutes.

#### 3.3.3 Advanced Control Charts

**CUSUM (Cumulative Sum):** Detects small sustained shifts (0.5–2σ) faster than Shewhart charts:
```
C⁺ₙ = max(0, C⁺ₙ₋₁ + (xₙ − μ₀ − k))    (detect upward shift)
C⁻ₙ = max(0, C⁻ₙ₋₁ − (xₙ − μ₀ + k))    (detect downward shift)
```

where k = Δ/2 is the reference value (Δ = size of shift to detect) and h is the decision interval. Signal is out of control when C⁺ₙ > h or C⁻ₙ > h.

For detecting a 1σ shift: k = 0.5σ, h = 5σ (ARL₀ ≈ 465, ARL₁ ≈ 10).

**EWMA (Exponentially Weighted Moving Average):** Also detects small shifts:
```
Zₙ = λ·xₙ + (1−λ)·Zₙ₋₁
UCL = μ₀ + L·σ·√(λ/(2−λ)·(1−(1−λ)²ⁿ))
```

where λ (0 < λ ≤ 1) is the smoothing parameter and L determines the control limit width. Typical: λ = 0.1–0.3, L = 2.5–3.0.

#### 3.3.4 Western Electric and Nelson Rules

Beyond the basic ±3σ limits, additional rules detect non-random patterns:

| Rule | Condition | Indicates |
|---|---|---|
| WE Rule 1 | 1 point beyond 3σ | Process shift or outlier |
| WE Rule 2 | 2 of 3 consecutive points beyond 2σ (same side) | Process shift |
| WE Rule 3 | 4 of 5 consecutive points beyond 1σ (same side) | Process shift |
| WE Rule 4 | 8 consecutive points on same side of center | Process shift |
| Nelson Rule 5 | 6 points in a row, steadily increasing/decreasing | Trend (e.g., tool wear) |
| Nelson Rule 6 | 14 points alternating up and down | Overadjustment |
| Nelson Rule 7 | 15 consecutive points within ±1σ | Stratification (mixed data) |
| Nelson Rule 8 | 8 points beyond ±1σ (either side) | Mixture of distributions |

**PCB Application:** In a wet etch process, Rule 5 (trend) often indicates gradual chemical depletion requiring bath replenishment. Rule 6 (alternation) might indicate overcompensation by an SPC-linked automatic dosing system.

---

### 3.4 Design of Experiments (DoE)

#### 3.4.1 Taguchi Method

Genichi Taguchi developed a robust design philosophy using orthogonal arrays to minimize experimentation while maximizing information:

##### L9 Orthogonal Array (3 factors at 3 levels, 9 experiments)

| Experiment | Factor A | Factor B | Factor C |
|---|---|---|---|
| 1 | 1 | 1 | 1 |
| 2 | 1 | 2 | 2 |
| 3 | 1 | 3 | 3 |
| 4 | 2 | 1 | 2 |
| 5 | 2 | 2 | 3 |
| 6 | 2 | 3 | 1 |
| 7 | 3 | 1 | 3 |
| 8 | 3 | 2 | 1 |
| 9 | 3 | 3 | 2 |

A full factorial would require 3³ = 27 experiments. The L9 array requires only 9.

##### Signal-to-Noise Ratio (S/N)

Taguchi defines three types of S/N ratio depending on the quality characteristic:

**Smaller-is-better** (e.g., defect count, warpage):
```
S/N = −10 log₁₀((1/n) Σ yᵢ²)
```

**Larger-is-better** (e.g., yield, pull strength):
```
S/N = −10 log₁₀((1/n) Σ (1/yᵢ²))
```

**Nominal-is-best** (e.g., impedance, plating thickness):
```
S/N = 10 log₁₀(ȳ² / s²)
```

##### Practical Example: Reflow Profile Optimization

**Objective:** Minimize solder joint voiding in BGA assembly

**Factors and levels:**

| Factor | Level 1 | Level 2 | Level 3 |
|---|---|---|---|
| A: Preheat rate (°C/s) | 1.0 | 1.5 | 2.0 |
| B: Soak time (s) | 60 | 90 | 120 |
| C: Peak temperature (°C) | 240 | 245 | 250 |
| D: Time above liquidus (s) | 45 | 60 | 75 |

Using an L9 array with the void percentage as the response, we can determine the optimal combination and the relative importance of each factor.

**Example results (void %):**

| Exp | A | B | C | D | Void % | S/N (smaller-better) |
|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 1 | 12.5 | −21.9 |
| 2 | 1 | 2 | 2 | 2 | 8.3 | −18.4 |
| 3 | 1 | 3 | 3 | 3 | 6.1 | −15.7 |
| 4 | 2 | 1 | 2 | 3 | 5.2 | −14.3 |
| 5 | 2 | 2 | 3 | 1 | 4.8 | −13.6 |
| 6 | 2 | 3 | 1 | 2 | 9.7 | −19.7 |
| 7 | 3 | 1 | 3 | 2 | 3.9 | −11.8 |
| 8 | 3 | 2 | 1 | 3 | 7.4 | −17.4 |
| 9 | 3 | 3 | 2 | 1 | 6.8 | −16.7 |

**Factor effect analysis (mean S/N at each level):**

| Factor | Level 1 | Level 2 | Level 3 | Range | Rank |
|---|---|---|---|---|---|
| A | −18.7 | −15.9 | −15.3 | 3.4 | 2 |
| B | −16.0 | −16.5 | −17.4 | 1.4 | 4 |
| C | −19.7 | −16.5 | −13.7 | 6.0 | 1 |
| D | −17.4 | −16.6 | −15.8 | 1.6 | 3 |

**Optimal combination:** A₃B₁C₃D₃ (highest S/N for each factor) = Preheat 2.0°C/s, Soak 60s, Peak 250°C, TAL 75s.

**Conclusion:** Peak temperature (Factor C) has the strongest effect on void reduction, followed by preheat rate (Factor A).

#### 3.4.2 Full Factorial and Fractional Factorial

**Full factorial 2^k design:** All combinations of k factors at 2 levels.

For k = 3 factors: 2³ = 8 experiments

```
Run  A  B  C  AB  AC  BC  ABC
1    −  −  −   +   +   +   −
2    +  −  −   −   −   +   +
3    −  +  −   −   +   −   +
4    +  +  −   +   −   −   −
5    −  −  +   +   −   −   +
6    +  −  +   −   +   −   −
7    −  +  +   −   −   +   −
8    +  +  +   +   +   +   +
```

This allows estimation of all main effects and all interaction effects.

**Fractional factorial 2^(k−p):** For many factors, full factorial becomes impractical. A half-fraction (p=1) reduces experiments by half at the cost of confounding some interactions.

**Example:** 2^(5−2) design = 8 experiments instead of 32, confounding 2-factor interactions with each other (Resolution III). For Resolution IV or higher, use more experiments.

**Application in PCB manufacturing:** Optimizing electroless copper plating with 5 factors (concentration, temperature, pH, agitation, time) would require 2⁵ = 32 full factorial runs. A 2^(5−2) fractional factorial requires only 8 runs and still identifies the main effects.

#### 3.4.3 Response Surface Methodology (RSM)

RSM fits a second-order polynomial model to find the optimal operating point:

```
y = β₀ + Σβᵢxᵢ + ΣΣβᵢⱼxᵢxⱼ + Σβᵢᵢxᵢ² + ε
```

Common RSM designs:
- **Central Composite Design (CCD):** 2^k factorial + 2k star points + center points
- **Box-Behnken Design:** 3-level design, does not include corner points

**Application:** Finding the optimal etch rate for fine-line PCB traces (< 3 mil) by varying HCl concentration, CuCl₂ concentration, and temperature to achieve target etch rate with minimum undercut.

#### 3.4.4 ANOVA (Analysis of Variance)

ANOVA decomposes total variation into contributions from each factor:

```
SS_total = SS_factor_A + SS_factor_B + SS_AB_interaction + SS_error
```

The F-statistic tests whether a factor is significant:
```
F = MS_factor / MS_error = (SS_factor/df_factor) / (SS_error/df_error)
```

If F > F_critical (from F-distribution table at chosen confidence level, typically α = 0.05), the factor is statistically significant.

**Contribution percentage:**
```
%Contribution_A = (SS_A / SS_total) × 100%
```

---

### 3.5 Reliability Mathematics

#### 3.5.1 Exponential Distribution and MTBF

For components in the "useful life" period (constant failure rate λ):

**Reliability function:**
```
R(t) = e^(−λt) = e^(−t/MTBF)
```

**Failure probability:**
```
F(t) = 1 − R(t) = 1 − e^(−λt)
```

**Failure rate (hazard function):**
```
λ(t) = f(t)/R(t) = λ (constant for exponential)
```

**MTBF (Mean Time Between Failures):**
```
MTBF = 1/λ = ∫₀^∞ R(t) dt
```

##### Numerical Example: Server PCB Assembly Reliability

A server motherboard has 2,000 components with individual failure rates:

| Component Type | Quantity | λ per component (FIT) | Total λ (FIT) |
|---|---|---|---|
| Resistors (0402) | 800 | 0.5 | 400 |
| Capacitors (MLCC) | 500 | 1.0 | 500 |
| ICs (BGA/QFN) | 50 | 10 | 500 |
| Connectors | 20 | 5.0 | 100 |
| PCB (per cm²) | 400 cm² | 0.1/cm² | 40 |
| Solder joints | 15,000 | 0.1 | 1,500 |
| **Total** | — | — | **3,040** |

Note: 1 FIT = 1 failure per 10⁹ component-hours.

```
λ_system = 3,040 FIT = 3.04 × 10⁻⁶ failures/hour
MTBF = 1/λ = 1/(3.04 × 10⁻⁶) = 329,000 hours ≈ 37.6 years
```

**Probability of survival for 5 years of continuous operation (43,800 hours):**
```
R(43800) = e^(−43800 × 3.04×10⁻⁶) = e^(−0.133) = 0.875 = 87.5%
```

#### 3.5.2 Arrhenius Equation for Accelerated Life Testing

The Arrhenius model relates reaction rate to temperature:

```
k(T) = A · e^(−Ea/(kB·T))
```

where:
- A = pre-exponential factor (frequency factor)
- Ea = activation energy [eV]
- kB = Boltzmann's constant = 8.617 × 10⁻⁵ eV/K
- T = absolute temperature [K]

**Acceleration Factor (AF):**
```
AF = t_use / t_test = exp[(Ea/kB) · (1/T_use − 1/T_test)]
```

**Common failure mode activation energies:**

| Failure Mode | Ea (eV) | Temperature Sensitivity |
|---|---|---|
| Electromigration (IC) | 0.7–1.0 | High |
| Corrosion (PCB) | 0.3–0.5 | Moderate |
| Intermetallic growth (solder) | 0.5–0.8 | Moderate-High |
| Dielectric breakdown | 0.3–0.4 | Moderate |
| NBTI (PMOS degradation) | 0.5–0.8 | Moderate-High |
| HCI (hot carrier injection) | 0.1–0.2 | Low |
| Tin whisker growth | 0.5–0.9 | Moderate-High |

##### Numerical Example: HTOL (High Temperature Operating Life) Test

To qualify a new IC for 10 years at 55°C operating temperature:

```
T_use = 55°C = 328 K
T_test = 125°C = 398 K  (standard HTOL temperature per JEDEC JESD22-A108)
Ea = 0.7 eV (electromigration)

AF = exp[(0.7/(8.617×10⁻⁵)) × (1/328 − 1/398)]
   = exp[8123.7 × (3.049×10⁻³ − 2.513×10⁻³)]
   = exp[8123.7 × 5.36×10⁻⁴]
   = exp[4.354]
   = 77.9
```

So 1,000 hours at 125°C is equivalent to 77,900 hours (8.9 years) at 55°C. To demonstrate 10-year reliability, the HTOL test must run for at least 10×8760/77.9 = 1,124 hours.

#### 3.5.3 Weibull Distribution

The most versatile reliability distribution, used when failure rate is not constant:

**CDF (probability of failure):**
```
F(t) = 1 − e^(−(t/η)^β)
```

**Reliability function:**
```
R(t) = e^(−(t/η)^β)
```

**Failure rate (hazard function):**
```
λ(t) = (β/η) · (t/η)^(β−1)
```

where:
- β = shape parameter (Weibull slope)
- η = scale parameter (characteristic life, where F(η) = 63.2%)

**Interpretation of β:**

| β Value | Failure Rate | Physical Interpretation | Application |
|---|---|---|---|
| β < 1 | Decreasing | Infant mortality (defective components) | Burn-in screening |
| β = 1 | Constant | Random failures (exponential) | Useful life period |
| 1 < β < 4 | Increasing | Early wear-out | Solder joint fatigue |
| β ≈ 3.44 | Increasing | Approximates normal distribution | Capacitor aging |
| β > 4 | Rapidly increasing | Severe wear-out | Mechanical fatigue |

**Weibull plotting:** Plot ln(ln(1/(1−F))) vs ln(t) — a straight line confirms Weibull distribution. The slope is β, and the intercept gives η.

**Application:** Solder joint fatigue life under thermal cycling typically follows Weibull with β = 2–4 and η determined by the thermal cycling conditions per Coffin-Manson.

#### 3.5.4 Bathtub Curve

The bathtub curve describes the overall failure rate over a product's lifetime:

```
        Infant       Useful Life         Wear-out
       Mortality     (Constant λ)       (Increasing λ)
       β < 1          β = 1              β > 1
       ┌─────┐
       │     │
λ(t)   │     └────────────────────────┐
       │          ← λ constant →      │  ┌────
       │                              │ │
       │                              └─┘
       └──────────────────────────────────────→ t
```

**Manufacturing implications:**
1. **Burn-in** (running devices at elevated temperature for 24–168 hours) screens out infant mortality failures
2. **Useful life** is the warranted period (constant failure rate, exponential reliability)
3. **Wear-out** sets the end-of-life (derating and replacement schedules)

#### 3.5.5 Coffin-Manson Equation for Thermal Cycling

Solder joint fatigue under thermal cycling follows the Coffin-Manson relationship:

```
Nf = C · (ΔT)^(−n)
```

where:
- Nf = number of cycles to failure
- ΔT = temperature cycling range [°C]
- C = material constant
- n = Coffin-Manson exponent (typically 1.9–2.5 for eutectic solder)

**Modified Coffin-Manson (Norris-Landzberg):**
```
Nf = C · (Δγ)^(−n)
```

where Δγ is the cyclic shear strain in the solder joint, which depends on:
```
Δγ = (α_component − α_PCB) · ΔT · DNP / h_solder
```

where:
- α = coefficient of thermal expansion (CTE)
- DNP = distance to neutral point (from package center to farthest solder ball)
- h_solder = solder joint height (standoff)

##### Numerical Example: BGA Solder Joint Life

For a 35 mm BGA package on FR-4:

```
α_silicon = 2.6 ppm/°C
α_FR4 = 14–16 ppm/°C (in-plane)
Δα = 14 − 2.6 = 11.4 ppm/°C (CTE mismatch)

DNP = √((35/2)² + (35/2)²) = 24.7 mm (corner ball)
h_solder = 0.5 mm (typical BGA standoff)
ΔT = 100°C (cycling from −25°C to +75°C)

Δγ = 11.4×10⁻⁶ × 100 × 24.7 / 0.5 = 0.0563 = 5.63%
```

Using the Coffin-Manson equation with C = 10 and n = 2.0 for SAC305 solder:
```
Nf = 10 × (0.0563)^(−2.0) = 10 / 0.00317 = 3,155 cycles
```

For automotive (-40°C to +125°C, ΔT = 165°C), the life is dramatically shorter:
```
Δγ = 11.4×10⁻⁶ × 165 × 24.7 / 0.5 = 0.0929 = 9.29%
Nf = 10 / (0.0929)² = 1,159 cycles
```

This is why automotive BGA packages often use underfill (epoxy encapsulant) to reduce solder joint strain, increasing Nf by 3–10×.

#### 3.5.6 Miner's Rule for Cumulative Damage

For components subjected to multiple stress levels, Miner's rule predicts failure when the cumulative damage fraction reaches unity:

```
D = Σ(nᵢ / Nfᵢ) = 1   (at failure)
```

where nᵢ is the number of cycles at stress level i and Nfᵢ is the cycles-to-failure at that stress level.

**Example:** A PCB experiences:
- 1000 cycles at ΔT₁ = 50°C (Nf₁ = 10,000)
- 500 cycles at ΔT₂ = 100°C (Nf₂ = 3,000)
- 200 cycles at ΔT₃ = 150°C (Nf₃ = 1,200)

```
D = 1000/10000 + 500/3000 + 200/1200
  = 0.10 + 0.167 + 0.167
  = 0.433
```

Since D < 1.0, the solder joints have 56.7% remaining life.

**Limitations:** Miner's rule assumes damage is independent of sequence and is linear. Real solder fatigue often shows sequence-dependent damage, especially when large thermal shocks precede gentle cycling.

---

### 3.6 Measurement System Analysis (MSA)

#### 3.6.1 Gauge R&R Study

A Gauge R&R study decomposes measurement variation into:

```
σ²_total = σ²_part + σ²_measurement
σ²_measurement = σ²_repeatability + σ²_reproducibility
```

**Repeatability (Equipment Variation, EV):** Variation when the same operator measures the same part multiple times:
```
EV = R̄ · K₁
```
where K₁ depends on the number of trials (K₁ = 4.56 for 2 trials, 3.05 for 3 trials).

**Reproducibility (Appraiser Variation, AV):** Variation due to different operators:
```
AV = √((X̄_diff · K₂)² − (EV²/(n·r)))
```
where K₂ depends on number of operators, n = number of parts, r = number of trials.

**Gauge R&R:**
```
GRR = √(EV² + AV²)
%GRR = (GRR / σ_total) × 100%
```

or relative to tolerance:
```
%GRR = (GRR × 6) / (USL − LSL) × 100%
```

**Acceptance criteria:**

| %GRR | Judgment | Action |
|---|---|---|
| < 10% | Acceptable | Measurement system is adequate |
| 10–30% | Marginal | May be acceptable depending on application |
| > 30% | Unacceptable | Measurement system needs improvement |

#### 3.6.2 ANOVA Method for Gauge R&R

The ANOVA method is more precise than the average and range method, as it separates the part × operator interaction:

```
σ²_total = σ²_part + σ²_operator + σ²_part×operator + σ²_equipment
```

The ANOVA table:

| Source | df | SS | MS | F |
|---|---|---|---|---|
| Parts | p−1 | SS_P | MS_P | MS_P/MS_PO |
| Operators | o−1 | SS_O | MS_O | MS_O/MS_PO |
| Parts × Operators | (p−1)(o−1) | SS_PO | MS_PO | MS_PO/MS_E |
| Equipment (Repeatability) | po(r−1) | SS_E | MS_E | — |
| Total | por−1 | SS_T | — | — |

**Application in PCB manufacturing:** A Gauge R&R study on an impedance TDR tester (e.g., Polar CITS880s) should show %GRR < 10% to reliably distinguish 50 Ω ± 5 Ω impedance targets. If %GRR > 10%, the measurement system contributes significantly to the apparent process variation, potentially leading to false acceptance or rejection of boards.

#### 3.6.3 Number of Distinct Categories (ndc)

```
ndc = 1.41 × (σ_part / σ_measurement)
```

**Requirement:** ndc ≥ 5 for the measurement system to adequately discriminate between parts.

If ndc < 5, the measurement system cannot reliably distinguish between good and bad parts, and process improvement decisions based on this measurement are unreliable.

#### 3.6.4 Gauge Bias and Linearity

**Bias:** The difference between the measured average and the reference (true) value:
```
Bias = X̄_measured − X_reference
```

**Linearity:** The change in bias across the measurement range. A linear regression of bias vs. reference value gives:
```
Bias(x) = a + b·x
```

If b ≈ 0: constant bias (can be corrected by offset)
If b ≠ 0: measurement system has linearity error (more complex calibration needed)

**PCB application:** An AOI system measuring pad sizes may have good accuracy for 20 mil pads but show increasing bias for 5 mil pads (nonlinearity due to optical resolution limits).

---

## 4. Numerical Methods — Simulation Foundations

Modern PCB and IC design relies entirely on numerical simulation. No engineer can analytically solve Maxwell's equations for a 20-layer PCB with 10,000 vias and 500 BGA connections. Numerical methods discretize the geometry and equations into solvable systems, enabling predictive design before fabrication.

---

### 4.1 Finite Element Method (FEM)

#### 4.1.1 Overview and Mathematical Foundation

The Finite Element Method solves partial differential equations (PDEs) by:
1. Dividing the domain into small elements (meshing)
2. Approximating the solution within each element using polynomial shape functions
3. Assembling element equations into a global system
4. Solving the resulting matrix equation

#### 4.1.2 Weak Formulation and Galerkin Method

Consider a general PDE (e.g., the 2D Poisson equation for electrostatics):
```
∇²φ = −ρ/ε    (strong form)
```

**Weak formulation:** Multiply by a test function w and integrate over domain Ω:
```
∫_Ω w · ∇²φ dΩ = −∫_Ω w · (ρ/ε) dΩ
```

Apply integration by parts (Green's first identity):
```
−∫_Ω ∇w · ∇φ dΩ + ∮_∂Ω w · (∂φ/∂n) dΓ = −∫_Ω w · (ρ/ε) dΩ
```

The boundary integral vanishes for Dirichlet boundary conditions (where w = 0) or provides the Neumann boundary condition (∂φ/∂n = prescribed flux).

**Galerkin method:** Choose the test functions w from the same function space as the trial (solution) functions:
```
φ(x,y) ≈ Σ φⱼ · Nⱼ(x,y)    (trial function)
w(x,y) = Nᵢ(x,y)             (test function = shape function)
```

This yields the element equation:
```
[K]{φ} = {f}
```

where:
```
Kᵢⱼ = ∫_Ω ∇Nᵢ · ∇Nⱼ dΩ    (stiffness matrix)
fᵢ = ∫_Ω Nᵢ · (ρ/ε) dΩ + ∮_∂Ω Nᵢ · (∂φ/∂n) dΓ    (load vector)
```

#### 4.1.3 Mesh Generation

| Mesh Type | Element | Advantage | Disadvantage | Application |
|---|---|---|---|---|
| Structured (mapped) | Quad (2D), Hex (3D) | Efficient, accurate | Only for regular geometries | Transmission line cross-sections |
| Unstructured | Triangle (2D), Tet (3D) | Any geometry | More elements needed, less accurate | Via structures, BGA packages |
| Adaptive | Mixed | Automatic refinement | Complex algorithm, higher cost | Field singularities (trace edges) |
| Hybrid | Mixed Hex+Tet | Balance accuracy/cost | Complex assembly | Full PCB models |

**Adaptive mesh refinement:** The solver computes the error estimate for each element and refines (subdivides) elements with high error. This concentrates mesh density where the solution varies rapidly (e.g., at trace edges where current density peaks due to the edge effect).

**Mesh quality metrics:**
- Aspect ratio: ideally < 5:1 (element should not be too elongated)
- Skewness: ideally < 0.8 (element should not be too distorted)
- Minimum angle: ideally > 20° for triangles (avoid degenerate elements)

#### 4.1.4 Shape Functions

**Linear triangular element (3 nodes):**
```
N₁(x,y) = (a₁ + b₁x + c₁y) / (2A)
N₂(x,y) = (a₂ + b₂x + c₂y) / (2A)
N₃(x,y) = (a₃ + b₃x + c₃y) / (2A)
```
where A is the element area and aᵢ, bᵢ, cᵢ are determined by the node coordinates.

Properties:
- Nᵢ = 1 at node i, Nᵢ = 0 at all other nodes
- Σ Nᵢ = 1 (partition of unity)
- Field within element: φ = Σ Nᵢφᵢ (linear interpolation)

**Quadratic triangular element (6 nodes):** Adds mid-edge nodes for second-order accuracy. More accurate but doubles the DOF count.

**Higher-order elements (p-FEM):** Instead of refining the mesh (h-refinement), increase the polynomial order within each element (p-refinement). This can converge faster for smooth solutions.

#### 4.1.5 Assembly and Solution

1. Compute element stiffness matrix [Kₑ] for each element
2. Assemble into global stiffness matrix [K] using connectivity (topology) information
3. Apply boundary conditions (modify rows/columns of [K])
4. Solve [K]{φ} = {f}

**Direct solvers:** LU factorization (Gaussian elimination)
- O(n³) for dense, O(n^1.5) for sparse (using reordering)
- Exact (to machine precision)
- Used for small-medium problems (< 1M DOFs)
- Example: MUMPS, Intel MKL PARDISO

**Iterative solvers:** Conjugate Gradient (CG), GMRES, BiCGStab
- O(n × iterations) per solve
- Require good preconditioner for convergence
- Used for large problems (> 1M DOFs)
- Example: AMG (Algebraic Multigrid) preconditioned CG

#### 4.1.6 Boundary Conditions

| Type | Mathematical Form | Physical Example |
|---|---|---|
| Dirichlet | φ = φ₀ on ∂Ω | Fixed voltage on conductor (V = 3.3 V on power plane) |
| Neumann | ∂φ/∂n = q on ∂Ω | Specified heat flux (power dissipation from IC) |
| Robin (mixed) | α·φ + β·∂φ/∂n = g | Convective cooling (h·(T − T_ambient)) |
| Periodic | φ(x) = φ(x + L) | Unit cell of a via array |
| Impedance | E_t = Z_s·(n̂ × H) | Approximate skin effect on conductor surfaces |

#### 4.1.7 Applications in PCB/IC Manufacturing

**Thermal analysis:** Solve the heat equation ∇·(k∇T) = Q to predict junction temperatures:
- IC power dissipation → temperature distribution in package and PCB
- Thermal via optimization (number, diameter, placement)
- Reflow simulation (predict component temperature during soldering)
- Tools: ANSYS Mechanical/Icepak, Mentor FloTHERM, COMSOL Heat Transfer

**Stress analysis:** Solve ∇·σ + f = 0 (equilibrium equation):
- Thermal stress in BGA solder joints during temperature cycling
- Warpage prediction of PCB assemblies during reflow
- Copper trace fatigue under mechanical vibration
- Tools: ANSYS Mechanical, Abaqus, COMSOL Structural

**Electrostatic analysis:** Solve ∇·(ε∇φ) = −ρ:
- Capacitance extraction between conductors
- Electric field distribution for dielectric breakdown analysis
- ESD analysis at connector interfaces
- Tools: ANSYS Maxwell, COMSOL AC/DC

---

### 4.2 FDTD (Finite-Difference Time-Domain) Method

#### 4.2.1 The Yee Algorithm

The FDTD method, developed by Kane Yee in 1966, directly discretizes Maxwell's curl equations in both space and time:

**Maxwell's curl equations:**
```
∂H/∂t = −(1/μ) ∇ × E
∂E/∂t = (1/ε) (∇ × H − σE)
```

**Yee cell:** Electric and magnetic field components are staggered in space by half a cell and in time by half a time step. In 3D:

```
Ex is at (i+½, j, k)
Ey is at (i, j+½, k)
Ez is at (i, j, k+½)
Hx is at (i, j+½, k+½)
Hy is at (i+½, j, k+½)
Hz is at (i+½, j+½, k)
```

**Update equations (leapfrog scheme):**

For the Hx component:
```
Hx^(n+½)(i, j+½, k+½) = Hx^(n-½)(i, j+½, k+½)
    − (Δt/μΔz) · [Ey^n(i, j+½, k+1) − Ey^n(i, j+½, k)]
    + (Δt/μΔy) · [Ez^n(i, j+1, k+½) − Ez^n(i, j, k+½)]
```

For the Ex component:
```
Ex^(n+1)(i+½, j, k) = Ca · Ex^n(i+½, j, k)
    + Cb · [(Hz^(n+½)(i+½, j+½, k) − Hz^(n+½)(i+½, j-½, k))/Δy
           − (Hy^(n+½)(i+½, j, k+½) − Hy^(n+½)(i+½, j, k-½))/Δz]
```

where:
```
Ca = (1 − σΔt/(2ε)) / (1 + σΔt/(2ε))
Cb = (Δt/ε) / (1 + σΔt/(2ε))
```

#### 4.2.2 CFL Stability Condition

The leapfrog scheme is **conditionally stable**. The Courant-Friedrichs-Lewy (CFL) condition in 3D:

```
Δt ≤ 1 / (c · √(1/Δx² + 1/Δy² + 1/Δz²))
```

For a uniform cubic grid (Δx = Δy = Δz = Δ):
```
Δt ≤ Δ / (c · √3)
```

This is the **Courant number** condition. If violated, the simulation blows up (exponential growth of numerical errors).

**Practical implication:** For a 1 mil (25.4 μm) grid resolution:
```
Δt ≤ 25.4×10⁻⁶ / (3×10⁸ × √3) = 48.9 fs
```

A 10 ns simulation requires 10 ns / 48.9 fs = 204,500 time steps. At each step, every cell in the 3D grid must be updated. For a 200 × 200 × 50 cell grid (2 million cells), each time step involves ~12 million floating-point operations. Total: ~2.5 × 10¹² FLOP—feasible for modern computers but still demanding.

#### 4.2.3 Grid Resolution Requirements

The spatial grid must resolve both the physical geometry and the electromagnetic wavelength:

```
Δ ≤ λ_min / 10    (at minimum, for 1–2% accuracy)
Δ ≤ λ_min / 20    (for < 0.5% accuracy)
```

where λ_min = c / (f_max · √εᵣ) is the shortest wavelength in the simulation.

Additionally, the grid must resolve the smallest physical feature (e.g., trace width, via drill):
```
Δ ≤ min(feature_size) / 3
```

**Example:** Simulating a microstrip trace (5 mil width, εᵣ = 4.2) up to 40 GHz:
```
λ_min = 3×10⁸ / (40×10⁹ × √4.2) = 3.66 mm
Δ ≤ min(3.66 mm / 20, 5 mil / 3) = min(183 μm, 42 μm) = 42 μm ≈ 1.65 mil
```

#### 4.2.4 Perfectly Matched Layer (PML)

The simulation domain must be truncated, but the truncation should not reflect waves back into the domain. The **Perfectly Matched Layer** (Berenger, 1994) is an absorbing boundary condition:

PML creates an artificial anisotropic medium at the boundary that:
1. Has zero reflection coefficient at the PML interface for all angles and frequencies
2. Attenuates waves as they propagate into the PML
3. Is mathematically exact for continuous equations (numerical reflections arise from discretization)

The PML medium has complex coordinate stretching:
```
s̃ᵢ = κᵢ + σᵢ/(αᵢ + jωε₀)
```

where σᵢ increases polynomially from zero at the inner PML boundary to σ_max at the outer boundary.

**Typical PML parameters:**
- PML thickness: 8–16 cells
- Polynomial grading order: 3–4
- σ_max chosen for target reflection (typically −80 dB to −120 dB)

#### 4.2.5 Broadband Simulation

FDTD naturally handles broadband simulation because it operates in the time domain:

1. **Excite** with a Gaussian pulse (broadband source):
   ```
   E_source(t) = E₀ · exp(−(t − t₀)²/(2τ²)) · sin(2πf₀(t − t₀))
   ```
   where τ controls bandwidth and f₀ is the center frequency.

2. **Run** simulation until fields decay to negligible levels

3. **Post-process** via FFT to extract frequency-domain quantities (S-parameters, radiation patterns) at all frequencies simultaneously

**Advantage over frequency-domain methods:** A single FDTD simulation gives results across the entire bandwidth, whereas frequency-domain solvers (FEM, MoM) must solve at each frequency separately.

#### 4.2.6 Commercial FDTD Tools

| Tool | Developer | Key Features | Typical Application |
|---|---|---|---|
| CST Studio Suite | Dassault Systèmes | GPU acceleration, conformal meshing | Connector, antenna, EMC |
| Lumerical FDTD | Ansys/Lumerical | Photonics-optimized, script-based | Silicon photonics, optical interconnects |
| XFdtd | Remcom | MPI parallel, GPU support | Antenna placement, RCS |
| openEMS | Open source | Free, MATLAB/Octave interface | Education, basic PCB analysis |

---

### 4.3 Method of Moments (MoM)

#### 4.3.1 Integral Equation Formulation

MoM solves integral equations derived from Maxwell's equations, relating surface currents to incident fields.

**Electric Field Integral Equation (EFIE):**
```
n̂ × E_inc(r) = n̂ × ∫_S G(r, r') · J(r') dS'
```

where:
- E_inc is the incident electric field
- J(r') is the surface current density (unknown)
- G(r, r') is the dyadic Green's function:
  ```
  G(r, r') = (I + ∇∇/k²) · (e^(−jk|r−r'|)) / (4π|r−r'|)
  ```

**Magnetic Field Integral Equation (MFIE):**
```
J(r) = 2n̂ × H_inc(r) + 2n̂ × ∫_S ∇G × J(r') dS'
```

EFIE is more versatile (works for open and closed surfaces), while MFIE is more efficient for closed conductors.

#### 4.3.2 Basis and Testing Functions

**Basis functions** expand the unknown current:
```
J(r') ≈ Σ aₙ · fₙ(r')
```

| Basis Function | Type | Accuracy | Application |
|---|---|---|---|
| Pulse | Piecewise constant | Low | Simple wire antennas |
| Triangle (rooftop) | Piecewise linear | Medium | 2D planar structures |
| RWG (Rao-Wilton-Glisson) | Divergence-conforming on triangles | High | 3D arbitrary surfaces |
| Higher-order | Polynomial on patches | Very high | Large smooth surfaces |

**Testing functions** determine how the integral equation is enforced:

- **Point matching (collocation):** Test at discrete points. Simple but can miss resonances.
- **Galerkin testing:** Use same functions as basis. More accurate, symmetric matrix.

#### 4.3.3 Matrix Assembly and Solution

The MoM procedure converts the integral equation into a matrix equation:

```
[Z]{I} = {V}
```

where:
- Zₘₙ = ∫∫ fₘ(r) · G(r, r') · fₙ(r') dS dS' (impedance matrix, dense)
- Iₙ = aₙ (unknown current coefficients)
- Vₘ = ∫ fₘ(r) · E_inc(r) dS (excitation vector)

**Key computational characteristics:**
- **Dense matrix:** O(N²) memory, O(N³) solve time (direct), O(N² × iterations) iterative
- **Matrix fill:** Each element requires double surface integration (computationally expensive)
- **Acceleration:** MLFMM (Multi-Level Fast Multipole Method) reduces to O(N log N)

For a structure discretized into N basis functions:

| Method | Memory | Solve Time |
|---|---|---|
| Direct MoM | O(N²) | O(N³) |
| Iterative MoM | O(N²) | O(N² × iter) |
| MLFMM-accelerated MoM | O(N log N) | O(N log N × iter) |

#### 4.3.4 Applications and Commercial Tools

**MoM excels at:**
- Radiation problems (antennas on PCBs, unintentional EMI sources)
- Electromagnetic compatibility (EMC) analysis
- Wire and cable coupling
- Planar structures (patch antennas, FSS)

**Commercial tools:**
- **FEKO** (Altair): Full-wave MoM with MLFMM, hybrid MoM/FEM/FDTD
- **ADS Momentum** (Keysight): 2.5D MoM for planar (PCB/package) structures
- **IE3D** (Mentor/Siemens): 3D MoM for arbitrary metallization
- **NEC** (public domain): Wire MoM for antenna analysis

---

### 4.4 SPICE Integration

#### 4.4.1 Nodal Analysis

SPICE (Simulation Program with Integrated Circuit Emphasis) is the foundation of all circuit simulation. The core algorithm is **nodal analysis** based on Kirchhoff's Current Law (KCL):

At each node n:
```
Σ (currents leaving node n) = 0
```

For a circuit with N nodes (ground = node 0), this yields N−1 equations. In matrix form:

```
[G]{V} = {I}
```

where:
- G is the (N−1) × (N−1) conductance matrix
- V is the vector of node voltages
- I is the vector of current source injections

**Construction of G:**
- Diagonal: Gₙₙ = sum of all conductances connected to node n
- Off-diagonal: Gₙₘ = −(conductance between nodes n and m)

#### 4.4.2 Modified Nodal Analysis (MNA)

Standard nodal analysis cannot handle voltage sources and inductors (their current is unknown). **MNA** augments the system by adding branch current variables:

```
[G  B] [V]   [I]
[C  D] [Ib] = [E]
```

where:
- B, C matrices encode the connectivity of voltage sources/inductors
- Ib is the vector of branch currents through voltage sources/inductors
- E is the vector of voltage source values

**Example:** A circuit with a voltage source Vs between nodes 1 and 2:

```
[G₁₁  G₁₂  1] [V₁]   [I₁]
[G₂₁  G₂₂ −1] [V₂] = [I₂]
[1    −1    0] [Is]   [Vs]
```

where Is is the current through Vs (solved as an additional unknown).

#### 4.4.3 Newton-Raphson for Nonlinear Elements

For circuits with nonlinear elements (diodes, transistors), the nodal equations become nonlinear:

```
f(V) = [G]{V} + {I_NL(V)} − {I_sources} = 0
```

Newton-Raphson iteratively solves this:

```
V^(k+1) = V^(k) − [J(V^(k))]^(−1) · f(V^(k))
```

where J is the Jacobian matrix:
```
Jᵢⱼ = ∂fᵢ/∂Vⱼ = Gᵢⱼ + ∂I_NLᵢ/∂Vⱼ
```

**Convergence criteria:**
- |f(V^(k))| < tolerance (typically 1 pA for currents, 1 μV for voltages)
- |V^(k+1) − V^(k)| < tolerance

**SPICE convergence issues in PCB simulation:**
- Large PDN models (thousands of capacitors in parallel) create ill-conditioned matrices
- Switching regulators with fast edges cause timestep issues
- Fix: Relaxed tolerances (.OPTIONS RELTOL=0.01), GEAR integration, smaller max timestep

#### 4.4.4 Transient Integration Methods

For circuits with reactive elements (C, L), the differential equations are discretized in time:

**Backward Euler (BE):**
```
x(t + Δt) = x(t) + Δt · dx/dt|_(t+Δt)
```
- First-order accurate, unconditionally stable
- Introduces numerical damping (artificial loss)

**Trapezoidal (Trap):**
```
x(t + Δt) = x(t) + (Δt/2) · [dx/dt|_t + dx/dt|_(t+Δt)]
```
- Second-order accurate, unconditionally stable
- No numerical damping but may exhibit ringing artifacts
- Default method in most SPICE implementations

**GEAR (BDF) methods:**
```
Σ αᵢ x(t − iΔt) = Δt · β₀ · dx/dt|_(t+Δt)
```
- Higher-order (2nd to 6th), better accuracy for stiff systems
- Used for circuits with widely separated time constants (e.g., power supply + high-speed signal on same board)

**Adaptive time stepping:** SPICE automatically adjusts Δt based on:
- Local truncation error estimate (compare different order methods)
- Newton-Raphson convergence rate
- User-specified minimum and maximum time steps

#### 4.4.5 IBIS Models for I/O Buffers

IBIS (I/O Buffer Information Specification, per ANSI/EIA-656) provides behavioral models for IC I/O buffers without revealing internal circuit topology (IP protection):

An IBIS model contains:
```
[Pullup]      - I-V curve of pullup transistor
[Pulldown]    - I-V curve of pulldown transistor
[GND_clamp]   - I-V curve of ESD protection to ground
[POWER_clamp] - I-V curve of ESD protection to VCC
[Ramp]        - dV/dt for rising and falling edges
[Waveform]    - V(t) waveforms for specific load conditions
C_comp        - Input/output parasitic capacitance
```

**IBIS simulation accuracy:**
- Adequate for SSO (simultaneous switching output) analysis
- Good for timing (±50 ps typical accuracy)
- Limited for crosstalk and power integrity coupling
- IBIS-AMI (Algorithmic Modeling Interface) extends to equalized SerDes channels (PCIe, USB, Ethernet)

IBIS models are distributed by IC vendors and used in SI tools (Cadence Sigrity, Mentor HyperLynx, Keysight ADS, Ansys SIwave).

---

### 4.5 Monte Carlo Simulation

#### 4.5.1 Fundamentals

Monte Carlo simulation uses random sampling to explore the statistical distribution of circuit/system performance:

**Algorithm:**
1. Define input parameter distributions (e.g., R = 50 Ω ± 5%, normal distribution)
2. Randomly sample N sets of parameters from their distributions
3. Run the deterministic simulation (SPICE, field solver, etc.) for each sample set
4. Analyze the output distribution (mean, σ, yield, histogram)

**Number of runs:** The standard error of the estimated mean decreases as 1/√N:
```
SE = σ_output / √N
```

For 95% confidence in the mean to within ±1% of σ:
```
N ≈ (1.96/0.01)² = 38,416 runs
```

In practice, 1,000–10,000 runs are typical for yield estimation.

#### 4.5.2 Statistical Distributions Used

| Distribution | Parameters | Application |
|---|---|---|
| Normal (Gaussian) | μ, σ | Resistor values, trace width, dielectric thickness |
| Uniform | min, max | Initial estimates, worst-case bounds |
| Log-normal | μ_ln, σ_ln | Breakdown voltage, time-to-failure |
| Truncated normal | μ, σ, min, max | Resistors with ±5% tolerance (truncated at ±3σ) |
| Beta | α, β | Yield fraction, probability parameters |

**Sampling methods:**

| Method | Advantages | Disadvantages |
|---|---|---|
| Random (crude Monte Carlo) | Simple, unbiased | Slow convergence (1/√N) |
| Latin Hypercube Sampling (LHS) | Better space coverage, fewer runs needed | Slightly more complex |
| Quasi-random (Sobol, Halton) | Deterministic, very uniform coverage | Correlated samples possible |
| Importance sampling | Focuses on tail events | Requires prior knowledge of critical region |

#### 4.5.3 Corner Analysis (PVT)

Before Monte Carlo, designers first verify at **process-voltage-temperature corners**:

| Corner | Process | Voltage | Temperature | Critical For |
|---|---|---|---|---|
| TT | Typical | Nominal | 25°C | Nominal performance |
| FF | Fast | V_max | T_min | Maximum speed, hold time violations |
| SS | Slow | V_min | T_max | Minimum speed, setup time violations |
| SF | Slow N, Fast P | Nominal | Nominal | Asymmetric switching |
| FS | Fast N, Slow P | Nominal | Nominal | Asymmetric switching |

**Corner analysis provides worst-case bounds, while Monte Carlo provides the statistical distribution.**

For PCB SI simulation, corners include:
- **Process:** ±10% impedance, ±10% dielectric constant, ±20% loss tangent
- **Voltage:** ±5% supply voltage (affects driver strength)
- **Temperature:** 0°C to 85°C (commercial), −40°C to 125°C (automotive)

#### 4.5.4 Yield Monte Carlo

**Yield estimation:** After N Monte Carlo runs, count the number n_pass that meet all specifications:

```
Ŷield = n_pass / N
```

The 95% confidence interval for yield:
```
CI = Ŷ ± 1.96 · √(Ŷ(1−Ŷ)/N)
```

**Example:** 9,500 out of 10,000 runs pass specification:
```
Ŷ = 0.950
CI = 0.950 ± 1.96 × √(0.950 × 0.050 / 10000)
   = 0.950 ± 0.0043
   = [94.6%, 95.4%]
```

**Application:** In EDA tools (Cadence Virtuoso, Synopsys HSPICE, Keysight ADS), Monte Carlo simulation is used to:
- Verify IC yield before tape-out (process variation in transistor Vth, Leff, tox)
- Validate PCB channel compliance under manufacturing tolerances
- Estimate the eye diagram opening distribution (eye height, eye width at 10⁻¹² BER)

---

### 4.6 Optimisation Algorithms

#### 4.6.1 Gradient-Based Methods

**Steepest Descent:**
```
x^(k+1) = x^(k) − α · ∇f(x^(k))
```
where α is the step size (learning rate) and ∇f is the gradient.

- **Advantage:** Simple to implement
- **Disadvantage:** Slow convergence for ill-conditioned problems (zig-zagging)

**Conjugate Gradient:**
```
x^(k+1) = x^(k) + αₖ · dₖ
dₖ = −∇f(x^(k)) + βₖ · dₖ₋₁
```
where βₖ = ||∇f^(k)||² / ||∇f^(k−1)||² (Fletcher-Reeves formula).

- **Advantage:** Converges in N steps for N-dimensional quadratic (vs. N² for steepest descent)
- **Disadvantage:** Still requires smooth, differentiable objective

**Quasi-Newton (L-BFGS):**
- Approximates the inverse Hessian using gradient history
- Superlinear convergence
- De facto standard for smooth optimization with many variables
- Used in antenna optimization and impedance matching network design

#### 4.6.2 Metaheuristic Methods

##### Genetic Algorithm (GA)

Inspired by biological evolution:

1. **Initialization:** Generate random population of N candidate solutions (chromosomes)
2. **Evaluation:** Compute fitness of each candidate
3. **Selection:** Select parents based on fitness (tournament, roulette wheel)
4. **Crossover:** Combine parent chromosomes to create offspring
5. **Mutation:** Randomly perturb offspring genes
6. **Replacement:** Replace weakest individuals with offspring
7. **Repeat** until convergence

**Parameters:**
- Population size: 50–200 (typical)
- Crossover rate: 0.6–0.9
- Mutation rate: 0.01–0.1
- Generations: 100–1000

**PCB application:** Component placement optimization—minimize total wire length, thermal hotspots, and EMI while satisfying keep-out zones and routing constraints. Each chromosome encodes the (x, y, rotation) of every component.

##### Simulated Annealing (SA)

Inspired by metallurgical annealing:

```
Algorithm:
1. Start with initial solution x, temperature T = T₀
2. Generate neighbor x' by random perturbation
3. ΔE = f(x') − f(x)
4. If ΔE < 0: accept x' (improvement)
   Else: accept x' with probability P = e^(−ΔE/T)
5. Cool: T = α · T (α = 0.95–0.99)
6. Repeat until T < T_min
```

The key feature is accepting worse solutions with decreasing probability, allowing the algorithm to escape local minima early in the search.

**Application:** FPGA placement (Xilinx Vivado uses SA for initial placement), PCB auto-routing.

##### Particle Swarm Optimization (PSO)

Each "particle" in the swarm has position x and velocity v:

```
v^(k+1) = w · v^(k) + c₁r₁ · (p_best − x^(k)) + c₂r₂ · (g_best − x^(k))
x^(k+1) = x^(k) + v^(k+1)
```

where:
- w = inertia weight (0.4–0.9)
- c₁, c₂ = cognitive/social coefficients (typically 2.0)
- r₁, r₂ = random numbers in [0, 1]
- p_best = personal best position
- g_best = global best position found by any particle

**Application:** Antenna geometry optimization (patch dimensions, feed point), impedance matching network design.

#### 4.6.3 Multi-Objective Optimization

Real design problems have multiple competing objectives. A **Pareto-optimal** solution cannot improve one objective without worsening another.

**Example in PCB design:** Minimize insertion loss AND minimize crosstalk AND minimize board area.

Algorithms:
- **NSGA-II** (Non-dominated Sorting Genetic Algorithm II): Most popular multi-objective GA
- **MOEA/D:** Decomposes multi-objective into sub-problems
- **Multi-objective PSO:** Extension of PSO with Pareto archive

The result is a **Pareto front** — a set of optimal trade-off solutions. The designer then selects the best compromise based on priorities.

#### 4.6.4 Comparison of Optimization Methods

| Method | Type | Global/Local | Gradient Required | Speed | Best For |
|---|---|---|---|---|---|
| Steepest Descent | Deterministic | Local | Yes | Fast | Fine-tuning near optimum |
| Conjugate Gradient | Deterministic | Local | Yes | Fast | Smooth, well-conditioned |
| L-BFGS | Deterministic | Local | Yes | Fast | High-dimensional smooth |
| Genetic Algorithm | Stochastic | Global | No | Slow | Discrete/combinatorial, multi-modal |
| Simulated Annealing | Stochastic | Global | No | Slow | Combinatorial (placement, routing) |
| PSO | Stochastic | Global | No | Medium | Continuous, multi-modal |
| Bayesian Optimization | Stochastic | Global | No | Medium | Expensive function evaluations |
| Nelder-Mead (Simplex) | Deterministic | Local | No | Medium | Low-dimensional, noisy objective |

#### 4.6.5 Application Examples in PCB/IC Manufacturing

| Application | Typical Method | Design Variables | Objective(s) |
|---|---|---|---|
| PCB component placement | GA, SA | x, y, rotation of components | Min wire length, min thermal gradient |
| Antenna design | PSO, GA | Patch dimensions, feed position | Max gain, min VSWR, target pattern |
| Impedance matching | Conjugate gradient, L-BFGS | Component values (L, C) | Min |S₁₁| across band |
| Reflow profile | Taguchi + RSM | Ramp rates, soak time, peak temp | Min void, min defects |
| Via array optimization | GA | Via positions, sizes | Min insertion loss, min crosstalk |
| Power supply loop compensation | L-BFGS | R, C values in feedback | Max phase margin, min gain peaking |
| IC floorplanning | SA, GA | Block positions | Min area, min wirelength, min thermal |

---

## Summary: Mathematical Methods Cross-Reference

| Mathematical Tool | Primary PCB/IC Application | Key Software Tools |
|---|---|---|
| Fourier Transform / FFT | Signal spectrum analysis, EMI compliance | MATLAB, Python (NumPy), Oscilloscope firmware |
| Laplace Transform | Transfer function analysis, stability | MATLAB, Mathematica, manual analysis |
| Z-Transform | Digital filter design, ADC/DAC analysis | MATLAB Signal Processing Toolbox, Python (SciPy) |
| Convolution | Channel simulation, TDR deconvolution | Keysight ADS, Cadence Sigrity, MATLAB |
| Complex Impedance | PDN design, impedance matching | Smith chart tools, Keysight ADS, MATLAB RF Toolbox |
| S-parameters | VNA measurement, channel characterization | VNA instruments, Keysight ADS, scikit-rf (Python) |
| Maxwell's Equations | Full-wave EM simulation | HFSS, CST, FEKO, COMSOL |
| Transmission Line Theory | Trace design, impedance control | Polar Si9000, field solvers, Saturn PCB Toolkit |
| Skin Effect | Loss modeling, roughness compensation | Built into all SI/EM tools |
| Statistical Process Control | Manufacturing process monitoring | Minitab, JMP, InfinityQS |
| DoE (Taguchi, RSM) | Process optimization | Minitab, JMP, Design-Expert |
| Weibull / Reliability | Lifetime prediction, qualification | Weibull++, ALTA, ReliaSoft |
| FEM | Thermal, mechanical, electrostatic | ANSYS, COMSOL, Abaqus |
| FDTD | Broadband EM, transient analysis | CST, Lumerical, openEMS |
| MoM | Antenna, EMC, planar structures | FEKO, ADS Momentum, IE3D |
| SPICE | Circuit simulation | LTspice, HSPICE, PSpice, ngspice |
| Monte Carlo | Yield estimation, tolerance analysis | Built into all major EDA tools |
| Optimization | Design automation | MATLAB Optimization Toolbox, modeFRONTIER |

---

> **Note:** The mathematics presented in this section forms an interconnected web. Fourier analysis feeds into S-parameter measurements, which feed into channel models, which are simulated with SPICE using IBIS models, whose statistical variations are analyzed with Monte Carlo, whose results are monitored with SPC charts on the production floor. Mastering these mathematical tools is not merely academic—it is the difference between a PCB that works on the bench and one that works reliably in millions of units across all manufacturing variations and environmental conditions.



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
