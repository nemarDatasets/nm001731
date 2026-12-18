[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001731-blue)](https://doi.org/10.82901/nemar.nm001731)

# ASZED - The African Schizophrenia EEG Dataset

**Source:** Zenodo record 10.5281/zenodo.14178398, version 1 (CC BY 4.0)
**Paper:** Mosaku KS et al. (2025). *Data in Brief*, 62, 111934. https://doi.org/10.1016/j.dib.2025.111934

## Scope and content

This BIDS dataset contains all 1932 raw EEG recordings from the upstream Zenodo
release (version 1). The full study enrolled 153 participants (76 schizophrenia
patients, 77 healthy controls) at two hospital units in Osun State, Nigeria. All
subjects converted; no recordings were omitted. The upstream release also contains
.gnr sidecar metadata files, a keymaps.kmp file, and a nodes.txt/subsets.txt
directory manifest; these are not BIDS-recognized formats and were not included
in this deposit.

**DatasetType: raw.** Signals were acquired with default device filter settings
only (Contec KT-2400 integrated notch, BrainMaster Discovery24-E hardware
defaults). No offline processing was applied.

## Devices and protocols

Two EEG systems were used:

- **acq-ct (Contec KT-2400, 200 Hz)**: subjects sub-002 through sub-078 (n=76).
  Protocol P1.1: four phases per session — eyes-closed resting state (Phase 1,
  ~5 s), arithmetic working-memory (Phase 2, ~35 s), eyes-closed resting state
  repeated (Phase 3, ~5 s), and auditory oddball / mismatch negativity (Phase 4,
  ~40 s). 24 channels: 19 EEG (10-20 international), Pg1/Pg2 auxiliary (MISC),
  EOGR/EOOGL, EMG.

- **acq-dm (BrainMaster Discovery24-E, 256 Hz)**: subjects sub-079 through
  sub-160 (n=77). Protocol P1.2: five phases per session — eyes-closed resting
  state (Phase 1, ~62 s), 40 Hz auditory steady-state response (Phase 2, ~7 s),
  arithmetic working-memory (Phase 3, ~62 s), eyes-closed resting state repeated
  (Phase 4, ~7 s), and auditory oddball / mismatch negativity (Phase 5, ~7 s).
  20 channels: 19 EEG (10-20 international) with linked-ears reference (-LE
  suffix), A2 reference electrode.

## Task labels

| task-        | Paradigm                                      |
|-------------|-----------------------------------------------|
| rest         | Eyes-closed resting state (run-01 and run-02) |
| arithmetic   | Arithmetic working-memory task                |
| mmn          | Auditory oddball (mismatch negativity)        |
| assr         | 40 Hz auditory steady-state response (P1.2)   |

MMN protocol: 1 kHz standard tones (100 ms) with duration/frequency deviants.
ASSR protocol: 40 Hz steady-state auditory stimulation.
Arithmetic task: participants associated numbers with letters and performed
mental calculations; duration varied 10–60 s per participant ability.

## Subjects

153 unique participants; subjects numbered by upstream identifier (sub-002 to
sub-160; identifiers 1 and contiguous ranges near 78/79 were not used in the
upstream dataset). Two recording sites: OAUTHC, Ile-Ife (node OAUTHC_IFE_ILESA)
and Wesley Guild Medical Outpost, Ilesa (implicit in subject numbering, same
node label). Most participants have two or three sessions; some have more.

Clinical assessment used MINI International Neuropsychiatric Interview, PANSS,
and WHODAS 2.0. Subject demographics (age, sex, group, site) are in
participants.tsv.

## Sessions

Sessions (ses-01, ses-02, …) are numbered sequentially per subject. For the
21 subjects with recordings in both subset_2 (arithmetic-annotated, P1.2) and
subset_3 (unannotated P1.2), subset_2 sessions are assigned first (lower
session numbers) followed by subset_3 sessions.

## EEG reference

- **acq-ct (Contec):** reference scheme not specified in upstream record.
- **acq-dm (Discovery24-E):** linked mastoids (A1+A2); -LE suffix in channel
  names denotes Linked Ears reference.

## Ethics

All experimental procedures received approval from the Obafemi Awolowo
University Teaching Hospital College Ethics Committee.

## License

CC BY 4.0 — https://creativecommons.org/licenses/by/4.0/

## Conversion notes

Converted from upstream EDF files at Zenodo record 10.5281/zenodo.14178398.
EDF patient identification, recording information, start date and start time
fields were replaced with anonymous placeholders (X X X X, Startdate X X X X,
01.01.00, 00.00.00). Upstream sidecar .gnr files, keymaps.kmp, nodes.txt, and
subsets.txt were not included; demographics from .gnr files are in
participants.tsv and participants.json.
