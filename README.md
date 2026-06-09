# Gaussian Processes for Stellar Radial Velocity Analysis

Gaussian Process modelling applied to stellar radial velocity data, progressing from GP prior sampling to full quasi-periodic stellar activity modelling with MCMC hyperparameter inference on HD41248.

Originally developed as a data analysis in astronomy/physics assignment, shared openly for students and researchers working with Gaussian Processes.

---

## What this does

- **Problem 1:** Draws 5 sample functions from a GP prior with a squared-exponential kernel and visualises the ±2σ prior uncertainty band
- **Problem 2:** Performs GP regression conditioned on 5 noise-free training points; visualises the posterior mean, uncertainty, and posterior samples
- **Problem 3:** Models stellar surface activity in HD41248 RV data using a quasi-periodic GP kernel; runs MCMC to infer η₁, η₃, and jitter s; produces MAP and posterior-marginalised predictions

---

## Repository structure

```
bayesian-spectral-lines/           ← same repo as Project 1
│
├── gaussian_processes_rv.ipynb    # This notebook (Project 2)
│
├── data/
│   └── HD41248_data_Mariana_1_.csv   # HD41248 radial velocity measurements
│
└── results/                       # Output plots
```

> This notebook lives in the same repository as `bayesian_spectral_lines.ipynb` (Project 1),
> since both belong to the same Data Analysis in Astronomy/Physics course.

---

## Requirements

Same as Project 1 — see `requirements.txt`. Additional dependency:

```
emcee>=3.1
corner>=2.2
```

---

## Getting started

```bash
jupyter notebook gaussian_processes_rv.ipynb
```

The HD41248 data file must be in the `data/` folder.

---

## Data

`HD41248_data_Mariana_1_.csv` contains simulated radial velocity data for HD41248:
- Column 1: observation time t [days from first observation]
- Column 2: most probable RV value RV_μ(t) [m/s]
- Column 3: standard deviation σ_n [m/s] (measurement uncertainty)

---

## Scientific background

Stellar surface activity (spots, plages) induces time-dependent wavelength shifts across the stellar spectrum, producing quasi-periodic radial velocity variations. These are indistinguishable from planetary signals at any given time but have different time-dependent structure.

The quasi-periodic kernel used here combines:
- **Squared-exponential decay** (timescale η₂): active regions evolve and decay
- **Periodic component** (period η₃): stellar rotation repeats the pattern
- **Jitter s**: uncorrelated noise floor from instrumental or unmodelled sources

The fixed parameters η₂ = 42.6 days and η₄ = 0.7 encode prior knowledge about the stellar rotation timescale and harmonic complexity.

**Reference:** Rasmussen & Williams (2006), *Gaussian Processes for Machine Learning*, MIT Press — [free PDF](http://gaussianprocess.org/gpml/)

---

## License

MIT — see [LICENSE](LICENSE) for details.
