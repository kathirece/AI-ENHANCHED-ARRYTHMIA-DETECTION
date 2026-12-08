# Edge Impulse inference library

The ESP32 firmware is written to integrate an Edge Impulse model exported as an Arduino/C++ library.

## Model input

The current model workflow uses BPM values derived from ECG recordings in the MIT-BIH Arrhythmia Database. During live operation, the ESP32 obtains BPM values from the MAX30100 PPG sensor and passes a BPM input window to the inference interface.

The model input is BPM data, not raw ECG waveform samples.

## Integration

The firmware includes the generated header when it is available:

```cpp
#include <arrhythmia_inferencing.h>
```

The inference interface uses the model's generated input frame size and calls `run_classifier()` with BPM samples.

## Adding the generated export

Place the complete Edge Impulse Arduino/C++ library export in this directory. Keep the generated header, source files, model parameters and other export files together. The generated library must match the model and input configuration used during training.

The source repository currently contains this integration note; the generated Edge Impulse export files are not stored here. Without the generated export, the firmware builds without model inference and uses its BPM range categorization output.

See the [Edge Impulse deployment documentation](https://docs.edgeimpulse.com/docs/run-inference/arduino-library) for the export workflow.
