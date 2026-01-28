# Verify CLI

```
Usage: aqm-verify [OPTIONS]                                                    
                                                                                
 Verify UFS-AQM output using nccmp.                                             
                                                                                
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --yaml-path                 FILE  Path to YAML file containing the        │
│                                      configuration's root key                │
│                                      [default: None]                         │
│                                      [required]                              │
│    --root-key                  TEXT  If provided, use this key when          │
│                                      extracting the root configuration.      │
│                                      [default: aqm-verify]                   │
│    --install-completion              Install completion for the current      │
│                                      shell.                                  │
│    --show-completion                 Show completion for the current shell,  │
│                                      to copy it or customize the             │
│                                      installation.                           │
│    --help                            Show this message and exit.             │
╰──────────────────────────────────────────────────────────────────────────────╯
```

# Annotated Configuration

```yaml
# Required - Root key for the configuration. Key may be changed and set using --root-key in the CLI.
aqm-verify:
# Required - One or more file pairs. Each pair represents a separate call to nccmp.
  verify_pairs:
# Required - Path to the actual output file (experiment file). Must be an absolute path if expt_dir is null.
  - actual: actual.nc
# Required - Path to the expected output file (baseline file). Must be an absolute path if baseline_dir is null.
    expected: expected.nc
# Optional - variable names to compare. Defaults to these values if not provided.
    variables:
    - O3
    - PM25_TOT
# Optional - If provided, prepends this directory to "expected" file paths if the file path is not absolute.
  baseline_dir: null
# Optional - If provided, prepends this directory to "actual" file paths if the file path is not absolute.
  expt_dir: null
# Optional - Tolerance used when comparing variable values.
  tolerance: 1.0e-12
# Optional - If true, pass the verbose flag to nccmp.
  verbose: true
# Optional - If true, fail immediately if the first nccmp operation fails.
  fail_fast: false
```