# Cache and Memory Modeling with CACTI

A CACTI study of cache and memory configurations, documenting the macOS build and comparing the resulting memory-system characteristics.

## What it does

- Runs two CACTI configurations and captures detailed reports for comparison.
- Uses the analytical cache model to inspect timing, power and area for different architectural settings.
- Documents the macOS compilation and run workflow and keeps the raw A and B results for independent inspection.

## Repository contents

- `Report.pdf` — Experiment setup, configuration choices, results, and analysis.
- `output_A.txt` — Captured CACTI output for configuration A.
- `output_B.txt` — Captured CACTI output for configuration B.

## Run or reproduce

Read the setup and configuration sections of the report, build upstream CACTI with a C++ toolchain and Make, and run the documented configurations. The two text outputs can be reviewed directly without building CACTI.

## Notes

The submission contains experiment outputs and analysis. CACTI is an upstream dependency.
