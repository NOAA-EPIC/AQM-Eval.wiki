# Configuration

The wrapper uses a single configuration file to drive task creation and the runtime environment. Currently, the wrapper is tuned to work with the [UFS-SRW](https://github.com/ufs-community/ufs-srweather-app) workflow engine ([uwtools](https://uwtools.readthedocs.io/en/main/) generating a [rocoto](https://christopherwharrop.github.io/rocoto/) workflow). For example configurations to use with the UFS-SRW see the [UFS-SRW Cookbooks](#ufs-srw-cookbooks) section below. This section will describe the configuration format with background information on key terminology. 

* Main configuration file template: [config-default.yaml](https://github.com/benkozi/AQM-Eval/blob/feat/additional-mm-pkgs-dev/src/aqm_eval/mm_eval/yaml_template/config-default.yaml)
* A JSON schema mapping to the YAML: [config.schema.json](https://github.com/benkozi/AQM-Eval/blob/feat/additional-mm-pkgs-dev/docs/config.schema.json)
  * Searching the JSON schema can provide descriptions for the configuration elements.

## Evaluation Packages

An "evaluation package" is a collection of MM plots (and associated statistics) tied to a specific observation dataset (i.e., AirNow). Packages have an initialization behavior which will find and link necessary model and observation data. In some cases, packages may need to pre-process model data to convert units or create derived variables. Packages have a dedicated key defined by a `PackageKey`.

## Evaluation Tasks

An "evaluation task" maps directly to an MM output -- a paired dataset, plot, or statistics file. Tasks have a dedicated `TaskKey` to uniquely identify them. The exception is a scorecard, which will have a suffix associated with a `ScorecardMethod` such as `rmse`. Note, that the task terminology should not be confused with a `rocoto` task which defines a single HPC job.

## Forecast Modes

The wrapper can run in two modes determined by the boolean `melodies_monet_parm.aqm.no_forecast` flag.
* `true`: In this mode, the UFS-SRW forecast and associated task groups _will not_ execute. The evaluation will use the host experiment directory as a "template" directory and look for external experiment directories to use as evaluation targets. It is expected that all experiments have equivalent cycling characteristics such that model outputs align and diagnostic and physics output can be found across all models/experiments.
* `false`: In this mode, the host experiment will be part of the evaluation. The option to evaluate other experiments remains. The cycling similarities requirement still applies. The key characteristic of this mode is that the evaluation will run following the UFS-SRW forecast task.

## Observational Datasets

Observation dataset templates are configured per-package via the `melodies_monet_parm.aqm.packages.<PackageKey>.observation_template` key. The observation dataset must cover the entire simulation window. Observation data is expected in MM format.

## Multi-Model Configuration

### Scorecards

## Batch Execution Arguments

# UFS-SRW Cookbooks