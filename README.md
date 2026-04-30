# Enhancement of Natural Convection using Frequency-Controlled Oscillating Air Column

**Course**: CHE212 (Group 11)

## Project Overview

This project investigates the enhancement of natural convection heat transfer using a frequency-controlled oscillating air column. By applying varying frequencies of flow oscillation, the objective is to analyze changes in the convective heat transfer coefficient ($h$) and overall thermal performance typical to cylindrical or pipe geometries. Heat transfer behavior and temperature profiles were recorded at different frequencies.

## Repository Structure

```
├── data/                  # Experimental temperature/time recordings
│   ├── 0_Hz.txt           # Baseline natural convection data
│   ├── 1_Hz.txt
│   ├── 5_Hz.txt
│   └── ... (up to 100_Hz.txt)
├── docs/                  # Project reports and presentations
│   ├── report.pdf         # Comprehensive project report
│   └── che212_group_11_Enhancement of Natural Convection using Frequency-Controlled Oscillating Air Column.pdf
├── notebooks/             # Data analysis scripts
│   └── correct_THC.ipynb  # Jupyter notebook calculating Heat Transfer properties
├── .gitignore
└── README.md              # Project documentation
```

## Setup and Installation

The analysis code is written in Python. Ensure you have Python installed along with Jupyter.
You can install the required packages using `pip`:

```bash
pip install numpy pandas matplotlib jupyter
```

## How to Run

1. Clone the repository to your local machine:
   ```bash
   git clone <your-github-repo-url>
   ```
2. Open Jupyter Notebook or Jupyter Lab in the repository folder:
   ```bash
   jupyter notebook
   ```
3. Navigate to `notebooks/correct_THC.ipynb` and run the cells to reproduce the temperature transients, heat transfer coefficient plots, and comparisons across varying frequencies.
   
*(Note: Be sure your notebook paths are pointing correctly to the `data/` directory to read the experimental `.txt` files.)*

## Methodology

- **Geometry**: The experimental setup assumes a cylindrical model ($D_o \approx 39.86$ mm, $L = 200$ mm).
- **Material Properties**: Density ($\rho$) = 2700 $kg/m^3$, Specific Heat ($C_p$) = 900 $J/kg \cdot K$.
- **Measurements**: Temperature data is continuously recorded via sensors under steady oscillation.
- **Analysis**: The analytical script imports CSV/text data generated from the experiments, plots Transient Temperature variations, calculates transient heat transfer coefficients, and correlates them with the oscillation frequencies.

## Authors & Acknowledgments

- **Group 11**, CHE212
- Extended thanks to all course staff and members who contributed to this experimental evaluation. Please see the detailed report in the `docs/` folder for deeper theoretical background and complete conclusions.
