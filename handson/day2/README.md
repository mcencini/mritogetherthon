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
- `day2_dwi_epi_reconstruction_bart.ipynb`: BART from the ground up, on its own
  phantoms: the command line and its files, Cartesian, parallel-imaging,
  partial-Fourier and non-Cartesian reconstruction, then ramp sampling and EPI
  ghost correction. It needs no data, and writes its BART files in the folder it
  runs in: run it from your `team` folder, as `material` is read-only.

Pipeline interfaces:

- simulation stage: [`stages/simulation`](https://github.com/mcencini/mritogetherthon-pipeline/tree/main/stages/simulation)
- reconstruction stage: [`stages/reconstruction`](https://github.com/mcencini/mritogetherthon-pipeline/tree/main/stages/reconstruction)
