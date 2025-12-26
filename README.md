# Quantum Error Correction Simulations using Stim

This repository contains hands-on simulations of quantum error correction codes
implemented using Google’s **Stim** stabilizer circuit simulator. The project
focuses on estimating logical error rates and studying their dependence on code
distance and physical noise under circuit-level error models.

This work is intended as a **beginner-level, learning-oriented project** that
demonstrates practical familiarity with modern quantum error correction
simulation tools and workflows.

---

## Overview

Quantum error correction (QEC) protects logical quantum information by encoding
it into multiple physical qubits. In effective error-correcting codes, logical
error rates are expected to decrease with increasing code distance under
appropriate noise models.

In this project, noisy stabilizer circuits are repeatedly simulated using
Stim, and logical error rates are estimated from the resulting statistics using
decoder-based analysis.

---

## Contents

The repository currently includes:

- **Repetition code simulations**
  - Logical error rate estimation under circuit-level noise  
  - Distance scaling analysis and log-space extrapolation  
  - Decoder-based analysis using PyMatching

- **Surface code simulations (exploratory)**
  - Logical error rates as a function of physical error rate  
  - Qualitative distance dependence under limited sampling  

- **Result interpretation**
  - Interpretation of scaling behavior  
  - Discussion of statistical and computational limitations  

---

## Tools and Libraries

- **Stim** – stabilizer circuit simulation  
- **sinter** – Monte Carlo–style task collection and analysis  
- **PyMatching** – decoding of detection events  
- **Python** – NumPy, SciPy, Matplotlib  

