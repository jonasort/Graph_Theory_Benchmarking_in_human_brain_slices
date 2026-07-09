# MEA Recordings of Human Brain Slices — Dataset

Processed multi-electrode-array (MEA) recordings of adult human neocortical slice cultures, used in *Graph Theory for the Analysis of Micro-electrode Array Recordings of Human Brain Slices — Framework and Benchmarking.*

Each file is one recording, stored as a pickled Python dictionary (`MAIN_RECORDING_DICTIONARY`) containing detected spike times and per-recording metadata. The files are the direct input to the analysis notebook (`README.md`, code archive DOI `10.5281/zenodo.YYYYY`).

- **Recording system:** Multi Channel Systems (MCS) 256-electrode MEA, 16 × 16 layout, 252 active channels.
- **Preparation:** adult human post-operative neocortical slices, recorded as slice cultures.
- **Ethics:** obtained with written informed consent and approval of the local ethics committee (reference **EK-067-20**).

---

## Folder organisation

Recordings are grouped by activity level (data-driven classification; see manuscript Fig 2):

```
<root>/
├── low_activity/                  MAIN_RECORDING_Dictionary_*.pkl
├── moderate_activity/             MAIN_RECORDING_Dictionary_*.pkl
└── high_synchronized_activity/    MAIN_RECORDING_Dictionary_*.pkl
```

**Activity classification** (from mean firing rate FR and network-burst frequency NB):

- **low** — FR < 0.2 Hz **and** NB < 2.0 bursts/min
- **high synchronized** — FR > 1.8 Hz **or** NB > 10.0 bursts/min
- **moderate** — everything else

---

## File naming

```
MAIN_RECORDING_Dictionary_<recording_id>.pkl
```

`<recording_id>` encodes the recording, e.g. date, tissue, slice/chip ID, and drug condition
(example: `2024_cortex_div6_..._5uMgabazine_spont_1`).

---

## File contents

Each `.pkl` unpickles to a dictionary. The fields consumed by the analysis pipeline are:

| Key | Type | Description |
|-----|------|-------------|
| `spikedic_MAD` | dict | `{channel_label: array of spike times in ticks}`. Spikes detected with a median-absolute-deviation (MAD) threshold. |
| `Infos_Recording` | dict | Recording metadata (see below). |
| `Basics` | dict | Summary values, incl. `mean_fr_whole_recording` (Hz). |
| `fr_dic` | dict | Per-channel firing-rate information. |
| `isi_average_dic` | dict | Per-channel mean inter-spike interval. |
| `waveform_means` | dict | Per-channel mean spike waveform. |

`Infos_Recording` contains at least:

| Key | Description |
|-----|-------------|
| `tick` | Sampling tick. |
| `scale_factor_for_second` | Multiplier converting ticks → seconds. |
| `timelengthrecording_s` | Recording duration (s). |
| `slice_id`, `recording_date`, `tissue`, `medium` | Preparation metadata. |
| `drug` | Pharmacological condition (e.g. `nodrug`, `8mMK` = 8 mM potassium baseline, `5uMgabazine` = 5 µM gabazine / GABA-A antagonist). |
| `filename` | Original recording filename. |

Files may contain additional fields from upstream processing; the table above lists those the notebook relies on.

---

## Spike times → seconds

Spike times in `spikedic_MAD` are integers in ticks. Convert to seconds by multiplying by `tick × scale_factor_for_second`:

```python
import pickle, numpy as np

REC  = pickle.load(open('MAIN_RECORDING_Dictionary_<id>.pkl', 'rb'))
tick = REC['Infos_Recording']['tick']
sf   = REC['Infos_Recording']['scale_factor_for_second']

spikes_seconds = {
    ch: np.asarray(t) * tick * sf
    for ch, t in REC['spikedic_MAD'].items()
}

duration = REC['Infos_Recording']['timelengthrecording_s']
firing_rates = {ch: len(t) / duration for ch, t in spikes_seconds.items()}
```

---

## Electrode layout

252 active channels on a 16 × 16 MCS grid. Column labels are `A B C D E F G H J K L M N O P R` (no `I`, no `Q`); rows `1`–`16`. The notebook builds normalised (x, y) coordinates from these labels for spatial plots.

---

## Usage

These files are designed to be used directly with the analysis notebook (see `README.md`). Download the deposit, keep the three-folder structure, and set `BASE_DATA_DIR` to the download location.

---

## Citation

> \[Authors\]. *Graph Theory for the Analysis of Micro-electrode Array Recordings of Human Brain Slices — Framework and Benchmarking.* \[Journal\], \[year\]. DOI: \[to be added\].
>
> Dataset: Zenodo, DOI `10.5281/zenodo.21283609`.

---

## License

Recommended: Creative Commons Attribution 4.0 (CC-BY-4.0), or as stated in the Zenodo record.
