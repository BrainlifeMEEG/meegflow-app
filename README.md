<h1 align="center">MEEGFlow Preprocessing Pipeline for MEG/EEG Data</h1>

<p align="center">
  Run a configurable, YAML-defined MEEGFlow preprocessing pipeline on MEG/EEG raw data in a single App.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.928"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.928-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Run a configurable, YAML-defined MEEGFlow preprocessing pipeline on MEG/EEG raw data in a single App.**

This App runs the [MEEGFlow](https://github.com/BrainlifeMEEG/meegflow) pipeline engine on one or more MNE raw `.fif` files. The processing steps (for example concatenation, montage assignment, filtering, referencing, ICA, epoching, report generation) are described by a YAML pipeline specification passed in the `yaml` parameter, so a full, user-defined preprocessing chain runs in one step. Multiple `raw` inputs are concatenated into one recording (their order is set by `run_order`). Which outputs are produced depends on the steps the pipeline runs: preprocessed raw data and/or epochs (from `save_clean_instance`), averaged evoked data (from the custom averaging steps), and an MNE Report (from `generate_html_report`). The App also writes quick-look PSD/ERP figures and a `product.json` with the pipeline status. It needs at least one `raw` input and a pipeline that contains a `save_clean_instance` step.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` |
| **Outputs** | `neuro/meeg/mne/raw` · `neuro/meeg/mne/epochs` · `neuro/meeg/mne/evoked` · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 10 CPUs · 10 GB memory · 0.25 h walltime |
| **Requires** | run-time `pip install` of `rich` and `pyyaml` (network access to PyPI) |
| **Run it** | [doi.org/10.25663/brainlife.app.928](https://doi.org/10.25663/brainlife.app.928) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `raw` | `neuro/meeg/mne/raw` | yes | One or more continuous MNE raw `.fif` files (a multi input). When more than one is given they are concatenated into a single recording before the pipeline runs. |

#### Outputs

Which of these are written depends on the steps in the configured pipeline; each is only created when the corresponding step ran. (`out_dir` is only MEEGFlow's temporary scratch tree: its files are moved into the outputs below and it is deleted before the App exits, so nothing is kept in it.)

| Output | Datatype | Description |
|---|---|---|
| `out_raw` | `neuro/meeg/mne/raw` | Preprocessed raw data (`raw.fif`), written when the pipeline runs `save_clean_instance` with `instance: raw`. Registered with datatype tag `meegflow`. |
| `out_epo` | `neuro/meeg/mne/epochs` | Preprocessed epochs (`meg-epo.fif`), written when the pipeline runs `save_clean_instance` with `instance: epochs`. Registered with datatype tag `meegflow`. |
| `out_evoked` | `neuro/meeg/mne/evoked` | Averaged evoked data (`*.fif`, e.g. `by_condition-ave.fif` or `<condition>-ave.fif`), written by the `average_by_event_type` / `average_condition_group` custom steps. Registered with datatype tag `meegflow`. |
| `out_figs` | `generic/image/png` | Quick-look figures: `psd.png` (power spectral density of the raw output) and `erp.png` (averaged ERP of the epochs output). Not registered as an output on brainlife.io; the figures are embedded in `product.json`. |
| `out_report` | `report/html` | Interactive MNE Report (`report.html`), written when the pipeline runs `generate_html_report`. Registered with datatype tag `meegflow`. |

<details>
<summary><b>Parameters</b> (2)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `yaml` | string | `required` | YAML text defining the MEEGFlow pipeline: a top-level `pipeline:` list whose entries each give a step `name` and its parameters. It must contain a `save_clean_instance` step. |
| `run_order` | enum (`as-is`, `sort_by_meas_date`, `sort_by_tags`) | `as-is` | How to order several `raw` inputs before concatenation (no effect with a single input). |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.928](https://doi.org/10.25663/brainlife.app.928) and select one or more MEG/EEG raw `.fif` datasets as the `raw` input (several inputs are concatenated).
2. Write the MEEGFlow pipeline as a YAML string in `yaml`.
3. If you selected several `raw` datasets, optionally set `run_order` to control the concatenation order.
4. Press **Execute**.
5. The datasets for the outputs the pipeline produced (`out_raw`, `out_epo`, `out_evoked`, `out_report`) are saved to the project; the PSD/ERP preview figures and the pipeline status are shown in the output viewer through `product.json`.

### Locally

Requires Singularity/Apptainer, network access to pull the `brainlifemeeg/mne:1.12.1` image and to install `rich` and `pyyaml` from PyPI at run time (`main` does this itself).

1. Clone the App with its `brainlife_utils` and `meegflow` submodules:
   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/meegflow-app.git
   cd meegflow-app
   ```
2. Create a `config.json` with the input and the pipeline (`run_order` is optional):
   ```json
   {
     "raw": "/path/to/sub-01_task-example_raw.fif",
     "yaml": "pipeline:\n  - name: concatenate_recordings\n  - name: save_clean_instance\n    instance: raw\n  - name: generate_html_report",
     "run_order": "as-is"
   }
   ```
   A multi input is given as a list of paths: `"raw": ["/path/to/run-01_raw.fif", "/path/to/run-02_raw.fif"]`.
3. Run the App:
   ```bash
   ./main
   ```

Results are written to `out_raw/`, `out_epo/`, `out_evoked/`, `out_report/` and `out_figs/` (only those the pipeline produced), plus `product.json`, in the current directory.

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `yaml` | string | `required` | A YAML-formatted string defining the MEEGFlow pipeline to execute. Each entry in the `pipeline` list specifies a processing step by `name` and its parameters. It must contain a `save_clean_instance` step, otherwise the App stops with an error ("neither a raw nor an epochs output"). The code has no built-in default: an absent or blank value leaves no pipeline to run. (The brainlife.io form pre-fills a default pipeline of `concatenate_recordings`, `save_clean_instance` with `instance: raw`, and `generate_html_report`.) |
| `run_order` | enum (`as-is`, `sort_by_meas_date`, `sort_by_tags`) | `as-is` | How to order multiple `raw` inputs before concatenation. `as-is` uses the given input order untouched. `sort_by_meas_date` sorts by each file's own recording start time and fails clearly if any input has none. `sort_by_tags` sorts by each file's brainlife dataset tags (best-effort, since tags aren't guaranteed unique or sortable) and fails clearly if any input has no tags. There is no automatic fallback between these. Reordering (or confirming the given order was already correct) is reported in `product.json`. The default applies when the key is absent; a blank value is read as `None` and rejected as an invalid `run_order`. |

The input key `raw` is a required file path (or a list of paths for a multi input); it is described under Inputs above.

## Technical Details

- **Execution**: Python with the [MEEGFlow](https://github.com/BrainlifeMEEG/meegflow) pipeline engine (vendored as the `meegflow` git submodule and always put first on `sys.path`) and the shared `brainlife_utils` library.
- **Pipeline specification**: the `yaml` text is written to `config.yaml` and handed to MEEGFlow together with a glob reader over the staged input file(s). Each `raw` input is staged as a symlink `in_raw/run<i>/raw.fif` so that one wildcard pattern groups them all into a single recording for `concatenate_recordings`. MEEGFlow then runs each step in order.
- **Custom steps**: steps that are not built into MEEGFlow (`prepare_each_run`, `fir_filter`, `epoch_with_correctness`, `ica_fit_custom`, `ica_apply_custom`, `average_by_event_type`, `average_condition_group`, `set_recording_metadata`) live under `custom_steps/` and are always available: the App sets `custom_steps_folder` itself, so the pipeline YAML does not need to declare it. `set_recording_metadata` is prepended to every pipeline automatically and does not need to be listed either.
- **Recording identity**: when the input dataset(s) carry brainlife's `subject`/`session`/`run` metadata, the App feeds it into MEEGFlow, so the report title and the BIDS-style output names use the real subject/session instead of `None`; the full identity (including run number(s)) is recorded in the report's preprocessing-steps list and in `product.json`. Concatenating inputs with conflicting `subject` metadata is treated as a likely input-selection mistake and fails the task before anything runs; conflicting `session` metadata only produces a warning (the first session found is used).
- **Output assembly**: MEEGFlow works in a scratch tree under `out_dir/`, from which the App moves the flat brainlife outputs (`out_raw/raw.fif`, `out_epo/meg-epo.fif`, `out_evoked/*.fif`, `out_report/report.html`) and then deletes the scratch tree. Anything else a step writes there (for example the JSON report from `generate_json_report`) is not kept.
- **Data format**: MNE `.fif` (compatible with all downstream brainlife.io Apps); input read with `mne.io.read_raw_fif`.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- MEEGFlow Preprocessing Pipeline for MEG/EEG Data. brainlife.io App. [doi:10.25663/brainlife.app.928](https://doi.org/10.25663/brainlife.app.928)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- MEEGFlow: configuration-driven MEEG preprocessing pipeline (software). [github.com/BrainlifeMEEG/meegflow](https://github.com/BrainlifeMEEG/meegflow)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
