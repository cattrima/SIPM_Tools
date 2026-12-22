# SIPM_Tools

A collection of software tools for **SiPM (Silicon Photomultiplier) characterization, laboratory measurements, data acquisition and analysis**.

This repository contains scripts, macros and software developed for experimental activities involving SiPM devices, including electrical characterization, signal acquisition and data analysis.

## Overview

The repository collects tools developed using different software environments and technologies:

- **Python:** measurement automation, instrument control, data acquisition and analysis.
- **ROOT:** scientific data analysis, visualization and fitting.
- **LabVIEW:** measurement interfaces and experimental control.
- **Keysight Instruments:** instrument communication and automated measurements.
- **Oscilloscopes:** waveform acquisition and signal analysis.

## Main Applications

### SiPM I–V Characterization

Tools for performing and analyzing SiPM current-voltage (I–V) measurements.

Applications include:
- Automated I–V curve acquisition.
- Current and voltage monitoring.
- I–V curve visualization.
- Extraction of relevant electrical parameters.
- Comparison of measurements under different operating conditions.

### Python Tools

Python scripts for:
- Instrument communication and control.
- Automated measurement procedures.
- Data acquisition and storage.
- Data processing and analysis.
- Plotting and visualization.

### ROOT Analysis

ROOT macros and scripts for:
- Experimental data analysis.
- Data visualization.
- Signal and waveform analysis.
- Statistical analysis and fitting.
- Comparison of measurement datasets.

### LabVIEW

LabVIEW virtual instruments (VIs) and interfaces for laboratory measurements, instrumentation control and experimental data acquisition.

### Keysight Instruments and Oscilloscopes

Tools for interfacing with laboratory instrumentation, including Keysight instruments and digital oscilloscopes.

Applications include:
- Instrument configuration and control.
- Automated measurements.
- Waveform acquisition and retrieval.
- Signal visualization and analysis.
- Data export for offline analysis.

## Repository Structure

```text
SIPM_Tools/
│
├── Python/
│   ├── IV_Measurements/
│   ├── Instrument_Control/
│   ├── Oscilloscope/
│   └── Data_Analysis/
│
├── ROOT/
│   ├── Macros/
│   └── Analysis/
│
├── LabVIEW/
│   └── Measurements/
│
├── Data/
│
├── LICENSE
└── README.md
```

## Requirements

Requirements depend on the specific tools and scripts.

Typical software environments include:

- Python 3.x
- ROOT
- LabVIEW
- VISA / PyVISA (for instrument communication, where applicable)
- Appropriate instrument drivers and communication libraries.

Additional Python packages may be required depending on the script.

## Usage

Each folder contains tools for a specific measurement or analysis task.

Refer to the corresponding scripts and documentation for configuration parameters, instrument settings and usage instructions.

## Authors

- Giulio Fontanella
- Caterina Trimarelli

## License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.