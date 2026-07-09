# Graph Theory for MEA Recordings of Human Brain Slices — Analysis Notebook

Benchmarking of three functional-connectivity graph-construction methods — **shared spiking**, **Pearson correlation**, and the **spike-time-tiling coefficient (STTC)** — applied to high-density multi-electrode-array (MEA) recordings of adult human neocortical slice cultures. This notebook reproduces the graph-construction, network-metric, statistical, and figure outputs of the accompanying manuscript.

- **Companion manuscript:** *Graph Theory for the Analysis of Micro-electrode Array Recordings of Human Brain Slices — Framework and Benchmarking.*
- **Data:** archived separately on Zenodo — DOI `10.5281/zenodo.21283609` (replace with the minted DOI). See `README_DATA.md`.
- **Code archive DOI:** `` · **Source:** `https://github.com/jonasort/Graph_Theory_Benchmarking_in_human_brain_slices`

---

## Contents

| File | Description |
|------|-------------|
| `graph_theory_on_human_brain_slice.ipynb` | Full analysis pipeline (Sections 1–17). |
| `README.md` | This file. |
| `README_DATA.md` | Description of the input `.pkl` recordings. |
| `LICENSE` | Software licence |

---

## Requirements

The notebook was developed in Google Colab (Python 3.10+) and also runs locally (e.g. macOS with a standard scientific Python environment).

Non-standard packages, installed in Section 1:

```
McsPyDataTools      # reading MCS data structures (McsPy)
python-louvain      # Louvain community detection
scikit-posthocs     # Dunn post-hoc tests
```

Standard stack (already present in Colab; install with `pip` locally):

```
numpy  pandas  scipy  matplotlib  seaborn  networkx  numba
```

`numba` provides the JIT-accelerated STTC kernel. If running **locally**, skip the Google Drive mount in Section 3 (`from google.colab import drive`) and point the paths at a local directory instead.

---

## Data layout

Download the recordings from the Zenodo data deposit and arrange them in three activity-group subfolders (this is how they are already organised in the deposit):

```
<BASE_DATA_DIR>/
├── low_activity/                  MAIN_RECORDING_Dictionary_*.pkl
├── moderate_activity/             MAIN_RECORDING_Dictionary_*.pkl
└── high_synchronized_activity/    MAIN_RECORDING_Dictionary_*.pkl
```

Each `.pkl` is one recording (`MAIN_RECORDING_DICTIONARY`); the loader in Section 4 globs `MAIN*.pkl` in each folder. Full file schema is documented in `README_DATA.md`.

---

## Configuration

Two cells hold everything you need to change:

- **Section 2 — Parameter Configuration.** All graph-construction parameters (bin sizes, weight normalization, STTC lag windows, edge thresholds, network-burst criteria) and the activity/method colour palettes. Nothing is hard-coded downstream — every parameter lives here.
- **Section 3 — Directories.** Set `BASE_DATA_DIR` (containing the three subfolders above) and `OUTPUT_DIR` (where results are written).

Two run switches in the Main Analysis Loop (Section 10):

- `RUN_SWEEP` — `True` runs the full parameter sweep (used for the sensitivity figures); set `False` for a fast test run at default parameters only.
- `RESUME` — `True` loads an existing checkpoint and processes only recordings not yet done.

---

## Running

Execute the sections in order, **1 → 17**:

1. **1–5** — environment, configuration, data loading, MEA coordinates, helper functions.
2. **6–8** — the three graph-construction methods (shared spiking, correlation, STTC).
3. **9–10** — per-recording metric collection and the main analysis loop (with checkpointing).
4. **11** — statistical analysis (Kruskal–Wallis + Dunn/Bonferroni, Cohen's *d*).
5. **12–15** — figures and per-recording sanity checks.
6. **16** — export of configuration, tables, and summaries.
7. **17** — optional animated activity/graph visualisation.

### Checkpointing

The main loop writes a checkpoint after processing, to `OUTPUT_DIR/checkpoints/RESULTS_checkpoint.pkl`, so an interrupted run can be resumed (`RESUME = True`). If a run is interrupted *during* a checkpoint write, the file can be left empty and `load_checkpoint()` will raise `EOFError: Ran out of input`; move the empty file aside (rename to `.corrupt`) and re-run.

---

## Outputs

Written to `OUTPUT_DIR`:

- **Master results:** `RESULTS_full.pkl`, `METRICS_DF.csv`, `SWEEP_DF.csv`.
- **Per-method tables:** `<method>_all_recordings.csv`, `<method>_descriptive_stats.csv`.
- **Statistics:** `trackA_*` (cross-method and per-activity Kruskal–Wallis, Dunn, effect sizes) and `trackB_*` (parameter-sweep tests) CSVs.
- **Figures:** exported as PNG + SVG (+ PDF) with editable fonts.

---

## Reproducing the manuscript figures

The notebook's internal figure numbering maps to the manuscript as follows:

| Notebook section | Manuscript figure |
|------------------|-------------------|
| 12 — Cross-method topology | Fig 3 |
| 12b — Methods × activity | Fig 4 |
| 14 — Parameter sensitivity (per method) | Figs 5–7 |
| 14b — Edge-weight distributions | Fig 8 |
| 14c — Degree distributions | Fig 8 |
| 14d — Method agreement (Jaccard) | Fig 9 |
| 13 — MEA network layout | *(illustrative / verify)* |

---

## Citation

If you use this code, please cite the manuscript and the archived code release:

> \[Authors\]. *Graph Theory for the Analysis of Micro-electrode Array Recordings of Human Brain Slices — Framework and Benchmarking.* \[Journal\], \[year\]. DOI: \[to be added\].
>
> Code archive: Zenodo, DOI `10.5281/zenodo.21283609`.

---

## License

Released under the terms of the `LICENSE` file. The input data are released separately — see `README_DATA.md`.
