# Dataset and BPM data

## Source dataset

The project uses ECG recordings from the [MIT-BIH Arrhythmia Database](https://physionet.org/content/mitdb/1.0.0/), hosted by PhysioNet.

The database contains ECG waveforms and expert annotations. In this project, ECG-derived beat timing is processed into BPM values for the current Edge Impulse model workflow.

## BPM derivation

When consecutive R-peaks are identified in an ECG recording, the interval between them is the RR interval.

```text
BPM = 60 / RR interval (seconds)
```

For example:

- RR interval: 1.0 second → 60 BPM
- RR interval: 0.8 second → 75 BPM
- RR interval: 0.6 second → 100 BPM

The derived BPM series is a reduced representation of the ECG. It does not preserve the complete ECG waveform or all beat-level annotations.

## CSV template

The file `bpm_dataset_template.csv` provides a starting structure with these columns:

| Column | Description |
|---|---|
| `record` | MIT-BIH source record identifier |
| `time_s` | Time position in seconds |
| `rr_interval_s` | Interval between consecutive detected R-peaks, in seconds |
| `bpm` | BPM derived from the RR interval |
| `rate_class` | BPM category or project label used for the sample |

The template is a schema example, not a copy of the MIT-BIH dataset or a complete training dataset.

## Model input

The current Edge Impulse model uses BPM values as input. It does not receive raw ECG waveform samples. The live ESP32 prototype also supplies BPM values, obtained from the MAX30100 PPG sensor.

Although both datasets are represented in BPM, ECG-derived and PPG-derived measurements come from different signal modalities. Input window length, sampling cadence, preprocessing, value range and labels must remain compatible between model training and firmware inference.

## Dataset handling

- Preserve the source record identifier and time position.
- Keep the original MIT-BIH annotations separate from any BPM-derived categories.
- Do not label a sample as an arrhythmia solely because its BPM is below or above a threshold.
- Keep records or subjects separated between training and evaluation when measuring generalization.
- Document any filtering, peak detection, invalid interval removal and label mapping used to prepare the actual Edge Impulse dataset.

## Scope

The current BPM-based model supports heart-rate data classification. BPM values alone cannot represent all ECG rhythm abnormalities. ECG waveform or richer ECG-derived features are required for more detailed ECG beat and rhythm classification.
