# Solenoid Valve Dynamic Response Dataset

This repository contains simulated response data for a solenoid valve, comprising 100 experimental samples with corresponding timing diagrams.

## Dataset Overview

- **Data Type**: Simulation Data
- **Samples**: 100 individual tests
- **Format**: ZIP archive containing CSV files and PNG images
- **Content**: Time-series measurements of electrical and mechanical parameters

## File Structure
solenoid_valve_response_data/
├── Normalized/  (contains 100 CSV files)
└── Raw/         (contains 100 PNG files)

## Data Format

Each CSV file contains the following columns:
- `time`: Timestamp (seconds)
- `voltage`: Applied voltage 
- `current`: Electrical current 
- `pressure_pa`: Pressure in Pascals
- `valve_opening`: Valve position/opening percentage (%)
- `pressure_psi`: Pressure in PSI 

## Citation Requirement
@article{CHEN2026131905,
  title = {Hydraulic response enhancement in brake valve anomaly monitoring: An integrated hardware-in-the-loop and cyclic generative adversarial network},
  journal = {Expert Systems with Applications},
  volume = {316},
  pages = {131905},
  year = {2026},
  issn = {0957-4174},
  doi = {https://doi.org/10.1016/j.eswa.2026.131905},
  author = {Yin Chen and Lin Lin and Hongze Ruan and Yong Chen and Shisheng Zhong and Lizheng Zu}
}
