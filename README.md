# AI-Enhanced Arrhythmia Classification Using ESP32 and Edge Impulse

An embedded-AI heart-rate monitoring prototype that combines ECG-derived BPM data from the MIT-BIH Arrhythmia Database with live pulse-rate measurements from an ESP32 and MAX30100 sensor.

The project uses a lightweight neural network developed with Edge Impulse. The model receives BPM values rather than raw ECG waveforms, and its generated C++ inference interface is integrated into the ESP32 firmware.

> **Current implementation:** the ESP32 hardware measures pulse rate (BPM) using the MAX30100 PPG sensor. ECG recordings from the MIT-BIH Arrhythmia Database are used in the offline data workflow and converted into BPM values. Live ECG waveform acquisition and ECG morphology-based inference are not part of the current hardware implementation.

## Project demonstration

### Hardware prototype

![ESP32 heart-rate monitoring prototype](media/hardware-prototype.jpg)

### Serial monitor output

![Serial monitor output](media/serial-monitor.jpg)

### Demo video

[Watch the project demonstration](media/arrhythmia-demo-enhanced.mp4)

## Project overview

The project explores how a compact neural network can be deployed on a resource-constrained microcontroller for heart-rate data classification.

The offline dataset workflow starts with ECG recordings from the **MIT-BIH Arrhythmia Database**, available through PhysioNet. The ECG recordings are processed to obtain beat-to-beat timing information and derive BPM values. These BPM values are used as the input representation for the Edge Impulse model.

For the live prototype, the MAX30100 optical pulse sensor measures pulse activity. The ESP32 obtains BPM readings, forms an input window and passes the values to the deployed Edge Impulse model for on-device inference. The measured BPM and classification output are shown through an SH1106 OLED and the Serial Monitor.

## System workflow

### Offline model development

```mermaid
flowchart TD
    A["MIT-BIH Arrhythmia Database"] --> B["ECG recordings and annotations"]
    B --> C["ECG processing and beat interval extraction"]
    C --> D["Convert intervals to BPM values"]
    D --> E["Prepare BPM samples and labels"]
    E --> F["Edge Impulse dataset and training"]
    F --> G["Lightweight neural network"]
    G --> H["Export C++ inference library"]
```

### Live embedded implementation

```mermaid
flowchart TD
    A["MAX30100 PPG sensor"] --> B["ESP32 pulse-rate acquisition"]
    B --> C["BPM readings"]
    C --> D["BPM input window"]
    D --> E["Edge Impulse C++ inference"]
    E --> F["Predicted model class and confidence"]
    C --> G["OLED and Serial Monitor"]
    F --> G
```

The training and deployment inputs are BPM values. The model does not receive raw ECG waveform samples from the MAX30100. Although both the offline dataset and live sensor workflow are represented using BPM, they originate from different signal modalities (ECG and PPG); their compatibility and generalization must be evaluated using representative validation data.

## Hardware

| Component | Role |
|---|---|
| ESP32-WROOM-32 | Main microcontroller for sensor acquisition and model inference |
| MAX30100 | Optical PPG sensor used for live pulse-rate measurement |
| SH1106 128×64 OLED | Displays BPM and classification information |
| Breadboard and jumper wires | Prototype interconnections |

### Pin connections

The MAX30100 and SH1106 OLED share the ESP32 I²C bus.

| ESP32 pin | MAX30100 | SH1106 OLED |
|---|---|---|
| 3V3 | VIN/VCC* | VCC* |
| GND | GND | GND |
| GPIO 21 | SDA | SDA |
| GPIO 22 | SCL | SCL |

*Check the voltage requirements and regulator arrangement of the exact breakout boards. The ESP32 GPIO pins use 3.3 V logic and are not 5 V tolerant.

See [the wiring guide](docs/wiring.md) for connection details and troubleshooting.

## Software and development tools

- **Visual Studio Code** — firmware development environment
- **PlatformIO** — ESP32 project configuration, compilation and upload
- **Arduino framework** — microcontroller firmware
- **Edge Impulse Studio** — dataset preparation and lightweight neural-network training
- **Edge Impulse C++ inference library** — embedded model interface
- **U8g2** — SH1106 OLED display control
- **Arduino-MAX30100** — pulse sensor interface

## Dataset

### MIT-BIH Arrhythmia Database

