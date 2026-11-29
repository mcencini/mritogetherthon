# Day 2: simulation and reconstruction

This folder contains the Day 2 hands-on material:

- `simulation/`: build placenta phantoms, configure motion, and simulate
  diffusion-weighted EPI in KomaMRI (including the hardware-delay / Nyquist-ghost
  exercise).
- `reconstruction/`: reconstruct simulated and measured data with BART.
  See `reconstruction/README.md` for expected outputs.

Main notebooks:

- `simulation/day2_dwi_epi_simulation.ipynb`: setup, phantom preparation,
  and DWI-EPI simulation workflow.
- `reconstruction/day2_dwi_epi_reconstruction.ipynb`: reconstruct diffusion-weighted
  EPI, on a phantom simulated from the day's sequence and on real brain data, with
  BART. Its saved outputs are there to compare against; its own
  [README](reconstruction/README.md) says what to look for.

Pipeline interfaces:

- simulation stage: [`stages/simulation`](https://github.com/mcencini/mritogetherthon-pipeline/tree/main/stages/simulation)
- reconstruction stage: [`stages/reconstruction`](https://github.com/mcencini/mritogetherthon-pipeline/tree/main/stages/reconstruction)
