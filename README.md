[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001696-blue)](https://doi.org/10.82901/nemar.nm001696)

# Data set and scripts for EEG pre-processing and statistical analysis in rTMS S1 PwS (EEG)

This BIDS dataset contains all 40 raw EEG recordings from the active versus sham rTMS trial in 20 people with chronic stroke. The authors' scripts, clinical workbook, manual timing corrections, results and figures remain at Zenodo. The derivative in this repository is a NeuralReport quality report.

## Source

Alfredo Lerín Calvo, [Zenodo record 23639153](https://zenodo.org/records/23639153), [DOI 10.5281/zenodo.23639153](https://doi.org/10.5281/zenodo.23639153). This is the second release in Zenodo's version history. The source and this conversion use [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). See LICENSE.

The 40 EDF+ files come from RAW_DATA.zip. The clinical variables and treatment assignments in Data_Stroke.xlsx are outside the scope of this EEG conversion. The upstream README, scripts.zip, results.zip and figures.zip describe the authors' analysis. The recordings here precede their filtering, artifact correction and statistical analysis.

## Sessions and channels

Each person contributed one baseline recording (ses-pre) and one after the intervention (ses-post). The task-movement label covers voluntary movements of the affected and unaffected hands. The recordings total 7.6533 hours at 500 Hz, the rate expected by the source preprocessing script. Conversion preserved the signal samples.

All files contain 25 channels classified as EEG. These include the reference and additional leads beyond the scalp electrodes used in the authors' analysis. The source describes Cz as the acquisition reference. The EDF labels end in -Cz in 39 files and -C4 in sub-20 ses-pre. The EEGReference field follows the labels in each file. The manufacturer is unspecified in the source documentation.

## Signal quality

- In sub-01 ses-pre, the signal is flat in approximately 87% of one-second windows.
- In sub-16 ses-pre, many channels swing between the amplifier limits for up to 79% of the recording.
- These problems are present in the source. Inspect these recordings before estimating movement-related power.
- Each recording has 25 or 32 channels (channel counts [25, 32] across the 40 recordings).
- Of the 40 recordings, 35 include seven additional polygraphic channels (1A-1R through 7A-7R) and five have none. The channel tables classify these auxiliary signals as MISC and flag them as bad for EEG analysis. Across 245 auxiliary traces, 14 were flat in more than half of their one-second windows. Among the others, 219 had a dominant peak at 50 Hz and four at 100 Hz, consistent with mains interference. Eight peaked at 1 Hz and lack a documented sensor assignment. These peaks are the strongest nonzero bins in the median spectrum across one-second windows. Each channel table gives the reason for exclusion.

## Events and manual timing corrections

The event tables contain one row per EDF annotation (457 total). The movement markers are “Movimiento lado afecto” (affected hand, code 7) and “Movimiento lado no afecto” (unaffected hand, code 8). The event sidecars describe all 11 codes, including the recording, montage, impedance and continuity markers. Use the recorded annotation times to examine the original event sequence.

For the authors' analysis, [correcciones_eventos.csv](https://zenodo.org/records/23639153/files/correcciones_eventos.csv) replaces the recorded block boundaries in six recordings (four pre and two post). The six timing fields give the start and end of baseline (basal_ini, basal_fin), unaffected-hand movement (noafecto_ini, noafecto_fin) and affected-hand movement (afecto_ini, afecto_fin), in seconds from recording onset. Use the values in that file to reproduce the authors' block selection. The BIDS event tables retain the original annotations.

## Ethics

The [companion clinical trial preprint](https://doi.org/10.64898/2026.06.15.26355651) states:

> The research adhered to the Declaration of Helsinki (17), and was approved by the “Regional Drug Research Ethics Committee of the Community of Madrid” (internal number: A001). All participants provided written informed consent prior to enrollment.
