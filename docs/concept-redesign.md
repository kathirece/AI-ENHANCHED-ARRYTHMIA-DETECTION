# Project methodology and ECG extension

## 1. Project objective

The project explores an embedded heart-rate classification workflow using ECG-derived BPM data, a lightweight neural network developed with Edge Impulse, and an ESP32-based pulse-monitoring prototype.

The project has two connected parts:

- **Offline model-development workflow:** ECG recordings from the MIT-BIH Arrhythmia Database are processed to derive BPM values. BPM data is used in the Edge Impulse model-development workflow.
- **Live embedded workflow:** an ESP32 reads pulse-rate information from a MAX30100 PPG sensor, forms a BPM input window and executes the integrated Edge Impulse model interface.

The current model input is BPM values. It is not a raw ECG waveform input.

## 2. Dataset source and BPM derivation

The ECG source dataset is the [MIT-BIH Arrhythmia Database](https://physionet.org/content/mitdb/1.0.0/) hosted by PhysioNet.

ECG recordings contain electrical cardiac activity over time. Beat timing can be derived from detected R-peaks. The interval between consecutive R-peaks is the RR interval.

For an RR interval expressed in seconds, the corresponding instantaneous heart rate can be calculated as:

```text
BPM = 60 / RR_interval_seconds
```

For example, an RR interval of 0.8 seconds corresponds to 75 BPM.

The derived BPM values provide a compact numerical representation for the project's current model workflow. This representation does not retain the full ECG waveform, QRS morphology or all beat-level information represented by the database annotations.

## 3. Model development using Edge Impulse

The model is developed using Edge Impulse and uses BPM values as its input data. A lightweight neural network is selected for deployment on a microcontroller with limited memory and processing resources.

The general development sequence is:

1. Obtain ECG recordings from the MIT-BIH Arrhythmia Database.
2. Process the ECG recordings to derive beat intervals and BPM values.
3. Prepare the BPM data in the input format expected by the Edge Impulse project.
4. Prepare the corresponding target labels for the model.
5. Train and evaluate the lightweight neural network in Edge Impulse.
6. Export the model as an Arduino/C++ inference library.
7. Integrate the generated library into the ESP32 firmware.

The model's actual class labels, training configuration, dataset split and evaluation metrics are defined by the Edge Impulse project. Accuracy should be reported only from the model's documented evaluation results.

## 4. Live ESP32 implementation

The hardware prototype uses:

- ESP32-WROOM-32
- MAX30100 PPG sensor
- SH1106 OLED display

The MAX30100 measures optical pulse activity. The ESP32 obtains BPM readings through the MAX30100 library and collects them into a fixed-size input window.

When the generated Edge Impulse inference library is available, the firmware passes the BPM window to the model using the Edge Impulse C++ inference interface. The predicted class and confidence score are reported through the serial interface and OLED.

The live sensor measures PPG rather than ECG. The current firmware does not acquire live ECG waveforms.

## 5. Why use a lightweight neural network?

A rule-based BPM classifier can be implemented with simple threshold conditions. Such a method is suitable for basic low, normal and high heart-rate categorization.

The Edge Impulse model provides an embedded-AI implementation path and can learn patterns across a sequence of BPM inputs when the training data and labels support those patterns. It also provides practical experience with dataset preparation, model training, model export and on-device inference.

A neural network is not automatically superior to threshold-based logic. If the target labels are created only from fixed BPM thresholds, the model may simply reproduce those thresholds. The value of the model depends on the quality of the input features, labels, validation method and demonstrated performance.

BPM-only classification also has an inherent limitation: different cardiac rhythms can have similar average heart rates. The current system therefore provides BPM-based classification rather than comprehensive ECG arrhythmia detection.

## 6. Training and runtime input consistency

The model must receive compatible inputs during training and deployment. Important properties include:

- BPM units and numerical range
- Input window length
- Sample ordering and timing
- Missing or invalid sample handling
- Normalization and preprocessing
- Class labels and class order

The offline BPM values are derived from ECG recordings, while live BPM values are obtained from a PPG sensor. Both are represented in BPM, but the two acquisition methods can differ because of signal quality, pulse transit time, motion and measurement conditions. Their compatibility should be evaluated using representative data before making performance claims.

## 7. Current scope

| Item | Status |
|---|---|
| MIT-BIH ECG recordings used as source data | Used in the offline dataset workflow |
| ECG-derived BPM values | Used as model data |
| Edge Impulse lightweight neural network | Developed for BPM-based input |
| Edge Impulse C++ inference interface | Integrated in firmware source |
| ESP32 pulse-rate monitoring | Built and tested |
| MAX30100 PPG sensor | Used for live BPM measurement |
| SH1106 OLED output | Implemented |
| Live ECG acquisition | Not part of the current prototype |
| Raw ECG waveform inference | Not part of the current model input |

## 8. Future ECG-based classification

A more detailed ECG classification system can be developed by adding a dedicated ECG acquisition front end and changing the model input from BPM values to ECG waveform segments or richer ECG-derived features.

Potential ECG features include:

- RR intervals and their variation
- Beat-to-beat timing patterns
- QRS complex width and morphology
- P-wave and T-wave characteristics, where signal quality permits
- ECG waveform segments around annotated beats

A robust extension would require:

1. Loading MIT-BIH recordings and annotations with a suitable ECG processing workflow.
2. Documenting filtering, R-peak detection and segmentation.
3. Using the database's expert annotations to define beat or rhythm labels.
4. Splitting training and test data by subject or record to reduce data leakage.
5. Training and evaluating an ECG-compatible model using per-class metrics.
6. Deploying an ECG acquisition front end with matching sampling and preprocessing on the ESP32.
7. Testing the exported model on real embedded ECG input.

This would allow the model to use information beyond average heart rate and could support more detailed research classification of cardiac rhythm patterns. It is a future extension, not part of the current BPM-based hardware implementation.

## 9. Safety and intended use

This project is an educational embedded-AI prototype. It is not clinically validated and is not intended for medical diagnosis, treatment or emergency decision-making. Model outputs and confidence scores should not be interpreted as a clinical diagnosis.
