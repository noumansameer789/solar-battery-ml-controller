# ML-based adaptive solar battery controller

> **Provenance and scope.** BS Electrical Engineering final-year project, September 2024–June 2025, completed by a team of three. This cleaned reconstruction contains a control policy, tests and an ESP32 skeleton. Original hardware photographs and firmware are linked below. The original reported forecasting results have not been rerun by this repository.

BS Electrical Engineering final-year system joining next-day irradiance forecasting, embedded control
and battery-safety constraints.

## Reported result from the original prototype

- cleaned 26,000+ NASA POWER rows to 22,943 valid hourly observations, removing
  `-999` placeholders and anomalies
- chronological 80/20 evaluation: XGBoost MAE 32.44 Wh/m², RMSE 54.33 Wh/m²,
  R² 0.97; Random Forest baseline MAE 35.90 Wh/m², RMSE 63.00 Wh/m², R² 0.956
  (XGBoost error about 10% lower on MAE and 14% lower on RMSE)
- 500 Wh/m² sunny/not-sunny decision: 96.4% accuracy, 0.92 precision, 0.91
  recall and 0.91 F1
- Raspberry Pi 4 + ESP32 prototype on a 3S9P lithium-ion pack (27 cells; 11.1 V,
  23.4 Ah and 259.7 Wh nominal by cell rating), with dual-current sensing,
  SoC/SoH estimation, sub-50°C cutoff and ThingSpeak

## Executable portfolio layer

The Python policy makes the thermal override explicit and unit tested. The ESP32
file is a safe skeleton, not deployable firmware: sensor calibration, BMS limits,
relay fail-state and hardware-in-the-loop tests must be completed before use.

```bash
python -m unittest discover -s tests -v
```


## Original project evidence

[Original firmware and hardware archive](https://github.com/noumansameer789/ML-Based-Adaptive-Solar-Energy-Management-System-for-Optimised-Battery-Health-and-Efficiency) retains the team prototype and photographs. The archived ESP32 implementation uses ThingSpeak; Firebase is not supported by the inspected firmware. A trained model artefact is not supplied. The control skeleton here must not be treated as the original firmware.

## Licence

Original material is available for portfolio evaluation under the [evaluation-only licence](LICENSE). Third-party data, libraries and original assessment materials retain their own terms.

## Battery pack specification

The project report (section 4.2, `FYP/thesis/Thesis.docx` in the [original archive](https://github.com/noumansameer789/ML-Based-Adaptive-Solar-Energy-Management-System-for-Optimised-Battery-Health-and-Efficiency)) specifies 27 lithium-ion cells in a 3S9P arrangement, each rated 3.7 V and 2,600 mAh: 11.1 V nominal, 23.4 Ah and 259.7 Wh. These are nominal figures calculated from cell ratings, not a measured capacity. Earlier project descriptions conflicted on the parallel-cell count (3S3P versus 3S9P); the report, its figure caption and its 27-cell count all give 3S9P. No capacity test or battery-life result is held here or in the archive, so confirm the wiring, cell ratings and measured capacity before reusing these figures.
