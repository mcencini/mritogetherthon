## MIBirth data processing

Code to process and analyse MIBirth data: placenta ZEBRA scans at 0.55 T,
combined into one diffusion-relaxation image, then a joint T2*-ADC fit, voxel
by voxel, by least squares and by a small neural network trained on simulated
signals.

### In the environment

Everything it needs is in the environment: there is nothing to install.

1. **The data.** The scans and placenta masks are downloaded separately. Unpack
   them in `~/data/mibirth-zebra-scans`, outside `~/team`: your team's folder is
   committed and sent with your work, and the data must not be. (Elsewhere, set
   `root` in the notebook's first cell.)
2. **The notebook.** Open `process_data.ipynb` in your team's copy,
   `~/team/day3/process-055T`, in the *Python 3* kernel, and run it from the top.

It will:

- find all MIBirth files under `root`
- combine each scan into one 4D image with its gradient table, in
  `root/combined_output`, where the masks go too
- normalise, direction-average, and fit the T2*-ADC model
- train a neural network on simulated signals and compare its maps

The voxel-by-voxel fits take a few minutes for a whole placenta.

### Changes from the original

- `root` points to `~/data/mibirth-zebra-scans`, and a missing folder is reported
  as such.
- `helpers.py`: the Rician objective computes log I0(z) as log I0e(z) + z, the
  same value, as I0 overflows for z above about 710 (bright voxels at SNR 20).
- The notebook's outputs are cleared, and `requirements.txt` is left out: the
  environment has its packages.
