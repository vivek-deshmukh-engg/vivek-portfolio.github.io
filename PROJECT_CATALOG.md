# Project Portfolio

This catalogue tracks the engineering projects and their current source-code status. The implementation descriptions below are limited to files currently present in the linked repositories. Planned hardware, trained models and unverified performance are not presented as completed work.

## Flagship project repositories

| Project | Repository | Current source-code status |
|---|---|---|
| LandSpy Guard — remote inspection rover prototype | [LandSpy-Gurad](https://github.com/vivek-deshmukh-engg/LandSpy-Gurad) | Three separate ESP32 / ESP32-CAM sketches. GPS sketch includes recent-fix validation and edge-triggered event history. No AI explosive-detection model. |
| NextRide — automotive black-box prototype | [NextRide-Automotive-Blackbox](https://github.com/vivek-deshmukh-engg/NextRide-Automotive-Blackbox) | ESP32 firmware, WebSocket dashboard, PlatformIO configuration, wiring, BOM, power notes and test plan. Threshold-based event logic; no trained ML model. Hardware compile/physical test not yet confirmed. |
| Railway Track Monitoring | [AI-Railway-Track-Monitoring](https://github.com/vivek-deshmukh-engg/AI-Railway-Track-Monitoring) | Python CSV telemetry validation, per-node median/MAD anomaly baseline, CLI, unit tests and CI. No real railway dataset, sensor network or predictive-maintenance model. |
| Semiconductor Wafer Defect Detection | [FPGA-Wafer-Defect-Detection](https://github.com/vivek-deshmukh-engg/FPGA-Wafer-Defect-Detection) | SystemVerilog grayscale threshold primitive, candidate counter, testbench, Python reference and CI. Not a trained wafer-defect classifier or PYNQ overlay. |
| AI Smart Pothole Detection | [AI-Smart-Pothole-Detection](https://github.com/vivek-deshmukh-engg/AI-Smart-Pothole-Detection) | YOLO dataset validator, configurable training/inference scripts, detection CSV export, GPS matching and GeoJSON reporting, unit tests and CI. No dataset or trained weights bundled. |

## Other existing project repositories

| Project | Repository | Current source-code status |
|---|---|---|
| Smart Vehicle Accident Detection | [Smart-Vehicle-Accident-Detection-and-Alert-System-Using-IoT-and-Machine-Learning](https://github.com/vivek-deshmukh-engg/Smart-Vehicle-Accident-Detection-and-Alert-System-Using-IoT-and-Machine-Learning) | Existing firmware, dashboard, report and presentation. Related source is being consolidated with NextRide; avoid presenting it as a separate project if it is the same implementation. |
| ESP32 Oscilloscope | [Oscilloscope-Using-ESP32](https://github.com/vivek-deshmukh-engg/Oscilloscope-Using-ESP32) | Arduino sketch, README and academic report material. Measurement accuracy and sampling limitations should be documented. |
| Clap-Based Home Automation | [-Home-Automation-Using-Clap-detection](https://github.com/vivek-deshmukh-engg/-Home-Automation-Using-Clap-detection) | Arduino sketch with microphone sampling, FIR smoothing, FFT energy threshold and relay toggling. Not a trained AI model. |

## Additional projects listed in the portfolio

These projects should receive dedicated repositories only when their actual source code, hardware details and test evidence are available:

- Automatic Water Level Controller
- Environmental Monitoring
- Automatic Handwash Dispenser
- RADAR Using Ultrasonic Sensor
- Traffic Light Controller
- Street Light Controller
- Step Counter
- Border Defence Tank System

The Border Defence Tank System should be confirmed as distinct from LandSpy Guard before creating a separate repository. The car black-box entry should be consolidated with NextRide if it refers to the same implementation.

## Repository naming note

The populated LandSpy source repository is currently named `LandSpy-Gurad` (typo retained in its URL). An empty public repository named `LandSpy-Guard` also exists. Rename the populated repository through GitHub settings only after confirming the redirect and all external links; delete the empty duplicate only after verifying the renamed repository. Do not delete either repository prematurely.

## Documentation and verification standard

Each project should contain, where applicable:

- README with problem statement, implemented features, architecture, setup, usage, limitations and safety.
- Source code and dependency manifests.
- Hardware pin map, verified BOM, schematics and wiring notes.
- Testbench/unit tests and reproducible commands.
- Measured results with test setup, sample count and evidence.
- Images, diagrams and demonstration material created by the project owner.
- License selected by the project owner.

Never publish Wi-Fi passwords, API keys, private keys, personal data or unlicensed research-paper PDFs. Never invent accuracy, latency, detection range, test results or AI capabilities. Mark unverified values as "not yet measured."
