# Multi-IAM-Pakistan

This repository contains the integrated assessment model setups, MESSAGEix-Pakistan and GCAM-Pakistan, used to develop the scenarios of this study:

> Yaseen, A., Awais, M., Niazi, H., Bint Khalil, J., Manzoor, T., & Muhammad, A. (2026). Decarbonization pathways and equity implications of Pakistan's climate ambition. *Environmental Research Letters*, 22, 014008. https://doi.org/10.1088/1748-9326/aed177

**This is the version used in the paper.** The model files are kept as they were, so that the published scenarios can be reproduced. Release [v1](https://github.com/LUMS-WIT/Multi-IAM-Pakistan/releases/tag/v1) is archived at https://doi.org/10.5281/zenodo.24577375.

## Where to go

| I want to | Go to |
| --- | --- |
| Read the paper | https://doi.org/10.1088/1748-9326/aed177 |
| Reproduce the paper with the original files | This repository |
| Use or extend the current MESSAGEix-Pakistan | [`message-ix-models-IRB`](https://github.com/LUMS-WIT/message-ix-models-IRB/tree/main/message_ix_models/model/pakistan/energy) |
| Learn how to install, run and change the model | [User guide](https://lums-wit.github.io/message-ix-models-IRB/pakistan/index.html) |
| Add water and land in the Indus basin (NEST-Indus) | [NEST-Indus guide](https://lums-wit.github.io/message-ix-models-IRB/pakistan/nest.html) |
| Use GCAM-Pakistan | [`hassaniazi/gcam-pakistan`](https://github.com/hassaniazi/gcam-pakistan) |

The current MESSAGEix-Pakistan reproduces the same four scenarios. It uses one base workbook and a small settings file for each scenario, and runs them with one command instead of notebooks. The folder `message-ix-models-IRB/` links to the tagged version that was checked against the published scenarios.

## Repository structure

```
Multi-IAM-Pakistan/
├── MESSAGEix-Pakistan/
│   ├── data/
│   │   ├── MESSAGEix-Pakistan-CurrentMeasures-SSP2.xlsx   # CM scenario input
│   │   ├── MESSAGEix-Pakistan-NDC-U-SSP2.xlsx             # NDC-U scenario input
│   │   ├── MESSAGEix-Pakistan-NDC-C_NZ-SSP2.xlsx          # shared input for NDC-C and NZ
│   │   ├── emissionAllocation.xlsx                        # emission trajectories for the NDC scenarios
│   │   └── legacy/                                        # inherited ENGAGE_SSP2_v417 run configuration and default tables for reporting
│   ├── notebooks/
│   │   ├── current_measures.ipynb                         # build → solve → report --- one notebook per scenario
│   │   ├── ndc-u.ipynb
│   │   ├── ndc-c.ipynb
│   │   └── net-zero.ipynb
│   ├── scripts/
│   │   ├── calibrate_t_d.py                               # historical-activity calibration for transmission/distribution technologies
│   │   ├── reserve_margin.py                              # reserve-margin (res_marg) constraint on elec_t_d
│   │   └── emissions.py                                   # emission-bounds for NDC-U, NDC-C and Net Zero
│   ├── report/
│   │   ├── __init__.py
│   │   └── legacy/                                        # inherited MESSAGEix-GLOBIOM ENGAGE reporting code (IAMC output)
│   └── output/                                            # generated IAMC report files (timestamped)
├── GCAM-Pakistan/                                         # git submodule → https://github.com/hassaniazi/gcam-pakistan @ 4f7e219
└── message-ix-models-IRB/                                 # git submodule → https://github.com/LUMS-WIT/message-ix-models-IRB @ pakistan-energy-v1.0
```

## MESSAGEix-Pakistan

MESSAGEix-Pakistan directory contains the input excel workbooks, the scenario notebooks,  and the reporting files. The `data/legacy/` and `report/legacy/` directories are inherited from the MESSAGEix-GLOBIOM ENGAGE reporting routines and adapted for the Pakistan node. Reporting is invoked from `report/legacy/iamc_report_hackathon.py`. Four scenarios are developed: Current Measures (CM), NDC-Unconditional (NDC-U), NDC-Conditional (NDC-C), and Net Zero (NZ). Each is solved through GAMS, and reported in an IAMC format by a dedicated notebook.

### Prerequisites

This is not a self-contained Python package; reproducing requires the full MESSAGEix toolchain:

- **GAMS** with a valid academic licence. The `scenario.solve()` step calls the GAMS backend. We used version 40.
- **`message_ix` and `ixmp`** version 3.9.0 were used.
- **Python** version 3.12.7 was used.

GAMS must be installed separately. Please consult https://docs.messageix.org/en/latest/install.html for the complete MESSAGEix installation guide. The Python dependencies are listed in `requirements.txt`.

Use these versions. With `message_ix` 3.11.1, the four scenarios have no solution.

### Scenarios

| Scenario | Notebook | Scenario name (`ixmp`) | Input workbook | Emission treatment |
| --- | --- | --- | --- | --- |
| Current Measures | `current_measures.ipynb` | `current-measures` | `MESSAGEix-Pakistan-CurrentMeasures-SSP2.xlsx` | none (baseline) |
| NDC-Unconditional | `ndc-u.ipynb` | `ndc-u` | `MESSAGEix-Pakistan-NDC-U-SSP2.xlsx` | emission bounds from `emissionAllocation.xlsx` |
| NDC-Conditional | `ndc-c.ipynb` | `ndc-c` | `MESSAGEix-Pakistan-NDC-C_NZ-SSP2.xlsx` | emission bounds from `emissionAllocation.xlsx` |
| Net Zero | `net-zero.ipynb` | `net-zero` | `MESSAGEix-Pakistan-NDC-C_NZ-SSP2.xlsx` | emission bounds from `net_zero_emissions()`|

### Provenance and attribution

MESSAGEix-Pakistan is built on the `message_ix` and `ixmp` framework developed by IIASA. Please cite `message_ix` ([Huppmann et al., 2019](https://doi.org/10.1016/j.envsoft.2018.11.012), *Environmental Modelling & Software*) and acknowledge GAMS alongside any use of this repository.

## Current MESSAGEix-Pakistan

`message-ix-models-IRB/` is a git submodule pointing to [`LUMS-WIT/message-ix-models-IRB`](https://github.com/LUMS-WIT/message-ix-models-IRB), pinned to the tag [`pakistan-energy-v1.0`](https://github.com/LUMS-WIT/message-ix-models-IRB/tree/pakistan-energy-v1.0). The energy model is in `message_ix_models/model/pakistan/energy` and its data in `message_ix_models/data/pakistan/energy`.

The paper was made with the files in `MESSAGEix-Pakistan/`, not with this submodule. At this tag, the current model gives the same objective values for the four scenarios when it is solved with the equations of `message_ix` 3.9.0. The [user guide](https://lums-wit.github.io/message-ix-models-IRB/pakistan/scenarios.html#run-the-published-scenarios) shows how.

To download only this submodule:

```bash
git submodule update --init message-ix-models-IRB
```

## GCAM-Pakistan

`GCAM-Pakistan/` is a [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) pointing to [`hassaniazi/gcam-pakistan`](https://github.com/hassaniazi/gcam-pakistan), pinned to commit [`4f7e219`](https://github.com/hassaniazi/gcam-pakistan/commit/4f7e219ac6bfe0a6fa4caf0d4dc87c1b3d55ffea).

To download only this submodule:

```bash
git submodule update --init --recursive GCAM-Pakistan
```

## Licence

This repository is available under the [Creative Commons Attribution 4.0 International licence](LICENSE) (CC BY 4.0), the same licence as the Zenodo archive. You may use, share and change the material if you cite the paper.

These parts have their own licences:

- `MESSAGEix-Pakistan/report/legacy/` and `MESSAGEix-Pakistan/data/legacy/` are adapted from [`message-ix-models`](https://github.com/iiasa/message-ix-models) by IIASA and are under the Apache License 2.0. A copy is in each folder.
- The submodules `GCAM-Pakistan/` and `message-ix-models-IRB/` are under the licences in their own repositories.

## Citation

If you use these scenarios or model setups, please cite the paper:

```bibtex
@article{yaseen2026pakistan,
  title   = {Decarbonization pathways and equity implications of {Pakistan's} climate ambition},
  author  = {Yaseen, Arfa and Awais, Muhammad and Niazi, Hassan and {Bint Khalil}, Joudat and Manzoor, Talha and Muhammad, Abubakr},
  journal = {Environmental Research Letters},
  volume  = {22},
  pages   = {014008},
  year    = {2026},
  doi     = {10.1088/1748-9326/aed177}
}
```

To refer to the files themselves, cite the archive as well: https://doi.org/10.5281/zenodo.24577375
