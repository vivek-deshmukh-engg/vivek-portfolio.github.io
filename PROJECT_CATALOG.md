# Engineering Project Portfolio — Master Catalogue

This is the source of truth for the 28 projects listed in the portfolio. Status is based on source files and supporting documentation currently available in the GitHub account, not on project titles or proposed features.

**Status definitions**
- **Existing source:** a repository contains project-specific source code.
- **Reference implementation:** code is an engineering starter or software prototype; hardware integration, datasets or field validation may still be outstanding.
- **Documentation updated:** project notes exist, but further source review/build verification is needed.
- **Awaiting source/evidence:** no project-specific implementation was found in the reviewed repositories. Do not claim it is complete until source, hardware details or a report is added.

## A. Flagship projects

| # | Project | Current repository | Status / truthful scope |
|---:|---|---|---|
| 1 | LandSpy Guard — AI-enabled multi-sensor IoT landmine detection and surveillance robot | [LandSpy-Gurad](https://github.com/vivek-deshmukh-engg/LandSpy-Gurad) | Existing source. Separate ESP32 GPS/sensor-input and ESP32-CAM rover sketches. No validated AI explosive classifier. |
| 2 | NextRide — automotive black box | [NextRide-Automotive-Blackbox](https://github.com/vivek-deshmukh-engg/NextRide-Automotive-Blackbox) | Existing firmware/dashboard and detailed wiring, architecture, BOM, power and test documentation. Rule-based event indication, not trained ML. |
| 3 | Distributed railway track health monitoring and predictive maintenance | [AI-Railway-Track-Monitoring](https://github.com/vivek-deshmukh-engg/AI-Railway-Track-Monitoring) | Python telemetry validation and robust statistical anomaly baseline. No real railway data, deployed nodes or predictive failure model. |
| 4 | Semiconductor silicon wafer defect detection using FPGA | [FPGA-Wafer-Defect-Detection](https://github.com/vivek-deshmukh-engg/FPGA-Wafer-Defect-Detection) | SystemVerilog grayscale threshold primitive, frame counter, testbench and Python reference. Not a validated defect classifier or PYNQ overlay. |
| 5 | AI pothole detection and geo-tagged toll/reward system | [AI-Smart-Pothole-Detection](https://github.com/vivek-deshmukh-engg/AI-Smart-Pothole-Detection) | YOLO dataset validator, train/inference entry points, detection CSV and GPS-to-GeoJSON utility. No trained weights or toll/reward/payment backend. |
| 6 | Helmet-violation detection using computer vision and IoT | Awaiting dedicated repository | Prior concept: ESP32-CAM captures images; AI inference runs on an external laptop/edge computer; optional GPS. Must be implemented as a review/evidence system, not automatic fines. |
| 7 | ESP32 biometric attendance with Google Sheets | Awaiting dedicated repository | Requires exact biometric sensor/model, enrollment method, consent/privacy policy, Wi-Fi handling and Google API authentication design. |
| 8 | Smart cold-chain monitoring with ESP32 and Firebase | Awaiting dedicated repository | Requires exact temperature/humidity sensors, calibration, alert thresholds, Firebase schema/security rules and offline buffering behavior. |
| 9 | SmartGuard patient monitoring and fall detection | Awaiting dedicated repository | Known proposed hardware context: ESP32, MPU6050 and DHT22. Requires careful false-alarm testing and must not be presented as a medical device. |
| 10 | Accident detection and prediction using machine learning | Awaiting dedicated repository | Needs a defined dataset, target label, feature definition, leakage-safe split and comparison baseline. Distinguish retrospective risk prediction from live crash detection. |

## B. Embedded, signal-processing and software projects

| # | Project | Current repository | Status / truthful scope |
|---:|---|---|---|
| 11 | Automatic water-level controller using IC555 | Awaiting dedicated repository | Needs the actual 555 circuit, sensor/probe arrangement, relay/contactor interface and dry-run/overflow behavior. |
| 12 | Audio-to-text display on smart goggles for blind/low-vision users | Awaiting dedicated repository | Needs microphone, compute platform, speech-recognition engine, display/optics and accessibility/usability testing. No glasses integration currently verified. |
| 13 | Memory read/write controller | Awaiting dedicated repository | Needs target HDL, memory type, timing protocol, reset behavior and verification testbench. |
| 14 | Wi-Fi deauthentication / Deauther system | No offensive implementation | Do not publish code that disrupts networks or disconnects third-party clients. A safe alternative is a passive Wi-Fi security monitor for an authorized lab, with detection/logging only. |
| 15 | ESP32 oscilloscope | [Oscilloscope-Using-ESP32](https://github.com/vivek-deshmukh-engg/Oscilloscope-Using-ESP32) | Existing ESP32 ADC/OLED source, project report and poster. Added architecture, safety, calibration and bench-test documentation plus PlatformIO CI. Not calibrated; time/voltage scales and frequency estimate need improvement. |
| 16 | Live location tracking system | Awaiting dedicated repository | Needs GPS module, transport/backend, consent model, update interval, location accuracy and data-retention policy. |
| 17 | Artificial Bee Colony Simulink model | Awaiting dedicated repository | Needs objective function, parameter values, MATLAB/Simulink version, convergence plots and repeatable experiment setup. |
| 18 | Face recognition and number-plate detection using MATLAB | Awaiting dedicated repository | Needs MATLAB scripts, authorized image dataset, privacy controls, evaluation protocol and documented limitations. |
| 19 | Object detection using ESP32 | Awaiting dedicated repository | Needs exact ESP32 variant/camera, model format, quantization/runtime and measured frame rate/memory usage. |
| 20 | Wireless-controller surveillance car | Awaiting dedicated repository | Needs controller/radio link, motor driver, camera, power system, command timeout and link-loss fail-safe. |
| 21 | Automatic handwash dispenser | Awaiting dedicated repository | Needs sensor type, pump/valve driver, fluid path, power and dispensing timeout/anti-leak logic. |
| 22 | Environmental monitoring and weather forecasting | Awaiting dedicated repository | Needs sensor suite, location/time-series data, weather target and forecasting baseline. Sensor monitoring alone is not forecasting. |
| 23 | Automatic traffic-light controller | Awaiting dedicated repository | Needs state machine, timing plan, pedestrian/vehicle input assumptions, conflict-free transitions and testbench. |
| 24 | Home automation using clap detection | [-Home-Automation-Using-Clap-detection](https://github.com/vivek-deshmukh-engg/-Home-Automation-Using-Clap-detection) | Existing ESP32 mic/FFT/relay source. Added architecture, relay safety, test and troubleshooting docs plus PlatformIO CI. Threshold-based sound trigger, not trained ML. |
| 25 | Ultrasonic RADAR with object data logging | Awaiting dedicated repository | Needs ultrasonic sensor, servo geometry, angle/range calibration, scan timing and logging format. |
| 26 | Pollution-index-based street-light controller | Awaiting dedicated repository | Needs pollutant sensor model, index formula/source, thresholds, lighting control stage and calibration. |
| 27 | Portfolio website | [vivek-portfolio.github.io](https://github.com/vivek-deshmukh-engg/vivek-portfolio.github.io) | Existing static HTML/CSS/JS website, resume and project catalogue. |
| 28 | Alcohol and smoke detection system | Awaiting dedicated repository | Needs exact gas sensors, calibration, cross-sensitivity analysis, alarm/relay behavior and safe ventilation/test procedure. Not a certified life-safety detector. |

## C. Important project separation decisions

1. **NextRide vs. Accident Detection and Prediction:** NextRide is the embedded vehicle telemetry/black-box prototype. Project 10 should be a separate data-science project only if it has a distinct dataset and ML pipeline. Do not duplicate the same firmware and call it a second ML project.
2. **LandSpy Guard vs. Border Defence Tank System:** The latter is not in this 28-item list. Keep it separate only if its chassis, control system and mission differ materially from LandSpy.
3. **Pothole detection vs. reward/toll system:** The current repository only contains detection and geo-tagged report utilities. Reward points, toll integration, identity, payments and fraud prevention are not implemented.
4. **Helmet violation detection:** The previously discussed architecture uses ESP32-CAM for image capture and an external edge computer for model inference. Do not claim the ESP32-CAM itself runs a large YOLO model unless a specific deployed model/runtime proves it.
5. **Deauther:** Keep the repository defensive and passive. No deauthentication-frame injection or disruption instructions.

## D. Documentation standard for every project

Each project should include only the files that fit its technology, but the baseline should be:

- `README.md`: problem, objectives, features actually implemented, architecture, prerequisites, setup, usage, limitations and author.
- `docs/ARCHITECTURE.md`: block diagram, data flow, interfaces and design decisions.
- `docs/HARDWARE.md` or `docs/INTERFACES.md`: verified pin map, voltage levels, power and component details.
- `docs/TEST_PLAN.md`: reproducible test cases and expected behavior.
- `docs/SAFETY.md`: electrical, privacy, security and domain-specific safety.
- `src/`, `firmware/`, `rtl/` or `matlab/`: source grouped by technology.
- `tests/` or `simulation/`: unit tests, testbench and sample inputs.
- Dependency manifest and CI workflow where build automation is practical.
- Dataset provenance, license and evaluation protocol for ML projects.

## E. Evidence and claims policy

Do not invent accuracy, precision, recall, latency, range, battery life, calibration, field tests, deployment or hardware validation. Mark unmeasured values as **Not measured**. Label generated reference code as a reference implementation until it is tested on the intended hardware. Do not commit credentials, private keys, personal biometric data, location histories or unlicensed datasets/research papers.

## Author

**Vivek Deshmukh** · Electronics and Telecommunication Engineering
