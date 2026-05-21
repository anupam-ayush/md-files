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
