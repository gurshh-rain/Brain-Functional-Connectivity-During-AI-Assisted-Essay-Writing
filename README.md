# Brain Functional Connectivity During AI-Assisted Essay Writing

An EEG surface-recording study analysing OpenNeuro ds008496
(*Brain Connectivity Based on EEG of Student Learning Processes Using Gen-AI*).
Preprint manuscript: August 2026.

## What this repo contains

```
.
|- main.ipynb                # Full preprint (markdown + executable analysis)
|- src/
|  |- pipeline.py            # EEG load -> preprocess -> PSD -> gamma coherence
|  |- figures.py             # Publication-quality figures from subject_summary.csv
|- download_all.py           # One-shot S3 downloader for all 15 .set/.fdt files
|- ds008496/                 # OpenNeuro dataset (15 subjects, 14-channel EPOC X)
|- subject_summary.csv       # Per-subject features (alpha/beta/gamma relative power, gamma coherence)
|- group_statistics.csv      # Welch t / Mann-Whitney U / BH-FDR per feature
|- figures/                  # 5 PNGs (durations, PSD, topomaps, connectivity, ROC+CM)
```

## Data

- **Source**: OpenNeuro ds008496, https://openneuro.org/datasets/ds008496
- **Hardware**: 14-channel Emotiv EPOC X, 256 Hz
- **Participants**: 15 students (ages 20-22)
- **Tasks**:
  - `activeai` (n = 8) - active essay writing with generative-AI assistance
  - `passiveai` (n = 7) - passive reading of AI-assisted essay content

The original dataset does not include a per-subject AI-amount label, so this
preprint frames the comparison as an active-vs-passive cognitive engagement
contrast, not "minimal AI vs. extensive AI".

## Quick start

```bash
# 1. Fetch the .set/.fdt files (one-time, ~1.5 GB)
python download_all.py

# 2. Run the end-to-end pipeline -> subject_summary.csv
python src/pipeline.py

# 3. Regenerate all figures from the CSV
python src/figures.py

# 4. Or just run the notebook end-to-end
jupyter nbconvert --to notebook --execute main.ipynb --inplace
```

## Methods

1. **Load** EEGLAB `.set` headers with `scipy.io.loadmat`; read the companion
   `.fdt` binary as int16 and reshape to `(samples, channels, 2)` where
   dim-2 is `(eeg, marker)`.
2. **Preprocess**: 0.5-80 Hz zero-phase Hamming-windowed FIR bandpass, 50 Hz
   IIR notch (Q = 30), common-average reference across the 14 EEG channels.
3. **Equal window**: clip every recording to a common 180 s window (active
   recordings are ~12.8x longer than passive).
4. **Features per subject**:
   - Welch PSD (nperseg = 1024), integrated within canonical bands (delta 1-4,
     theta 4-8, alpha 8-13, beta 13-30, gamma 30-80 Hz).
   - Relative band power (band / total).
   - Mean magnitude-squared coherence across all unique channel pairs in the
     gamma band, integrated over 30-80 Hz.
5. **Statistics**: Welch's t-test, Mann-Whitney U, Benjamini-Hochberg FDR
   across the four features.
6. **Classifier**: L1-regularised logistic regression (`C=1.0`,
   `solver="liblinear"`), 5-fold stratified cross-validation with `seed=42`.

## Headline result

Across the four band-power / gamma-coherence features, **no group difference
survives multiple-comparison correction** (all `p_FDR >= 0.989`). The
classifier achieves **AUC = 0.286 and 40 % accuracy** under 5-fold CV,
below the 50 % chance baseline. Two gamma-coherence outliers (sub-001,
sub-013) account for the bulk of within-group variance; removing them leaves
the null intact.

This is a meaningful null: with n = 15 and a coarse active-vs-passive
grouping, this dataset does not yield detectable EEG signatures of
differential AI engagement. See `main.ipynb` Section 8 for a fuller
discussion and `src/pipeline.py` / `src/figures.py` for the executable
pipeline.

## Dependencies

Python 3.12 with:

- numpy, scipy, pandas
- scikit-learn, statsmodels
- matplotlib

No MNE-Python dependency (the dataset's empty `event.type` array breaks
MNE's EEGLAB reader, so the loader reads `.set` directly with scipy).

## Reproducibility

A single `python src/figures.py` regenerates all five PNGs from
`subject_summary.csv`. The notebook re-runs the entire pipeline end-to-end
on a fresh checkout. Datasets and code are version-pinned by SHA via the
OpenNeuro release tag.

## License

Code: MIT. Dataset: see OpenNeuro ds008496 terms.
