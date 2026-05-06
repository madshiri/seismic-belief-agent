# Seismic S-Wave Velocity Belief State

A Bayesian belief state for S-wave velocities on a 3D geospatial grid,
with uncertainty over measurement noise, soil saturation, and the
functional relationship between Vs and soil saturation.

---

## Requirements

Python 3.11+

```bash
pip install numpy pandas pyarrow matplotlib jupyter dask
```

## Running

```bash
jupyter notebook seismic_belief_state.ipynb
```

Run all cells top to bottom. Section 10 generates its own synthetic data
and produces convergence plots inline. No external data files needed.

---

## Input Data Format

CSV files with columns: `lat`, `lon`, `depth`, `soilsat`, `vs`.
Grid coordinates must be pre-defined before ingestion.

---

## Tools

Python · NumPy · pandas · PyArrow · Matplotlib · Dask · Jupyter

---

## Development

Developed with **Claude Sonnet 4.6** (Anthropic) as an AI assistant.
Claude contributed to the mathematical formulation, data structure design,
vectorized ingestion pattern, and notebook structure.
