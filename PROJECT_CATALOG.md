# Project Portfolio

This file is the index for the engineering projects associated with this portfolio. Each entry distinguishes an existing repository from a project that still needs a dedicated public repository. Implementation claims should be updated only when supported by source code, diagrams, test logs, or demonstration evidence.

## Existing public project repositories

| Project | Repository | Documentation status |
|---|---|---|
| LandSpy Guard — remote surveillance and landmine-indication rover prototype | [LandSpy-Gurad](https://github.com/vivek-deshmukh-engg/LandSpy-Gurad) | Firmware and README exist. Repository name contains a typo; this is currently the source repository. |
| Smart Vehicle Accident Detection and Alert System | [Smart-Vehicle-Accident-Detection-and-Alert-System-Using-IoT-and-Machine-Learning](https://github.com/vivek-deshmukh-engg/Smart-Vehicle-Accident-Detection-and-Alert-System-Using-IoT-and-Machine-Learning) | README, firmware, dashboard, report and presentation are present. Current checked-in firmware uses threshold/rule-based sensing; do not claim deployed ML inference unless a model pipeline is added. |
| ESP32 Oscilloscope | [Oscilloscope-Using-ESP32](https://github.com/vivek-deshmukh-engg/Oscilloscope-Using-ESP32) | README, firmware, report, literature review, poster and conference material are present. |
| Clap-Based Home Automation | [-Home-Automation-Using-Clap-detection](https://github.com/vivek-deshmukh-engg/-Home-Automation-Using-Clap-detection) | README and Arduino sketch are present. Threshold/signal-processing implementation; not a trained AI model. |

## Flagship projects requiring dedicated repositories

Create these repositories as **Public** on GitHub before adding project-specific source material:

1. **NextRide-Automotive-Blackbox** — AI-powered automotive black box for accident evidence and rapid response.
2. **AI-Railway-Track-Monitoring** — distributed railway-track health monitoring and predictive-maintenance system.
3. **FPGA-Wafer-Defect-Detection** — semiconductor silicon-wafer defect detection using FPGA.
4. **AI-Smart-Pothole-Detection** — AI-based smart pothole detection.

## LandSpy repository cleanup

An empty public repository named [LandSpy-Guard](https://github.com/vivek-deshmukh-engg/LandSpy-Guard) already exists. The populated source repository is currently named LandSpy-Gurad. Recommended manual cleanup: rename the populated repository to LandSpy-Guard in GitHub Settings → General, then remove the empty duplicate only after confirming the renamed repository contains all required files and links. Do not delete either repository before verifying the migration.

## Additional project entries listed on the portfolio website

The website currently lists these projects. Create dedicated repositories only after collecting the corresponding source code, circuit diagrams, and test evidence:

- Automatic Water Level Controller
- Environmental Monitoring
- Automatic Handwash Dispenser
- RADAR Using Ultrasonic Sensor
- Traffic Light Controller
- Street Light Controller
- Step Counter
- Border Defence Tank System

The website also lists a car black-box project; consolidate it with NextRide if it is the same project rather than maintaining two repositories for one implementation.

## Documentation standard for every project

Each repository should contain:

- README.md — concise overview, current implementation status, architecture, setup, usage, limitations, safety, and links.
- docs/ — problem statement, objectives, system architecture, working principle, design decisions, test methodology, results, and future scope.
- hardware/ — verified BOM, pin mapping, schematics, PCB files, and wiring notes where applicable.
- software/ — source code, model code, firmware, scripts, and dependency manifests.
- images/ — original project photographs, block diagrams, and screenshots with captions.
- LICENSE — a license chosen by the project owner.
- CONTRIBUTING.md — optional contribution and issue-reporting guidance.

Do not upload credentials, private keys, personal data, or unlicensed research-paper PDFs. Do not invent accuracy, latency, detection range, test results, or AI capabilities. Mark unverified values as "not yet measured."
