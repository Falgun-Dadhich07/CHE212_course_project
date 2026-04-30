# Enhancement of Natural Convection using Frequency-Controlled Oscillating Air Column

**Course**: CHE212 (Group 11)

## Project Overview

This project empirically investigates and quantifies the enhancement of the convective heat transfer coefficient ($h$) of a solid aluminium cylinder subjected to vibrating air inside a column. The study compares forced acoustic cooling across a frequency spectrum (0 Hz to 100 Hz) against a natural convection baseline (0 Hz) to observe frequency-dependent enhancements in thermal dissipation.

Specifically, the experiment identifies the optimal resonant frequency to maximize heat transfer via acoustic (Rayleigh) streaming, as well as validating the theoretical limitations of "flow freezing" occurring at excessive boundary oscillation rates.

## Scientific Background and Methodology

The experimental setup consists of a coaxially suspended aluminium cylinder within a PVC pipe, instrumented with 5 equidistantly spaced temperature sensors. Heat is induced via Joule heating. Once steady-state thermal equilibrium is reached, the power is disconnected and a programmable speaker emits pure sine waves at specific test frequencies, logging the transient temperature decay.

### Lumped Capacitance Validation 
The analysis is validated under the **lumped capacitance model**. The Biot number ($Bi$) for the aluminium rod remained extremely low (ranging from 0.000194 to 0.000420) across all frequencies ($Bi \ll 0.1$), allowing the safe assumption that the temperature gradient inside the solid cylinder is negligible.

### Analytical Approaches
The convective heat transfer coefficients were calculated using two corroborating methods based on the First Law of Thermodynamics:
1. **Iterative Optimization:** Minimizing Mean Squared Error of the decay curve.
2. **Direct Integration Method:** Directly solving for $h$ via an integral energy balance over the cooling phase timeline. 

## Experimental Data

The repository contains raw experimental data captured by the temperature sensors during the transient cooling phases. 

* The `data/` directory contains `.txt` data files formatted by frequency (e.g., `0_Hz.txt`, `10_Hz.txt`, `60_Hz.txt`).
* `0_Hz.txt` serves as the baseline representing pure natural convection.
* Files from `1_Hz.txt` to `100_Hz.txt` show the thermal decay profiles when subjected to forced acoustic waves.

## Key Results and Conclusions

The experiment successfully proved that acoustic streaming dramatically enhances the natural convective heat transfer coefficient in a non-linear relationship with frequency. 

1. **Optimal Resonant Frequency (60 Hz):** Peak thermal dissipation was achieved at 60 Hz. The measured heat transfer coefficient ($h$) reached **~37.42 W/m²·K**, representing a massive **~132% increase** over the baseline natural convection state (16.10 W/m²·K). This maximization is attributed to pressure antinodes driving intense Rayleigh streaming vortices that strip away the thermal boundary layer.
2. **Flow Freezing (>60 Hz):** Beyond 60 Hz, the convective coefficient degraded (dropping back down to ~30.16 W/m²·K at 100 Hz). This confirmed the fluid-dynamic phenomenon of "flow freezing" — where the characteristic oscillation time becomes shorter than the viscous diffusion time, meaning the fluid displacement cannot keep pace with the acoustic vibration, allowing the thermal resistance layer to recover.

Both the Iterative Optimization and Direct Integration methodologies yielded highly correlated parameters, strongly validating the integrity and accuracy of the experimental data. 

## Repository Structure

```
├── data/                  # Transient temperature decay data from sensors
│   ├── 0_Hz.txt           # Baseline natural convection data
│   ├── 1_Hz.txt
│   ├── ...                # Various acoustic frequencies (up to 100_Hz.txt)
├── docs/                  # Original Academic Reporting
│   ├── report.pdf         # Comprehensive project report & equations
│   └── che212_group...pdf # Presentation slides
├── notebooks/             
│   └── correct_THC.ipynb  # Jupyter notebook calculating Heat Transfer properties
├── .gitignore
└── README.md              # Project documentation
```

## Authors

**CHE212 - Group 11**

Falgun Dadhich | Thorat Prathmesh Shyam | Smira Jaitley | Rajinder Kumar

Please refer to the technical report & presentation slide stored in the `docs/` folder for the exact thermodynamic equations and detailed theoretical derivations.
