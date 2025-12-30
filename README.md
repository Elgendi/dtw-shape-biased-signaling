# DTW(shape): Trajectory-aware analysis of biased AT1R signaling

This repository contains the analysis code accompanying the manuscript:

**"LVV-H7 Modulates AT1R Signaling Dynamics Through Pathway-Selective Bias Revealed by Dynamic Time Warping"**

The code implements a dynamics-first framework based on Dynamic Time Warping (DTW)
to quantify trajectory-level divergence in time-resolved signaling assays,
separating amplitude, timing, and shape effects.

## Contents
- DTW(shape) computation
- Bootstrap uncertainty estimation
- Sensitivity analysis to alignment constraints
- Reproduction of all figures in the manuscript

## Reproducibility
An executable Google Colab notebook is provided to enable full reproduction of
the analyses without local software installation.

## Requirements
Python ≥ 3.9  
numpy, scipy, matplotlib, seaborn, tslearn

## Usage
Run the notebook sequentially in Google Colab or in a local Jupyter environment.
# dtw-shape-biased-signaling
