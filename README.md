# Data set and scripts for EEG pre-processing and statistical analysis in rTMS S1 PwS (EEG)

## Overview

Raw EEG recordings from an exploratory Active-vs-Sham repetitive Transcranial Magnetic
Stimulation (rTMS) randomized controlled trial in persons with chronic stroke.
Source: https://doi.org/10.5281/zenodo.23639153 (CC-BY-4.0)
Creator: Lerín Calvo, Alfredo (Centro Superior de Estudios Universitarios La Salle, Spain)

The EEG measures sensorimotor event-related desynchronization (ERD) and hemispheric
lateralization during voluntary hand movements (affected and unaffected side), recorded
before (ses-pre) and after (ses-post) the rTMS intervention.

## Contents

- 20 subjects (sub-01 through sub-20)
- 2 sessions per subject: ses-pre (baseline), ses-post (after rTMS); 40 sessions and 40 EDF recordings total
- 1 task: task-movement (voluntary hand movements, affected + unaffected side)
- Format: EDF
- Sampling rate: 500 Hz in all 40 recordings (hardware acquisition rate; Cz hardware reference retained)
- Channels: 32 channels in 35 recordings and 25 channels in 5 recordings
- Recording duration: 7.6533 hours total

## Channel labels

The 32-channel recordings contain 25 scalp EEG channels and 7 polygraphic channels
(1A-1R through 7A-7R). The 25-channel recordings contain the scalp EEG channels only.
The 25 scalp channels carry type EEG in each *_channels.tsv file. In the 35/40
recordings containing the 7 polygraphic channels (1A-1R through 7A-7R), those 7
channels are typed MISC and marked status=bad (mostly mains hum / no usable neural signal).
The scalp EEG channels use acquisition-reference suffixes (e.g. "EEG Fp1-Cz") reflecting
the hardware reference electrode at Cz. No spatial re-referencing was applied.

## Task and event markers

The standardized event markers are:

- 1 — Continuity Off
- 2 — Continuity On
- 3 — Event End
- 4 — Event Start
- 5 — Impedance
- 6 — Montage 1) Double Banana
- 7 — Movimiento lado afecto
- 8 — Movimiento lado no afecto
- 9 — Paper Speed 30 mm/sec
- 10 — Start Recording
- 11 — Stop Recording

All 40 EDF+ headers and TAL annotations were audited and contain zero personal
identifiers; they contain only clinical neurophysiology and movement markers.

Note: event strings are kept verbatim in Spanish as they appear in the raw EDF.

## Source files converted

For each subject (ALC1–ALC20) and session (pre/post):
  ALC<n>_<session>/dataEEG.edf → sub-<nn>/ses-<session>/eeg/sub-<nn>_ses-<session>_task-movement_eeg.edf

Converted: 40 of 40 sessions.

## Files quarantined (not included in this deposit)

The following files from the upstream deposit were not included:
- Data_Stroke.xlsx: clinical database linking participant codes to treatment group
  (Active/Sham), clinical scores (FMA, ARAT), and affected hemisphere — excluded as
  a participant crosswalk linking pseudonymous IDs to clinical data
- correcciones_eventos.csv: manual EEG event-time correction map — excluded as
  a participant-level metadata crosswalk
- scripts.zip: Python and R analysis pipeline scripts — excluded (not EEG data)
- results.zip: analysis output tables — excluded (derived results, not raw data)
- figures.zip: manuscript figures — excluded (derived outputs)
- __MACOSX/ and .DS_Store: macOS metadata artifacts — excluded

## Ethics

The research adhered to the Declaration of Helsinki, and was approved by the Regional Drug Research Ethics Committee of the Community of Madrid (internal number: A001). All participants provided written informed consent prior to enrollment. See the companion paper: https://doi.org/10.64898/2026.06.15.26355651.

## Directory layout

```text
LICENSE
README.md
CHANGES
dataset_description.json
participants.tsv
participants.json
.bidsignore
.gitattributes
.gitignore
.nemar/metadata.json
sub-01/ ... sub-20/
  ses-pre/
    sub-##_ses-pre_scans.tsv
    eeg/
      sub-##_ses-pre_task-movement_channels.tsv
      sub-##_ses-pre_task-movement_eeg.edf
      sub-##_ses-pre_task-movement_eeg.json
      sub-##_ses-pre_task-movement_events.json
      sub-##_ses-pre_task-movement_events.tsv
  ses-post/
    sub-##_ses-post_scans.tsv
    eeg/
      sub-##_ses-post_task-movement_channels.tsv
      sub-##_ses-post_task-movement_eeg.edf
      sub-##_ses-post_task-movement_eeg.json
      sub-##_ses-post_task-movement_events.json
      sub-##_ses-post_task-movement_events.tsv
derivatives/neuralreport/
  README.md
  dataset_description.json
  report.html
  summary.json
```


## License

CC-BY-4.0 (Attribution 4.0 International)
See: https://creativecommons.org/licenses/by/4.0/

## Known Source Signal Issues and Event Timing Notes

All recordings match the upstream source deposit (Zenodo record 23639153) without altering the binary signal data:

1. **`sub-01` `ses-pre`:** The recording is flat in approximately 87% of its 1-second windows at the source.
2. **`sub-16` `ses-pre`:** Many channels swing between the amplifier limits (rails) up to approximately 79% of the time at the source.
3. **Polygraphic channels (`1A-1R` through `7A-7R`):** In 35 of the 40 recordings, these seven polygraphic channels were previously typed as `EEG` and marked `good`. They hold mostly mains hum / no usable neural signal in inspected files and have been retyped to `MISC` (`description="Polygraphic channel"`) and marked `status="bad"` (`status_description="mostly mains hum / no usable neural signal"`) in those 35 `*_channels.tsv` files.
4. **Corrected event times (6 events):** The upstream Zenodo deposit (`https://zenodo.org/records/23639153`) includes a supplementary correction file noting corrected times for six events compared to the recorded timestamps; the original file is excluded from the BIDS root and researchers analyzing exact event onsets should consult that correction file in the upstream Zenodo record.
