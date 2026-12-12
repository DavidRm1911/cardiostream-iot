# CardioStream IoT: ECG prototype for Heartly

This is the early ECG acquisition and streaming prototype for **Heartly**, my Software Engineering thesis at UPC on remote arrhythmia detection. It is a small C++ library for the ESP32 that reads a continuous signal, buffers it, cuts it into windows and calls your code for each window. It also includes a Wokwi simulation that sends window summaries to AWS IoT Core over MQTT.

The code here is the prototype, not the full thesis system. The full Heartly system is described below, and its code is not in this repository.

## What is in this repository

The library has four headers:

- `IBiomedicalSensor.h` is the interface for a sensor. You implement `readSample()`, `getSamplingRate()` and `getSensorId()`.
- `SignalBuffer.h` is a circular buffer template.
- `WindowExtractor.h` groups samples into fixed windows, with an optional step size for overlap.
- `BiomedicalPipeline.h` ties them together. You inherit from it and override `onWindowReady()`.

The Wokwi simulation (`cardio-wokwi/cardio-wokwi/src/main.cpp`) runs on an ESP32 with an OLED screen, an RGB LED and a buzzer. The ECG comes from a mock AD8232 sensor that generates a synthetic waveform with noise and injects a high-amplitude window every fifth window. For each 256-sample window it computes the mean and standard deviation, and it marks the window as an anomaly when the standard deviation is above 1.5. That is a simple threshold, not a trained model. It shows the state on the OLED and the LED, beeps on an anomaly, and, if connected, publishes a JSON message with the patient id, window index, mean, standard deviation and anomaly flag to the MQTT topic `cardio/ecg/P001` on AWS IoT Core. The connection uses TLS on port 443.

## Repository layout

```
cardio-wokwi/cardio-wokwi/
  platformio.ini                 PlatformIO config (board esp32dev, Arduino framework)
  wokwi.toml                     Wokwi config
  diagram.json                   Wokwi circuit (ESP32, OLED, buzzer, RGB LED)
  src/main.cpp                   Wokwi simulation with AWS IoT Core over MQTT
  src/secrets.h.example          Template for the AWS IoT certificates (no real values)
  get_timestamp.py               Writes the build time used as a fallback clock
  lib/cardiostream/              The library headers listed above
examples/ecg_brazalete/main.cpp  Standalone example with a mock AD8232 sensor
CMakeLists.txt                   Desktop build file (see note below)
LICENSE                          MIT
```

Note on the desktop build. `CMakeLists.txt` and the example look for the headers in `src/`, but the headers are now under `cardio-wokwi/cardio-wokwi/lib/cardiostream/`. The PlatformIO project is the one that matches the current layout.

## Running the Wokwi simulation

1. Install [PlatformIO](https://platformio.org/).
2. Copy `src/secrets.h.example` to `src/secrets.h` and fill in your AWS IoT endpoint and certificates. Without valid values the simulation still runs, but it shows AWS as offline and does not publish.
3. Build and start the Wokwi simulation:

```bash
cd cardio-wokwi/cardio-wokwi
pio run
```

Then open the project in the Wokwi extension or at [wokwi.com](https://wokwi.com) and start the simulation.

## About Heartly (full thesis system)

Heartly is an interoperable system that uses deep learning to detect cardiac arrhythmias early in high-risk patients and notifies patients, doctors and relatives. I work on it with a thesis partner as part of the UPC Software Engineering thesis.

The current design works like this:

1. A Polar H10 chest strap sends single-lead ECG at 130 Hz over Bluetooth Low Energy (GATT profile).
2. A Flutter app reads the signal, splits it into sliding windows and sends it to the backend.
3. An API Gateway with Amazon Cognito tokens forwards the windows to a .NET 10 backend on AWS Lambda.
4. The backend calls a CNN model (E12) on Amazon SageMaker, which classifies beats as normal, supraventricular or ventricular ectopic.
5. Clinical events go through Amazon EventBridge to notification (Amazon SNS, push and SMS), audit storage in DynamoDB, and a FHIR publisher.
6. The FHIR publisher turns each event into an HL7 FHIR R4 Observation aligned with the IPS profile and publishes it on a HAPI FHIR server.

Some results from the thesis evaluation:

- The model was evaluated on MIT-BIH and INCART. E12 reached an F1-macro of 0.748 on the independent test split.
- Load tests with Locust, framed with ISO/IEC 25010, measured a p95 latency of 457 ms with the real E12 model and 100 simulated patients, against a target of under 3 seconds. The same run had a p50 of 247 ms.
- Across 143 anomaly events, notification took 336 ± 74 ms (median) and FHIR publication took 1,304 ± 117 ms.
- An episode aggregator brought the alert rate from 630.7 to 6.35 alerts per hour. It works when alerts are queried, so this is not an end-to-end reduction of notifications.
- FHIR resources passed local validation against the IPS v1.1.0 profile. Validation on the public HAPI server did not pass, because that server does not have the IPS profile loaded.
- The system was evaluated with simulated ECG from MIT-BIH recordings. It has not been tested yet with live acquisition from the physical device.
- A paper on Heartly was submitted to ICECCME 2026.

Adapting the FHIR output to Peru's CorePE profile is a future design idea and is not implemented.

## License

MIT. See [LICENSE](LICENSE).

## Contact

Open an issue, or reach me on [LinkedIn](https://www.linkedin.com/in/davidigalloquintana/).
