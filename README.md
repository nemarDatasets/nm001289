[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001289-blue)](https://doi.org/10.82901/nemar.nm001289)

# EMG and data glove dataset for dexterous myoelectric control

## What this dataset is

BIDS (derivative) neurophysiology dataset: EMG and data glove dataset for dexterous myoelectric control. This deposit contains 12 participant(s); task(s): fingermovements. Source record: https://doi.org/10.25405/data.ncl.9577598.v1.
This is a derivative BIDS-EMG conversion of the 8th NinaPro database: 16-channel sEMG with inertial (accelerometer, gyroscope, magnetometer) and 18-DOF data-glove signals of nine finger and hand movements, from ten able-bodied subjects and two right-hand transradial amputees. There are 36 recordings (three acquisitions per subject) from 12 subjects and 8.49 h of data, measured from the converted files. The upstream authors resampled every stream to 2 kHz, so the dataset is declared `DatasetType: derivative`.


## Citation and contact

Agamemnon Krasoulis, Sethu Vijayakumar, K. Nazarpour. "EMG and data glove dataset for dexterous myoelectric control". https://doi.org/10.25405/data.ncl.9577598.v1. This deposit is a BIDS conversion of that release in which the signal values are preserved to within the quantisation step of the 24-bit BDF files (see Signals and sampling).

## Source
Upstream record: "EMG and data glove dataset for dexterous myoelectric control", Newcastle University figshare, https://doi.org/10.25405/data.ncl.9577598.v1 (CC BY 4.0), published 2019-08-13.
Data descriptor: Krasoulis A., Vijayakumar S., Nazarpour K., "Effect of User Practice on Prosthetic Finger Control With an Intuitive Myoelectric Decoder", Frontiers in Neuroscience 13:891 (2019), https://doi.org/10.3389/fnins.2019.00891. The upstream record also points to the NinaPro protocol paper (Atzori et al. 2014, https://doi.org/10.1038/sdata.2014.53).

## Mapping of upstream files
- Subject label `sub-NN` = the number in the upstream file name (`SNN_E1_Ak.mat`, zip `DB8_sNN.zip`). The upstream subject table (Ninapro_DB8_SubjectsInformation.csv) numbers the two amputees 21 and 22 and the `subject` variable inside their .mat files says 101 and 102, whereas the record text, the zip names and the file names call them subjects 11 and 12; labels follow the file names, and `participants.tsv` keeps the other two numbers in `upstream_subject_number` and `subject_variable_in_files`.
- Each subject has three acquisitions recorded sequentially (`SNN_E1_A1..A3.mat`; the exercise number is 1 in all files): `run-1`, `run-2`, `run-3` of task `fingermovements`. Upstream: acquisitions 1 and 2 hold 10 repetitions of each movement, acquisition 3 holds 2 repetitions and is recommended as the test set only; acquisition 1 for training, 2 for validation (an out-of-the-box three-way split).
- Task label `fingermovements` follows the record's own description of the purpose of the database: decoding finger position (regression) from EMG during slow finger movements.

## Signals and sampling
- `EMG01`..`EMG16`: 16 active double-differential Delsys Trigno IM sensors in two rows of eight around the right forearm at the radiohumeral joint, no specific muscle targeted; which row each column belongs to is not stated upstream. 48 accelerometer (`ACC01`..`ACC48`, ACCEL), 48 gyroscope (`GYRO01`..`GYRO48`, GYRO) and 48 magnetometer (`MAG01`..`MAG48`, MAGN) columns (three axes x 16 sensors, column order not stated upstream), and 18 calibrated Cyberglove 2 signals (`GLOVE01`..`GLOVE18`, MISC; the glove was worn on the left hand, contralateral to the EMG arm).
- Acquisition rates stated upstream: sEMG 1111 Hz, accelerometer and gyroscope 148 Hz, magnetometer 74 Hz, Cyberglove 100 Hz. The upstream authors upsampled all signals to 2 kHz and post-synchronised them; the files here are at 2 kHz as deposited (SamplingFrequency 2000), with no further resampling.
- Units: not stated on the record page or in the data descriptor text, so every `units` entry is `n/a` and no scaling was applied.
- BDF stores whole seconds of data: 41404 samples of the last partial second of 36 recordings are not in the converted files. Values were written as 24-bit integers with a per-channel physical range that covers the data (largest quantisation step 0.000196 in the file's own numbers); every file was decoded again and compared with the source values.

## Events
`*_events.tsv` has one event per contiguous non-zero run of `restimulus` (`label_source = restimulus`, counter `rerepetition`; the duration of the label is refined a posteriori to the real movement) and of `stimulus` (`label_source = stimulus`, counter `repetition`). Rest (0) is not an event. Movement names are the nine movements listed in the upstream record description (thumb flexion/extension, thumb abduction/adduction, index finger flexion/extension, middle finger flexion/extension, combined ring and little fingers flexion/extension, index pointer, cylindrical grip, lateral grip, tripod grip), with the integer code in `value`.
Upstream warning, copied: because of the slow finger movements and the lack of an extended hold period, this database is intended for estimation/reconstruction of finger movement rather than motion or grip classification; "the use of stimulus/restimulus vectors as target variables should be avoided; these are only provided for the user to have access to the exact timings of each movement repetition".

## Differences between the upstream documentation and the files
- the `subject` variable inside the files of S11 is 101, S12 is 102 (file and zip names, and the record text, say 11, 12), and the upstream subject table numbers the two amputees 21 and 22
- the record text states 10 repetitions per movement in acquisition 2, the repetition counters in the label vectors of sub-11 (run-2) go beyond 10 (events are written as the files hold them).

## What was left out
The per-subject zip archives were unpacked and only the `.mat` recordings were converted. The subject information table was used for `participants.tsv`. The `subject` and `exercise` scalars of the files are not stored.

## Conversion

Converted to BIDS-compliant files (`DatasetType`: `derivative`) using NEMAR NinaPro BIDS-EMG conversion without changing the signal values beyond the 24-bit BDF quantisation step stated in Signals and sampling.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: All experiments were performed in accordance with the Declaration of Helsinki and were approved by the local Ethics Committees of the School of Informatics, University of Edinburgh and School of Engineering, Newcastle University.

## At a glance

- 12 participant(s); task(s): fingermovements (signal values preserved to within the 24-bit BDF quantisation step; details in Signals and sampling above).
