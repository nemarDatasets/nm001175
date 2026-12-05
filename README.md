[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001175-blue)](https://doi.org/10.82901/nemar.nm001175)

# Electroencephalographic Spectral Markers of Internal Attention Functions: Mental Time Travel and Theory of Mind

## What this dataset is

BIDS (raw) EEG dataset: Electroencephalographic Spectral Markers of Internal Attention Functions: Mental Time Travel and Theory of Mind. This deposit contains 29 participant(s); 29 EEG recording(s); task(s): dmntask. Source record: https://doi.org/10.5683/SP4/RIWCTI.
This dataset hosts the data and materials associated with the study "Electroencephalographic Spectral Markers of Internal Attention Functions: Mental Time Travel and Theory of Mind". A manuscript associated with this study is currently under peer-review. Citation to manuscript will be added here once published. Current Abstract: Internal attention, the process of selecting and modulating internally generated information, is involved in both mental time travel (MTT) and theory of mind (ToM). Although past studies have explored the electroencephalographic (EEG) spectral markers of MTT and ToM, it remains underexplored to what extent these markers uniquely reflect MTT and ToM or general engagement of internal attention. In the present study, we examined the spectral markers specific to MTT and ToM compared to a control internal attention condition. This allowed us to characterize spectral neural activity specifically involved in MTT and ToM, while accounting for the common contribution of an internal attention context. We recorded scalp EEG from 29 participants while they performed an experimental task designed to engage MTT, ToM, or Math (internally-oriented control condition). The upstream abstract continues beyond this point in the record.

This BIDS dataset contains 29 recordings (29 BrainVision) from 29 subject labels, 16.4 h of data in total (measured from the file headers).


## Citation and contact

Ain, Yudhajit, LeDrew, Libby, Rai, Simrit, Hofforth, Dakota, Kam, Julia. "Electroencephalographic Spectral Markers of Internal Attention Functions: Mental Time Travel and Theory of Mind". https://doi.org/10.5683/SP4/RIWCTI. This deposit is a signal-identical BIDS conversion of that release.

## Source
Upstream record: Electroencephalographic Spectral Markers of Internal Attention Functions: Mental Time Travel and Theory of Mind, https://doi.org/10.5683/SP4/RIWCTI (CC-BY-NC-SA-4.0), retrieved 2026-12-05.

## What was converted
- Every EEG/physiological recording in BrainVision format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names (`dmn_S<NNN>_task` gives subject `<NNN>` and task `dmntask`). In 4 BrainVision header/marker files (those of recordings S206 and S207) the upstream `DataFile=`/`MarkerFile=` text lines named files without the `_task` suffix that the deposited file names carry (for example `dmn_S206.eeg` instead of `dmn_S206_task.eeg`); these text references were pointed at the file of the same name stem before conversion. No signal byte was changed. The record has a single version (1.0).
- BrainVision files (header, marker and data file) are copied apart from file renaming and the references between the three files (anonymisation edits, if any were made, are listed below); the markers are also listed in `events.tsv`.

- In 29 BrainVision header(s) the recorder's own text lines that held workstation file paths (for example an electrode-position file on the acquisition computer) were replaced by `(workstation path removed)`, and a free-text `[Comment]` block holding such paths was emptied; channel table, markers and data are unchanged.

- Anonymisation edit in BrainVision marker files: the acquisition date/time field of the `New Segment` marker is set to `19000101000000000000` in 29 of the 29 .vmrk files (the NEMAR identifier sanitiser replaces the recording date); marker positions, types and descriptions are unchanged.

- The free-text `[Comment]` block of the BrainVision headers (amplifier set-up and impedance table, which the NEMAR identifier screen flags as possible names) was emptied (the `[Comment]` section header is kept, its text is removed) in all 29 headers; channel table, markers and data are unchanged.

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: 207 .mat file(s); 10 .m file(s); 2 .docx file(s); 2 .tab file(s); 1 .rmd file(s); 1 .xlsx file(s); 1 .txt file(s). See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 500.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-NC-SA-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Study was approved by University of Calgary’s Conjoined Health Research Ethics Board (CHREB 22-0826). (quoted from README.txt of the upstream record; the line break of the original text is replaced by a space)

## At a glance

- 29 participant(s); 29 EEG recording(s); task(s): dmntask; device (sidecar): Brain Products; sampling 500.0 Hz (conversion is signal-identical; details in Conversion above).
