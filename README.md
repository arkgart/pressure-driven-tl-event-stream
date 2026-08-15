# Pressure-driven deterministic T/L event stream

This repository contains a self-contained numerical experiment that replaces a
synthetic energy clock with a dynamics-generated event stream from a filtered
three-dimensional compressible Navier--Stokes calculation.

The notebook derives the transverse/longitudinal state identity, constructs 15
persistent Fourier packets, accumulates each packet's signed pressure-share
action, and emits `T` or `L` at equal-action first passages. It then compares
temporal patterns with product, exact fixed-census, eventizer-aware,
packet-stratified, phase/window, grid, and time-step controls.

## Files

- `pressure_driven_tl_temporal_patterns.ipynb` — fully executed notebook with
  tables, figures, numerical checks, and interpretation.
- `pressure_driven_tl_temporal_patterns.py` — Jupytext percent-format source
  corresponding exactly to the notebook.

The notebook uses only NumPy, pandas, Matplotlib, IPython, and
`matplotlib-inline`. It reads no external data or local project modules.
