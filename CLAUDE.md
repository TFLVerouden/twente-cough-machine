# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

This is a **meta-repository made of git submodules** for the Twente Cough Machine (TCM), a lab setup that produces controlled artificial coughs for measuring droplets, films, and flow. Almost all code lives in submodules, and each one is its own GitHub repo (`TFLVerouden/tcm-*`) with its own `README.md`, `.venv`, and `pyproject.toml`:

| Path | Repo | What it is |
| --- | --- | --- |
| `control/` | tcm-control | Python host software that runs experiments (`tcm_control`, src layout) |
| `firmware/` | tcm-firmware | PlatformIO/Arduino firmware for the ItsyBitsy M4 microcontroller |
| `utils/` | tcm-utils | Shared Python utilities (`tcm_utils`, package dir `source/`): plot styles, colormaps, file dialogs, camera calibration, TIFF→MP4 video export |
| `analysis/piv/` | tcm-piv | PIV toolbox (`tcm_piv`, package dir `source/`) |
| `analysis/dropsize`, `analysis/video`, `analysis/rheology` | | Mostly loose analysis scripts and notebooks |
| `hardware/`, `poster/` | | Documentation, schematics, and datasheets; no code |

Committing a change means committing **inside the submodule** first, then committing the updated submodule pointer in this repo.

Not all submodules are up to date. In particular, `hardware/` (component docs, pin assignments, wiring) lags behind the actual setup, so treat `firmware/` and `control/` code and READMEs as the source of truth.

`twente-cough-machine.code-workspace` opens each submodule as a separate VS Code workspace folder, with pytest enabled.

## Environment setup

Each Python submodule has its own `.venv`. `tcm-utils` is **not** listed in the other projects' `pyproject.toml` files, because setuptools does not allow relative editable installs. Install it by hand:

```shell
cd control
source .venv/bin/activate
pip install -e .
pip install -e ../utils
```

Python versions: `control` needs ≥3.12, `analysis/piv` needs ≥3.11 (it uses `tomllib`).

Machine-specific state is kept in each project's `.config/`: `connections.ini` (last serial ports, OPS IP addresses) and `file_dialog.ini` (last-used directories).

## Common commands

```shell
# control: run an experiment (opens a file picker when the TOML is omitted)
python run.py path/to/experiment.toml

# control: tests (only control/tests is a real pytest suite)
pytest tests
pytest tests/test_run_log_saving.py::<test_name>

# control: regenerate the documented config template after a schema change
python -m tcm_control.config.regenerate_template

# piv: batch processing
cd analysis/piv && python -m tcm_piv.run_batch

# firmware: build / upload (envs: itsybitsy_mac, itsybitsy_windows)
cd firmware && pio run -e itsybitsy_mac
pio run -e itsybitsy_mac -t upload
pio device monitor
```

Files named `test_*.py` under `control/scripts/tests/` and `utils/examples/` are hardware or manual demo scripts, not unit tests.

## Architecture: control ↔ firmware

The PC (`tcm_control`) controls experiments and external instruments. The microcontroller handles hard-real-time valve timing and logging.

- **Serial protocol.** The firmware (`firmware/src/main.cpp`, a single file of about 2k lines) exposes a line-based ASCII command set at 115200 baud, documented in `firmware/README.md`: for example `V` valve mA, `P`/`M` pressures, `L` load flow curve, `R` run, `D` droplet detection. The host side is `control/src/tcm_control/devices/cough_machine.py`, built on `devices/base_serial.py`. The device answers `id?` with `TCM_control` for port auto-discovery.
- **Protocol version must match exactly.** `TCM_PROTOCOL_VERSION` in `firmware/src/main.cpp` and `DEFAULT_SUPPORTED_PROTOCOL_VERSION` in `control/.../devices/cough_machine.py` must be equal. Bump both together whenever you make a breaking serial-contract change. This number is separate from the Python package version.
- **Flow curves.** CSV rows `<ms>,<mA>,<solenoid_enable>,<trigger>` (in `tcm_control/flow_curves/`) are uploaded with `L`, stored in QSPI flash, and played back with `R`. Run logs are streamed back between `START_OF_FILE` and `END_OF_FILE` markers.
- When you change a firmware command, update the firmware README table, the on-device help menu in `main.cpp`, and the host driver.

