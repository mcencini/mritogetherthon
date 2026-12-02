# Day 4: analysis

The stage's contract is [`stages/analysis`](https://github.com/mcencini/mritogetherthon-pipeline/tree/main/stages/analysis).

- `qc-segmentation/`: quality control and fully automatic placenta segmentation of
  the day-3 ZEBRA scan, as the pipeline delivers it (preprocessed), with the speakers'
  tools: DTIPlayground's QC, MRIQC, and QSIRecon's tensor and mean-signal kurtosis
  reconstructions. It uses day 3's download, in `~/data/zebra-placenta`. Its
  [README](qc-segmentation/README.md) says how.
