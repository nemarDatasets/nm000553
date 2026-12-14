[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000553-blue)](https://doi.org/10.82901/nemar.nm000553)

# Stunting in Infancy: visual working memory fNIRS recordings

Source title: Stunting in Infancy

## Upstream source and related publication

- **Upstream OSF dataset (`SourceDatasets`):** Samuel H. Forbes, Sobanawartiny Wijeakumar, and John P Spencer (2023). *Stunting in Infancy*. OSF, https://osf.io/kc3n8/ (DOI: https://doi.org/10.17605/OSF.IO/KC3N8; Version: `2023-08-31`; License: `CC-BY-4.0`).
- **Related publication (`ReferencesAndLinks`):** Sobanawartiny Wijeakumar, Samuel H. Forbes, Vincent A. Magnotta, Sean Deoni, Kiara Jackson, Vinay P. Singh, Madhuri Tiwari, Aarti Kumar, and John P. Spencer (2023). *Stunting in infancy is associated with atypical activation of working memory and attention networks*. *Nature Human Behaviour*, https://doi.org/10.1038/s41562-023-01725-3 (`PMC10730391`).

## Overview and scope of this BIDS-NIRS conversion

This repository is a BIDS-NIRS (`BIDS 1.10.0`, `DatasetType: raw`, SNIRF) conversion of `375` functional near-infrared spectroscopy (`fNIRS`) recording files across `223` infant participant labels (`63.32` hours total) recorded during a visual working memory task (`task-vwm`, `run-1` through `run-6`) in rural India.

- **Included recordings and channels:** `223` participant directories (`participants.tsv`) containing `375` continuous-wave `SNIRF` recordings (`72` `NIRSCWAMPLITUDE` channels per recording: `36` source-detector pairs across `12` sources and `20` detectors at `690.0` nm and `830.0` nm, `units: V`, sampled at `25.0 Hz`), accompanied by `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_events.json`, and `*_scans.tsv` sidecars, plus a sanitized 4-file `derivatives/neuralreport/` quality-control summary (`375 / 375` recordings loaded, `0` bad channels).
- **Omitted non-fNIRS upstream components:** Companion structural/template MRI components (`ClipToBrain MRI files`, `ClipToBrain Template files`, `Supp Stdev15 ClipToBrain MRI files`), `Text and Behavioural files`, and repository documentation (`Overview_Of_OSF_Repository.pdf`) on OSF project `kc3n8` are not included in this fNIRS-only BIDS tree and remain available at https://osf.io/kc3n8/.

## What was changed during BIDS conversion

- Signal arrays, time vectors, nominal wavelengths (`690.0` and `830.0` nm), and probe optode positions inside each SNIRF file were copied unchanged from the upstream source files.
- SNIRF `metaDataTags` were reduced to subject ID, units, measurement date/time, and device tags, with measurement date and time cleared (`unknown`, `scans.tsv` `acq_time` set to `n/a`).
- Subject, task (`vwm`), and run labels were derived from the upstream file names while replacing any personal-name strings with de-identified BIDS participant labels (`participants.tsv`, `participants.json`).

## Optode positions and events

- **Optode positions:** Probe geometry and optode positions are preserved inside each SNIRF file (`probe` group, units per `LengthUnit`) as distributed upstream. Separate `optodes.tsv` / `coordsystem.json` files are omitted because the upstream release does not specify the external coordinate frame.
- **Stimulus events:** Event onsets in `*_events.tsv` were extracted from the upstream Homer `s` stimulus matrices; because upstream condition labels and stimulus durations are not specified in those matrices, event durations are recorded as `0`.

## Ethics

Ethics approval statement, quoted verbatim from the Methods of Wijeakumar et al. (2023, *Nature Human Behaviour*, https://doi.org/10.1038/s41562-023-01725-3; `PMC10730391`):

> The research complies with all relevant ethical regulations. Approval for this study was provided by the Institutional Ethics Committee at the Community Empowerment Lab (CELIEC/2017002), Lucknow, India.

## Citation and licence (`CC-BY-4.0`)

- **Upstream data citation:** Samuel H. Forbes, Sobanawartiny Wijeakumar, John P Spencer (2023). "Stunting in Infancy". OSF, https://osf.io/kc3n8/ (https://doi.org/10.17605/OSF.IO/KC3N8). Licensed under Creative Commons Attribution 4.0 International (`CC-BY-4.0`), covering the converted BIDS-NIRS recordings and generated `derivatives/neuralreport/` quality-control files.
- **Related article citation:** Wijeakumar et al. (2023). "Stunting in infancy is associated with atypical activation of working memory and attention networks". *Nature Human Behaviour*, https://doi.org/10.1038/s41562-023-01725-3.

## At a glance

- `223` participants; `375` continuous-wave SNIRF recordings (`63.32` hours); task: `vwm`; `72` channels (`12` sources, `20` detectors, `690`/`830` nm); sampling rate: `25.0 Hz`; device sidecar: `n/a`.
