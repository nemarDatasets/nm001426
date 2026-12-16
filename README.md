[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001426-blue)](https://doi.org/10.82901/nemar.nm001426)

# Data from: High-performance brain-to-text communication via handwriting

## Overview

Processed derivative intracortical electrophysiological (`ieeg`) BIDS conversion of 10 ms binned threshold-crossing neural activity (`100 Hz`) from BrainGate clinical trial participant `sub-T5` (two 96-channel Utah microelectrode arrays, 192 electrodes in hand knob precentral gyrus), converted from Dryad (`doi:10.5061/dryad.wh70rxwmv`, version `5`, `CC0-1.0`) and Willett et al. (2021, *Nature*, `doi:10.1038/s41586-021-03506-2`).

Upstream `Datasets/` `.mat` files store continuous multi-block `neuralActivityTimeSeries` (`T x 192` at `100 Hz` across `clockTimeSeries`) rather than 30 kHz broadband voltages. Splitting along contiguous `blockNumsTimeSeries` segments yields **130 continuous BrainVision iEEG recordings** totaling **17.4917 header-measured hours** across 11 session dates.

## Scope: Converted vs Omitted

- **Converted**: All 21 neural `.mat` files under `Datasets/` across `11` sessions (`task-sentences`: 95 blocks, `task-singleletters`: 27 blocks, `task-straightlines`: 8 blocks; 17.4917 h at `100 Hz`, 192 channels `UTAH001`-`UTAH192`) with trial `*_events.tsv` cues/timings.
- **Omitted**: `Datasets/computerMouseTemplates.mat` (2D computer mouse velocity templates), `BigramLM/` language model FST/ARPA files, `RNNTrainingSteps/` time-warped/HMM/checkpoint/Kaldi intermediate ML artifacts, and PDF readme/guide documents remain at Dryad (`doi:10.5061/dryad.wh70rxwmv`); 0 audio or video files exist in this release.

## Limitations

- Signals are binned 10 ms multiunit threshold-crossing counts (`100 Hz`, `units = n/a`), and 3D electrode coordinates are not provided (`x/y/z = n/a`).

## At a glance

- 1 participant (`sub-T5`); 11 sessions; 130 continuous BrainVision iEEG recordings; 192 channels at 100 Hz; 17.4917 h total.

## Ethics & Regulatory Approval

> Participant T5 gave informed consent and was enrolled in the BrainGate2 Neural Interface System clinical trial (ClinicalTrials.gov Identifier: NCT00912041), approved under an Investigational Device Exemption (IDE #G090003) by the US Food and Drug Administration, with permission granted by the Institutional Review Board of Stanford University (protocol #20804).

Source: Willett et al. (2021), Nature doi:10.1038/s41586-021-03506-2; bioRxiv doi:10.1101/2020.07.01.183384 (NCT00912041).
