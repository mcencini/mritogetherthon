# Day 3: motion correction and post-processing

The stage's contract is [`stages/postprocessing`](https://github.com/mcencini/mritogetherthon-pipeline/tree/main/stages/postprocessing).

- `process-055T/`: MIBirth placenta ZEBRA scans at 0.55 T, combined into one
  diffusion-relaxation image, then a joint T2*-ADC fit, voxel by voxel, by least
  squares and by a small neural network. Its scans and masks are downloaded
  separately: unpack them in `~/data/mibirth-zebra-scans`, outside `~/team`.
  Its [README](process-055T/README.md) says how to run it.