## Architecture: tcm_control experiment flow

- `run.py` → `cough.cough(config_path)` in `src/tcm_control/cough.py`. This is the orchestrator: it handles modes (film, PIV, droplet), device setup, cleaning, runs, and metadata. SIGINT is routed through `interrupt_handling.py` so devices are brought to a safe state.
- **Config is defined by Pydantic models** in `src/tcm_control/initialise_config.py`. Each field holds its description, default, validation, and an optional `required_for` condition that controls whether a missing value is prompted interactively (conditions: `mode`, `always`, `film`, `ops`, `spraytec`, `clean_tubes`, `clean_repetition`). Sections: `experiment`, `run`, `film`, `piv`, `droplet`, `devices`, `geometry`. To add a setting, add it to the model, read it where it is used in `cough.py`, then regenerate the template. The whole resolved config is written to metadata automatically; runtime measurements go in `build_run_metadata`.
- **Devices** live in `src/tcm_control/devices/`: cough machine MCU, Harvard PHD Ultra syringe pump (address 0, 9600 baud, CR-terminated), XIMEA camera, vertical stage, Malvern SprayTec, and TSI 3330 OPS over TCP (any number of units, `position_ops<N>` keys). Each device provides `metadata()` for the run metadata.
- **Output layout:** `experiment_dir/metadata.json` (with `schema_version`, `configuration`, `runtime`) plus `run/` or `run1/`, `run2/`, … folders holding run logs, film images, and per-run OPS data. `control/README.md` describes this in detail. Read it before changing output paths or metadata.
- Film height and contact-angle measurement: `liquid_film.py`, `imaging.py`. Post-processing and plotting: `post_processing/`, `processing/`.

## Coding rules

- **Readable, linear scripts.** A script should read mostly top to bottom, one step at a time. Use helper functions only when code is explicitly reused or occurs very often.
- **Comment generously.** Put a clarifying comment above every few lines or every block. Mark the main steps with numbering and horizontal-line comments, for example:
  ```python
  # ------------------------------------------------------------
  # 2. Load the run logs
  # ------------------------------------------------------------
  ```
- **Design decisions are made by or with the user.** Don't settle design choices on your own. Point out anything useful the user seems to have forgotten.
- **Few defensive checks, clear errors.** Limit edge-case and type checking, and make error messages say clearly what went wrong and what to do about it.
- **Use the user's own utilities in `tcm_utils`** (`utils/source/tcm_utils/`) instead of writing new ones:
  - file and folder picking, remembered directories, repo config: `file_dialogs` (`pick_file`, `pick_folder`, `ask_open_file`, `find_repo_root`, `read_repo_config_value`/`write_repo_config_value`)
  - user interaction and I/O: `io_utils` (`prompt_input`, `prompt_yes_no`, `wait_with_progress`, `save_metadata_json`, `create_timestamped_filename`, `load_image(s)`)
  - timestamps: `time_utils.timestamp_str`
  - TIFF handling: `tif_utils`; video export: `video_maker`

  If one of these needs changing, **ask permission first** and describe the proposed change.
- **Prefer plain Python** and libraries that are already dependencies over importing new ones.
- **Plotting:** match existing styles, preferably through `tcm_utils.plot_style` (`use_tcm_poster_style`, `set_grid`, `set_log_axes`, `plot_binned_area`, …), the `styles/*.mplstyle` files, and `scientific_cmaps` / `set_cvd_friendly_colors` / `get_color` for colors.
- **Testing:** the user runs full scripts themselves. Don't create separate test scripts. A small test in the `if __name__ == "__main__":` block at the bottom of a module is welcome.
- **Stay in scope.** Don't fix unrelated issues you notice; report them to the user instead.
- Keep the submodule READMEs current when behavior changes. They are detailed, user-facing references for config keys, output files, and serial commands.
- Several scripts are configured with constants at the top of the file (for example `scripts/calibration/pressure_calibration.py`, `scripts/clean_channel.py`) rather than CLI arguments.
- Only `.vscode/settings.json` is shared in `control`; keep other `.vscode` files local.
