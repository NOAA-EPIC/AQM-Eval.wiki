# Install AQM-Eval

## Clone the SRW

Only _cloning_ the SRW and submodules should be needed. However, I (`benkozi`) have not tried without a full build. None of the built executables are used. Note that branches/urls will change as code gets merged.

```shell
branch="feat/additional-mm-eval-pkgs"
git clone -b ${branch} https://github.com/ufs-community/ufs-srweather-app.git

cd </path/to/ufs-srweather-app/>
./manage_externals/checkout_externals
```

## Clone AQM-Eval

It is best to clone in a directory external to the SRW repository.

```shell
branch="feat/additional-mm-pkgs"
git clone -b ${branch} https://github.com/benkozi/AQM-Eval.git
```

## Install the AQM-Eval conda environment

1. Activate the `srw-app` conda environment following: https://ufs-srweather-app.readthedocs.io/en/develop/UsersGuide/BuildingRunningTesting/Quickstart.html#building-and-running-the-ufs-srw-application
2. Install the AQM-Eval conda env
```shell
cd <AQM-Eval clone directory>
conda env create -f environment.yml
conda run -n aqm-eval pip install .
```

# Run the Evaluation

Nothing special here. Copy the configuration (`ush/aqm-use-cases/config.canopy-ish-only.yaml`) to `config.yaml` like normal. Then generate and launch the workflow. In my test run, it took about 15 minutes once the jobs execute.

# Gotchas

* Occasionally, Gaea-C6 has weird job launch issues like below. Booting the task often fixes this. SRW folks are tracking this issue, and it is unrelated to the wrapper.
```
Lmod has detected the following error: The following module(s) are unknown:
"libfabric/1.20.1"

Please check the spelling or version number. Also try "module spider ..."
It is also possible your cache file is out-of-date; it may help to try:
  $ module --ignore_cache load "libfabric/1.20.1"

Also make sure that all modulefiles written in TCL start with the string
```
* The wrapper implementation massages `rocoto` cycling. `DATE_LAST_CYCL_MM` tells the wrapper the evaluation date range. `DATE_LAST_CYCL` should be left alone. In the long run, there may be a better solution to cycle hacking, but this currently works and doesn't bother the SRW workflow generation.