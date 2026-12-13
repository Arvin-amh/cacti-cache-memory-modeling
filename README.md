# Cache and Memory Modeling with CACTI

A CACTI study of cache and memory configurations, documenting the macOS build and comparing the resulting memory-system characteristics.

## What it does

- Runs two CACTI configurations and captures detailed reports for comparison.
- Uses the analytical cache model to inspect timing, power and area for different architectural settings.
- Documents the macOS compilation and run workflow and keeps the raw A and B results for independent inspection.

## Repository contents

- `output_A.txt` — Captured CACTI output for configuration A.
- `output_B.txt` — Captured CACTI output for configuration B.

## Run or reproduce

Review `output_A.txt` and `output_B.txt` to compare the archived measurements. To run a new experiment, build the upstream CACTI simulator with a C++ compiler and Make, then configure the cache capacity, associativity, and technology node you want to test.

## Notes

The submission contains experiment outputs and analysis. CACTI is an upstream dependency.