The offline ECG source is the [MIT-BIH Arrhythmia Database on PhysioNet](https://physionet.org/content/mitdb/1.0.0/). It contains annotated ECG recordings used widely in cardiac rhythm and arrhythmia research.

In this project, ECG-derived beat timing is converted into BPM values for the model's BPM-based data workflow. The current Edge Impulse model input is BPM data, not raw ECG waveforms or ECG morphology features.

The original database annotations describe ECG beats and rhythms. A BPM value derived from an ECG recording does not preserve all of that annotation information or the morphology of each heartbeat. Therefore, the current model should be understood as a BPM-based classifier and not as a complete ECG arrhythmia detector.

Dataset notes and the BPM CSV template are available in [data/README.md](data/README.md).

## AI model and embedded inference

A lightweight neural network is developed and trained using Edge Impulse. The exported Edge Impulse C++ inference library is included through the firmware's model interface:

- The firmware checks for `arrhythmia_inferencing.h`.
- The model input window is sized using `EI_CLASSIFIER_DSP_INPUT_FRAME_SIZE`.
- BPM samples are passed to the Edge Impulse signal interface.
- `run_classifier()` performs inference on the ESP32.
- The highest-scoring class and its model confidence are printed to the Serial Monitor and displayed on the OLED.

The model confidence is the score returned by the model for a prediction; it is not the same as validation accuracy or a clinical probability.

### Model files

The firmware integration point is present in `firmware/src/main.cpp`. The public repository currently contains an integration note under `firmware/lib/arrhythmia_inferencing/`; the complete generated Edge Impulse export must be present there to compile and run model inference. The generated library and model configuration should match the BPM input window and preprocessing used during training.

## Firmware behavior

The firmware performs the following operations:

1. Initializes the ESP32 serial interface and I²C bus.
2. Initializes the SH1106 OLED and MAX30100 sensor.
3. Services the MAX30100 continuously to obtain pulse-rate readings.
4. Accepts plausible BPM readings and buffers them into a model input window.
5. Runs Edge Impulse inference when the generated model library is available.
6. Displays the measured BPM, simple rate category and model result.
7. Prints readings and inference information to the Serial Monitor.

The firmware also includes a simple BPM range categorizer as a readable reference output. Its ranges are simplified educational categories and are not a medical assessment.

## Build and upload

### Requirements

- Visual Studio Code
- PlatformIO extension
- ESP32 development board
- MAX30100 sensor
- SH1106 OLED
- USB data cable

### Steps

1. Clone or download this repository.
2. Open the project in Visual Studio Code.
3. Ensure the generated Edge Impulse Arduino/C++ library is placed in `firmware/lib/arrhythmia_inferencing/`.
4. Connect the ESP32 to the computer.
5. Open the PlatformIO terminal and run:

```bash
cd firmware
pio run
pio run --target upload
pio device monitor
```

The serial monitor is configured for **115200 baud**.

If the generated inference library is not present, the firmware can still build without model inference and will display the BPM range categorization.

## Current implementation and scope

| Function | Implementation |
|---|---|
| ECG source data | MIT-BIH Arrhythmia Database via PhysioNet |
| ECG data processing | ECG-derived beat timing converted into BPM values |
| Model input | BPM values / BPM input window |
| AI development | Edge Impulse lightweight neural network |
| Embedded target | ESP32-WROOM-32 |
| Live sensor | MAX30100 PPG |
| Display | SH1106 OLED and Serial Monitor |
| Live ECG waveform acquisition | Not implemented in the current hardware prototype |
| ECG waveform morphology classification | Not implemented in the current model input |

## Limitations

- The MAX30100 measures PPG, not ECG.
- BPM-only input does not retain the complete ECG waveform or beat morphology.
- Different rhythm conditions can have similar average BPM values.
- ECG-derived BPM and PPG-derived BPM are not automatically interchangeable; sensor differences and signal quality can affect the values.
- Simple BPM thresholds are not equivalent to arrhythmia diagnosis.
- The prototype is an educational embedded-AI project and is not a medical device. It must not be used to diagnose, rule out or treat a medical condition.

## Future development

The project can be extended by adding a dedicated ECG acquisition front end and using ECG waveform segments or richer ECG-derived features, such as RR-interval variation and beat morphology, as model inputs. This would require a compatible ECG dataset pipeline, annotation-aware labels, suitable training and validation, and matching preprocessing on the ESP32.

A future ECG-based model could distinguish rhythm patterns that cannot be identified from average BPM alone. This extension is separate from the current BPM-based implementation.

## References

- [MIT-BIH Arrhythmia Database — PhysioNet](https://physionet.org/content/mitdb/1.0.0/)
- [PhysioNet](https://physionet.org/)
- [MAX30100 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/max30100.pdf)
- [Edge Impulse documentation](https://docs.edgeimpulse.com/)
- [PlatformIO documentation](https://docs.platformio.org/)

## Project team

- Hariprasath P
- Jovikesh P M
- Kathir N
