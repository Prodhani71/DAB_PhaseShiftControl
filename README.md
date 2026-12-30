# PFC-Fed Isolated Dual Active Bridge (DAB) Converter for Data Center Power Supply Applications

This repository contains the modelling, simulation, and closed-loop control of a **1 kW, 230 V AC → 400 V DC → 48 V DC** two-stage power conversion system in **MATLAB/Simulink**, designed for data center server power supply applications.

The front-end **Single-Phase Boost PFC** stage regulates the intermediate 400 V DC link while shaping the input current for high power factor and low THD. The downstream **Isolated Dual Active Bridge (DAB)** stage provides galvanic isolation and regulates the 48 V DC output using closed-loop **Single-Phase-Shift (SPS)** modulation.

---

## 1. System Architecture & Specifications

```
230 V AC, 50 Hz ──► [Diode Bridge + Boost PFC] ──► 400 V DC Link ──► [Isolated DAB (100 kHz)] ──► 48 V DC, 1 kW
```

| Parameter | Symbol | Value |
| :--- | :---: | :---: |
| Grid Input Voltage / Frequency | $V_{in}$ / $f_g$ | 230 V AC RMS, 50 Hz |
| Intermediate DC-Link Voltage | $V_{dc}$ | 400 V DC |
| Output Voltage | $V_o$ | 48 V DC |
| Rated Output Power | $P_o$ | 1 kW ($I_o \approx 20.8\text{ A}$, $R_L \approx 2.30\ \Omega$) |
| DAB Switching Frequency | $f_s$ | 100 kHz ($T_s = 10\ \mu\text{s}$) |
| Control Strategy (PFC) | — | Dual-loop PI (Outer $V_{dc}$ + Inner $i_L$) |
| Control Strategy (DAB) | — | Closed-loop Single-Phase-Shift (SPS) |

---

## 2. Stage-by-Stage Implementation

### Stage 1: Single-Phase Boost PFC Front End
A diode bridge rectifier followed by a boost converter shapes the inductor current to follow the rectified grid voltage:
* **DC-Link Regulation:** Outer PI voltage loop maintains $V_{dc} = 400\text{ V}$.
* **Power Factor Correction:** The outer loop output multiplies $\vert{}V_{in}\vert{}$ (scaled by gain $K$) to generate a rectified sinusoidal current reference for the inner PI current loop.
* **Power Quality Metrics:** Tracks input Power Factor (PF), active/apparent power ($P$, $S$), and input current Total Harmonic Distortion (THD).

> **Note on Power Flow:** While the DAB stage itself is structurally capable of bidirectional power transfer, the front-end **diode bridge + boost PFC** restricts the overall two-stage PSU to **unidirectional** power flow (AC grid → 48 V DC load).

### Stage 2: Isolated Dual Active Bridge (DAB) DC-DC Converter
Two active full bridges connected across a high-frequency transformer and series leakage inductance ($L$) step the voltage down from 400 V to 48 V with galvanic isolation:
* **Power Transfer (SPS):**
  $$P = \frac{n V_1 V_2\,\phi(\pi - \vert{}\phi\vert{})}{2\pi^2 f_s L} \qquad \left(\vert{}\phi\vert{} \le \frac{\pi}{2}\right)$$
* **Phase-Shift Control:** A PI output-voltage controller regulates $V_o = 48\text{ V}$ by adjusting the phase-shift angle $\phi$ around a `0.75 rad` ($\approx 43^\circ$) feedforward bias. The phase shift is converted to a time delay via:
  $$t_d = \frac{\phi}{2\pi f_s} = \frac{\phi}{2 \times 10^5 \pi}$$
* **Hardware Context:** Idealized IGBT/diode blocks are used in this Simulink study. In practical 100 kHz, 400 V → 48 V server PSUs, **SiC/GaN or superjunction MOSFETs** (primary) and **synchronous MOSFETs** (secondary) are preferred to minimize switching and conduction losses.

---

## 3. Why 48 V Distribution in Data Centers?
Raising the server rack bus from **12 V to 48 V** reduces current by $4\times$ for the same power level, cutting $I^2R$ distribution copper losses by **$16\times$** while remaining within safe extra-low voltage limits.

---

## 4. How to Run the Simulation
1. Open MATLAB and ensure **Simulink** and **Simscape Electrical (Specialized Power Systems)** are installed.
2. Open the `.slx` model file in Simulink.
3. **Solver Recommendation:** The default `powergui` sample time is set to **Discrete `1e-6 s`**. Because $f_s = 100\text{ kHz}$ ($T_s = 10\ \mu\text{s}$), reducing the sample time to **`5e-8 s`–`1e-7 s`** is recommended for accurate phase-shift resolution and cleaner inductor current waveforms.
4. Click **Run** and inspect the scopes for:
   * Input voltage $V_{in}$, input current $I_{in}$, PF, and THD.
   * Intermediate DC-link voltage $V_{dc}$ (400 V).
   * DAB primary/secondary transformer voltages and leakage-inductor current.
   * Regulated output voltage $V_o$ (48 V) and load power.

---

## Author
**Dipak Chandra Roy Prodhani**  
M.Tech, Power Engineering — Indian Institute of Technology Guwahati
