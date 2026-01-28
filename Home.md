# Overview

[aqm-data-sync](https://github.com/NOAA-EPIC/AQM-Eval/wiki/aqm%E2%80%90data%E2%80%90sync) --> Data synchronization utilities for AQM forecasting and evaluation using NOAA-EPIC's data bucket.

[aqm-mm-eval](https://github.com/NOAA-EPIC/AQM-Eval/wiki/aqm%E2%80%90mm%E2%80%90eval) --> MELODIES MONET evaluation wrapper tuned to the Shore-Range Weather App's `rocoto`-based UFS-AQM workflow.

[aqm-verify](https://github.com/NOAA-EPIC/AQM-Eval/wiki/aqm%E2%80%90verify) --> Verify UFS-AQM output using `nccmp`.

# Installation

```shell
branch="main"
git clone -b ${branch} https://github.com/NOAA-EPIC/AQM-Eval.git
cd AQM-Eval
# mamba env create is faster and perhaps more reliable on some HPC systems.
conda env create -f environment.yml  # Optionally use environment-dev.yml if installing a development environment
conda run -n aqm-eval pip install .  # Optionally use "pip -e" to install in editable mode
conda run -n aqm-eval aqm-data-sync --help
```

# Run Tests

Install the development environment via conda using the `environment-dev.yml` to run tests and perform pre-commit actions.

```shell
cd AQM-Eval
conda run -n aqm-eval-dev pytest src/test
```

## Pre-Commit Actions

Pre-commit actions are run in the main repository's workflow actions. To run pre-commit actions locally prior to opening a PR, follow these steps:
1. Install the `environment-dev.yml` environment.
2. `conda run -n aqm-eval-dev pre-commit run --all-files`.