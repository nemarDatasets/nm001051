[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001051-blue)](https://doi.org/10.82901/nemar.nm001051)

# fNIRS Reading Datas: hemoglobin concentration time series

## What this dataset is

BIDS (`DatasetType`: `derivative`) functional near-infrared spectroscopy (fNIRS) dataset converted from the Zenodo Version 1 release *"fNIRS Reading Datas"* (`https://doi.org/10.5281/zenodo.15569253`, https://zenodo.org/records/15569253) accompanying Akıncıoğlu & Aydemir (2025, *PLOS ONE*, `https://doi.org/10.1371/journal.pone.0326359`). Because the published Zenodo title (`"fNIRS Reading Datas"`, 19 characters) is shorter than NEMAR's 25-character minimum `Name` length, `Name` retains `"fNIRS Reading Datas"` verbatim at the start and appends `": hemoglobin concentration time series"` to state what was converted, while the exact upstream title `"fNIRS Reading Datas"` is cited below.

The deposit contains temporal-cortex fNIRS preprocessed hemoglobin concentration time series from 15 healthy adults (`sub-01` through `sub-15`) performing an English reading-comprehension task (30 reading-passage trials per participant, 450 trials total, 5.845 hours). Recordings were acquired with a NIRx NIRSport2 system at 10.1725 Hz across 20 measurement channels (8 sources, 8 detectors over temporal cortex) and are distributed upstream solely as **preprocessed oxygenated (`HbO`), deoxygenated (`HbR`), and total hemoglobin (`HbT`) concentration time series** — **not raw dual-wavelength optical-intensity measurements** — labeled by comprehension outcome (`understood` / `not_understood`).

## Source and license

- Upstream dataset title: `fNIRS Reading Datas`
- Source record (Version 1): https://zenodo.org/records/15569253 (`https://doi.org/10.5281/zenodo.15569253`, `DOI: 10.5281/zenodo.15569253`, `Version: 1`)
- Creators: AKINCIOĞLU, Ural; Aydemir, Onder
- License on the source record: `CC-BY-4.0` (Creative Commons Attribution 4.0 International)
- Primary publication: Akıncıoğlu U, Aydemir Ö. *An ICEEMDAN and SAX-based method for determining English reading comprehension status using functional near-infrared spectroscopy signals.* PLOS ONE (2025), https://doi.org/10.1371/journal.pone.0326359 (PMC12286323)

## Contents

- Participants: exactly 15 healthy adults (`sub-01` through `sub-15`; `participants.tsv` lists `participant_id`).
- Recordings: exactly 450 BIDS-NIRS SNIRF derivative recordings (`sub-*/nirs/`, 30 trials per participant, `task-reading`, `run-01`..`run-30`), totaling 5.845 hours (11.01–123.08 s per trial).
- Device and sampling: NIRx NIRSport2, 10.1725 Hz (10.17 Hz rounded).
- Channels and signal type: Each recording has 60 channels: 40 NIRS channels (`20 HbO` typed `NIRSCWHBO` + `20 HbR` typed `NIRSCWHBR`) and `20 HbT` channels typed `MISC` in `*_channels.tsv`. All 450 `*_channels.tsv` files use neutral names `ch01`..`ch20` within each of the `hbo`, `hbr`, and `hbt` blocks, and record `source` and `detector` as `n/a` in every row. All 450 SNIRF files record `sourceIndex` and `detectorIndex` as `0` (unknown) in every measurement list. Physical channel-to-(source, detector) wiring pairs are not tabulated in the source `.mat` files; the logical probe labels remain S1..S8 and D1..D8.
- Signal units and status: Preprocessed hemoglobin concentration time series only (no raw optical intensity in the upstream source); `wavelength_nominal` = `n/a`; `units` = `n/a` (not stated upstream; no units invented); `status` = `good`.
- Events: 450 `*_events.tsv` files labeling reading-passage comprehension status (`understood`, `not_understood`).

## Directory layout

```text
dataset_description.json
participants.tsv
README
CHANGES
LICENSE
.gitattributes
.github/
.nemar/metadata.json
sub-01/nirs/ ... sub-15/nirs/
```

The 15 subject directories contain the 450 recordings and their BIDS-NIRS sidecars. No processing-script directory or derivative output directory is bundled with this dataset.

## Conversion and DatasetType reconciliation

The 450 reading-passage trials from the source Zenodo Version 1 `.mat` files (`https://doi.org/10.5281/zenodo.15569253`) were converted into BIDS-NIRS SNIRF containers (`sub-*/nirs/`) preserving the numerical `HbO`, `HbR`, and `HbT` sample arrays and writing comprehension outcome labels to `*_events.tsv`. Because the upstream release provides derived hemoglobin concentration time series rather than raw optical intensities, `DatasetType` in `dataset_description.json` (and `.nemar/metadata.json`) is set to `"derivative"`. Physical concentration units (such as molarity or molarity-pathlength product) are not specified in the upstream `.mat` files or Zenodo metadata and are therefore recorded truthfully as `n/a` without inventing units.

## Known limitations

- Signal representation and units: the upstream Zenodo release provides preprocessed hemoglobin concentration time series (`HbO`, `HbR`, `HbT`) rather than raw optical-intensity data, and does not state physical units (`units` = `n/a`). Because the SNIRF files store hemoglobin time series with 0 optical wavelengths, MNE-Python `read_raw_snirf` (which requires >=2 optical wavelengths for continuous-wave amplitude SNIRF) cannot load them as continuous-wave optical-amplitude data.
- Channel wiring: exact channel-to-(source, detector) physical wiring pairs are not tabulated in the source `.mat` files. Accordingly, all 450 `*_channels.tsv` files use neutral names `ch01`..`ch20` for each signal type and set `source` and `detector` to `n/a`; all 450 SNIRF files set `sourceIndex` and `detectorIndex` to `0` (unknown). The probe retains the eight logical source labels S1..S8 and detector labels D1..D8, consistent with the optodes metadata (`NIRSCoordinateSystem`: `Other`, `NIRSCoordinateUnits`: `n/a`).
- `participants.tsv` lists `participant_id` only; cohort summary statistics are reported in the published article (`https://doi.org/10.1371/journal.pone.0326359`).

## Ethics

> The participants were required to sign written informed consent documents before the experimental tests. All participants were volunteers and were not offered financial compensation for participation. The Karadeniz Technical University Faculty of Medicine Scientific Research Ethics Committee approved the data collection process. The recruitment period for this study started on September 13, 2022, and ended on December 12, 2022.

Source: Akıncıoğlu & Aydemir (2025), *PLOS ONE*, https://doi.org/10.1371/journal.pone.0326359 (PMC12286323).

## Citation and contact

AKINCIOĞLU, Ural, & Aydemir, Onder (2025). "fNIRS Reading Datas" (Version 1). Zenodo. https://doi.org/10.5281/zenodo.15569253 (https://zenodo.org/records/15569253), and Akıncıoğlu, U., & Aydemir, Ö. (2025), *PLOS ONE*, https://doi.org/10.1371/journal.pone.0326359.

## At a glance

- 15 participants; 450 BIDS-NIRS SNIRF derivative recordings (`DatasetType`: `derivative`); preprocessed hemoglobin concentration time series (`20 HbO` + `20 HbR` + `20 HbT`, physical `units` = `n/a` as unstated upstream; not raw optical intensity); NIRx NIRSport2 at 10.1725 Hz (10.17 Hz rounded); 5.845 hours total; task: `reading`.
