# Day 3: motion correction and post-processing

The stage's contract is [`stages/postprocessing`](https://github.com/mcencini/mritogetherthon-pipeline/tree/main/stages/postprocessing).

- `process-055T/`: a hands-on exercise on an anonymised placenta ZEBRA scan
  at 0.55 T: a joint T2*–ADC fit, then a two-compartment T2*–IVIM fit, voxel by
  voxel. Its scan and mask are downloaded separately: unpack them in
  `~/data/zebra-placenta`, outside `~/team`. Its
  [README](process-055T/README.md) says how to run it.
- `ivim-denoise-fit/`: one anonymised slice of placental DWI (19 b-values): noise,
  denoising, and mono-exponential and IVIM parameter maps. Its data is downloaded
  separately, to `~/data/placenta-dwi`. Its [README](ivim-denoise-fit/README.md) says how.
- `moco-phantom/`: motion correction on the day-2 placenta phantom: rigid registration
  for the breathing, non-rigid for the fetal kicks, with the B-spline and VoxelMorph
  registration of the ISMRM motion-correction workshop. Its [README](moco-phantom/README.md) says how.
