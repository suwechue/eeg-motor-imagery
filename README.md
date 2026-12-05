# EEG motor imagery: mu and beta band power

**Status:** exploratory, one subject. A first step toward neural signal processing, not a finished study.

## Question

When a person imagines moving the left or right hand, does power in the mu (8–13 Hz) and beta (13–30 Hz) bands over the motor cortex (electrodes C3 and C4) differ between the two conditions in the direction expected from event-related desynchronization (lower power over the hemisphere opposite the imagined hand)?

## Data

- **EEG Motor Movement/Imagery Dataset** (Schalk et al., 2004), distributed by PhysioNet (Goldberger et al., 2000). 64-channel EEG at 160 Hz.
- Used here: subject 1, runs 4, 8 and 12 (imagined opening and closing of the left or right fist). After epoching: 23 left-hand and 22 right-hand trials.
- Downloaded automatically by `mne.datasets.eegbci.load_data`; no data are stored in this repository.

## Workflow

1. Load and concatenate the three runs; standardize channel names; apply the standard 10-05 montage.
2. Convert annotations to events (T1 = left hand, T2 = right hand).
3. Band-pass filter C3 and C4 separately into mu (8–13 Hz) and beta (13–30 Hz).
4. Epoch 0–4 s after each cue (no baseline correction).
5. Band power per trial = mean squared amplitude (µV²).
6. Compare conditions with medians and Cohen's d (right minus left, pooled SD).

## Result so far

![Band power by imagined movement](figures/band_power_by_imagery.png)

| Feature | Left-hand median (µV²) | Right-hand median (µV²) | Cohen's d (right − left) |
| --- | --- | --- | --- |
| C3 mu | 229.71 | 233.43 | −0.20 |
| C4 mu | 168.43 | 172.38 | 0.59 |
| C3 beta | 233.80 | 225.87 | −0.42 |
| C4 beta | 155.46 | 170.38 | 0.47 |

The signs of d at C4 (higher power during right-hand imagery, so lower power during left-hand imagery) and at C3 (lower power during right-hand imagery) point in the expected contralateral direction, although the C3 mu medians go slightly the other way. With one subject and 45 trials these are effect sizes only, not tested differences.

## Limitations

- One subject; no statistical test or confidence intervals yet.
- The 0–4 s window is provisional; cue timing still needs to be checked against the dataset documentation.
- No baseline correction, artifact rejection beyond annotations, or spatial filtering.
- Power from band-pass filtering and squaring, not from a spectral estimate (for example, Welch).

## Next steps

Baseline-corrected ERD/ERS (% change from a pre-cue window), Welch spectra, all 109 subjects, and a cross-validated left/right classifier (CSP + LDA) with subject-wise splits.

## Run it

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/01_motor_imagery_band_power.ipynb
```

Tested with Python 3.12.7.

## References

- Schalk G, McFarland DJ, Hinterberger T, Birbaumer N, Wolpaw JR. BCI2000: a general-purpose brain-computer interface (BCI) system. *IEEE Trans Biomed Eng* 51, 1034–1043 (2004).
- Goldberger AL, et al. PhysioBank, PhysioToolkit, and PhysioNet. *Circulation* 101, e215–e220 (2000).
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. *Front Neurosci* 7, 267 (2013).
