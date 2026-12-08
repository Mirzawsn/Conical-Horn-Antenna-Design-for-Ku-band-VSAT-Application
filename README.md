# Conical-Horn-Antenna-Design-for-Ku-band-VSAT-Application
Designing conical horn as a parabolic feeder which used for VSAT application through CST Studio

Electromagnetic modeling, parameter optimization, and 3D radiation pattern analysis of a dual-wideband corrugated horn antenna for C-band and Ku-band VSAT applications using **CST Studio Suite**.

---

## 📋 Overview

This repository contains the simulation models, 3D farfield results, and parametric sweep data for a conical/axial corrugated horn antenna fed by a circular waveguide (`WC 59` standard port). The design targets stable gain, low cross-polarization, and wide impedance bandwidth across C-band and Ku-band frequencies.

### Key Simulation Metrics & Outputs
* **3D Farfield Radiation Patterns:** Gain and Directivity distributions across the solid angle[cite: 1].
* **Principal Plane Cuts:** Farfield Directivity at $\phi = 0^\circ$ ($\text{E-plane}$) and $\phi = 90^\circ$ ($\text{H-plane}$)[cite: 1].
* **Beamwidth Analysis:** Angular 3 dB half-power beamwidth (HPBW) stability over the operating frequency sweep[cite: 1].
* **Impedance Matching:** Reflection coefficient ($S_{11}$) and VSWR characterization at the waveguide excitation port.

---

## 🛠️ Software & Tools

* **CST Studio Suite** (Time Domain / Frequency Domain Solver)
* **MATLAB** (Pre-processing geometric dimensions & post-processing farfield data)

---
