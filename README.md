# A reproducible, answer-preserving benchmark for relational identity reasoning: accuracy, answer stability, and response coverage of large language models under controlled evidence conditions

Code and data accompanying the manuscript of the same title, submitted to *PeerJ Computer Science*.

- Repository: https://github.com/ParkerTsai/paper-a-relational-reasoning-benchmark
- Archived release cited in the manuscript: `v1.0.0`, Zenodo, https://doi.org/10.5281/zenodo.24216316
- Data version: `data-2026-11-06`
- Licenses: MIT (code) and CC BY 4.0 (data and documentation); see [License and contribution guidelines](#license-and-contribution-guidelines)

## Contents

1. [Description](#description)
2. [Dataset information](#dataset-information)
3. [Code information](#code-information)
4. [Usage instructions](#usage-instructions)
5. [Requirements](#requirements)
6. [Methodology](#methodology)
7. [Citations](#citations)
8. [License and contribution guidelines](#license-and-contribution-guidelines)

## Description

This repository provides the complete reproducibility materials for a benchmark of **evidence-conditioned relational identity reasoning**. A seeded generator builds closed synthetic worlds of people, organizations, and relations. Each question is an executable query whose answer is a single person. The question is presented to a large language model at seven cumulative evidence levels, B0–B6, from the minimal solving evidence (B0) to the complete observable world (B6). The question wording, candidate roster, and reference answer stay fixed, and every evidence view is re-solved to confirm that the same person remains the unique answer.

The materials include the world generator, fixed seeds, executable question queries, the B0–B6 evidence views, answer-uniqueness validators, the exact model inputs, all recorded model responses and retries, scoring tables, and the offline analysis programs used for the manuscript. All verification and analysis steps run offline; no model API is needed to reproduce the reported results from the recorded responses.

## Dataset information

### Files at the repository root

| File | Content |
|---|---|
| `paper_a_data.tar.gz.part001`–`part020` | One compressed archive split into 20 parts (409,862,763 bytes in total, each part at most 20 MiB). The parts are not individually extractable; use `restore.py`. |
| `restore.py`, `verify.py` | Restore the archive and verify its integrity (Python standard library only). |
| `archive_manifest.json` | Size and SHA-256 of the combined archive and of each part. |
| `file_manifest.json` | Path, size, and SHA-256 of every restored file (14,221 files, 1,138,698,813 bytes). |
| `DATA_COVERAGE.md` | How the different study scopes and counting units relate to one another. |
| `PROVENANCE.json`, `CURATION.json`, `CURATION_SUMMARY.md` | Source archives, and what was retained, excluded, or transformed in this release. |
| `VALIDATION.json` | Records of the integrity and reconstruction checks. |
| `SHA256SUMS` | Checksums of the delivery files as issued with the `data-2026-11-06` asset (see the note under [Usage instructions](#usage-instructions)). |
| `LICENSE-MIT.txt`, `LICENSE-CC-BY-4.0.txt` | Full license texts. |

### Restored data (after running `restore.py`)

| Folder | Content |
|---|---|
| `restored/main/science/public/` | The ten synthetic worlds and their public question sets. |
| `restored/main/science/author/` | Reference answers, generator latents, and the frozen question-selection manifest. |
| `restored/main/science/views_v2/`, `restored/main/science/naming_v2/` | B0–B6 evidence views and the person-name and opaque-code naming variants. |
| `restored/main/payloads/` | The 2,980 exact input messages sent to the models (`.json.gz`). |
| `restored/main/request_config.json`, `request_plan.json`, `payload_restore_map.json` | Request parameters, the frozen request order, and the mapping from model cells to payloads. |
| `restored/results/main/` | Recorded model responses, attempt selection, and scores (strict and format-recovered channels). |
| `restored/analysis/` | Offline analysis programs and their documentation (`restored/analysis/README.md`). |
| `restored/pilots/` | The P100 and P500 pilot studies and the fixed-world pilot. |

### Study scope

| Component | Scope |
|---|---|
| Main benchmark | 10 worlds of 100 people (P100); 200 questions: 60 SQL, 70 Graph, and 70 Narrative |
| Main evidence inputs | 2,800 B0–B6 configurations across two naming variants, plus 180 padding configurations; 2,980 unique message payloads |
| Main execution | 4,380 planned model cells (Luna low 2,980; Luna high 700; Haiku medium 700) and 5,008 recorded attempts, with separate first-attempt and selected-attempt scoring views |
| Shared-question comparison | A fixed 100-question subset evaluated at all seven levels for the three model settings |
| Ten-world length control | 30 questions; 180 padded requests plus reused baseline results |
| Fixed-world length pilot | A separate 30-question cohort; 180 new requests plus 180 baseline results |
| P100 pilot | 34 selected questions; 476 sent configurations and responses |
| P500 pilot | 33 selected questions; 396 sent configurations, 400 attempts, and 66 B6 configurations not sent because they exceeded the input limit |

The two length-control cohorts use different questions, as do the P100 and P500 pilots; their files and analyses are kept separate. The source files distinguish a *question*, a *payload*, a planned model *cell*, and a response *attempt*. See [DATA_COVERAGE.md](DATA_COVERAGE.md) for details.

### Score channels

Raw responses and the selected-attempt decisions are retained unchanged. For Haiku medium, strict parsing and deterministic recovery are kept as separate channels: recovery removes only one complete outer Markdown JSON code fence and does not change the question, evidence, answer, or attempt selection.

## Code information

Paths starting with `restored/` refer to files available after restoration.

| Location | Purpose |
|---|---|
| `verify.py`, `restore.py` | Check the split archive, restore it, and validate every restored file |
| `restored/main/science/scripts/world.py` | Seeded synthetic-world generator |
| `restored/main/science/scripts/questions.py` | Question sampler and SQL, Graph, and Narrative renderers |
| `restored/main/science/scripts/oracle.py`, `tree_oracle.py`, `public_contract.py` | Independent answer oracles (SQLite and TreeOracle) and public-world schema checks |
| `restored/main/science/scripts/build_new_worlds.py` | Rebuild the ten worlds, 200 questions, and fixed subsets from the seeds |
| `restored/main/science/scripts/build_views_v2.py`, `exposure_original.py` | Construct the B0–B6 evidence views and re-validate the unique answer at each level |
| `restored/main/science/scripts/build_naming_v2.py` | Construct the person-name and opaque-code variants |
| `restored/main/verify_inputs.py` | Reconstruct and verify the 4,380 recorded request bodies offline |
| `restored/results/main/evaluation_tools/` | Attempt selection, scoring, and outcome summaries |
| `restored/analysis/reproduce.py` | Recompute the archived research checks; extended analyses are described in `restored/analysis/README.md` |

## Usage instructions

Run all commands from the folder that contains this README and the 20 archive parts.

### 1. Obtain the files

Clone this repository, or download the `v1.0.0` archive from Zenodo (https://doi.org/10.5281/zenodo.24216316) and extract it into a new folder. Either way you get all 20 archive parts and the files listed above.

### 2. Verify, restore, and check the data

```bash
python verify.py --parts
python restore.py --output restored
python verify.py --data restored --strict
```

`restore.py` joins the parts, verifies the combined archive, restores it into an empty directory, and checks every restored file against `file_manifest.json`. It needs temporary disk space for the joined archive in addition to the restored files.

Note: `SHA256SUMS` is kept exactly as issued with the `data-2026-11-06` release asset. If you run `sha256sum -c SHA256SUMS`, the `README.md` entry reports FAILED because this README has since been updated; the other entries report OK. Use `verify.py` for dataset integrity.

### 3. Reproduce the reported results offline

```bash
python -B restored/main/verify_inputs.py
python -B restored/analysis/reproduce.py --root restored --output-dir recomputed
```

The first command reconstructs all 4,380 original request bodies and checks them against the recorded hashes without sending them. The second recomputes the pilot results, the shared 100-question comparison, the Haiku format-recovery results, and the length-control receipts. Use a new output directory for each run.

Optional extended analyses (bootstrap statistics, length-control statistics, and the semantic audit) are run with `--components`, for example:

```bash
python -B restored/analysis/reproduce.py --root restored --output-dir recomputed_length --components length
python -B restored/analysis/reproduce.py --root restored --output-dir recomputed_semantic --components semantic
```

See `restored/analysis/README.md` for all components.

### 4. Regenerate the benchmark from the seeds (optional)

The build scripts do not overwrite existing outputs, so run them in a new directory:

```bash
mkdir regen
cp -r restored/main/science/scripts regen/scripts
cd regen
python -B scripts/build_new_worlds.py
python -B scripts/build_views_v2.py
python -B scripts/build_naming_v2.py
cd ..
```

Compare `regen/public/`, `regen/author/`, `regen/views_v2/`, and `regen/naming_v2/` with the corresponding folders under `restored/main/science/`. Worlds, questions, fixed subsets, and manifests can be compared byte for byte. For gzip-compressed message files, compare the decompressed contents, because compressed bytes can differ across zlib versions. The 180 padded inputs can be rebuilt with `restored/main/candidate_v10/evidence/replay.py` from the filler-module counts recorded in `token_replay_validation.json` in the same folder.

### 5. Running new model evaluations

The recorded responses are sufficient to reproduce every result in the manuscript. The exact request bodies, request parameters, and request order are provided in `restored/main/` (`request_config.json`, `request_plan.json`, and the reconstructed bodies from `verify_inputs.py --export-wire-dir <new directory>`), so the same inputs can be sent to a model of your choice through your own API client.

## Requirements

- Python 3.10 or newer.
- Restoration, verification, input reconstruction, seed regeneration, and the quick research checks use only the Python standard library.
- The extended statistical analyses require `numpy`, `pandas`, and `scipy`; plotting also uses `matplotlib`:

  ```bash
  pip install numpy pandas scipy matplotlib
  ```

- No GPU, API key, or network access is needed for verification or analysis.
- Disk space: about 2.5 GB for restoration; about 5 GB if you also regenerate data and keep analysis outputs.
- Tested environment (independent clean check, 20 November 2026): Linux, 2 vCPU, 7 GB RAM, Python 3.13.18, NumPy 2.5.3, pandas 3.0.5, SciPy 1.18.1.
- Original experiments: Python 3.12 (see `restored/main/candidate_v10/evidence/integration_tests.txt` and `restored/pilots/source/environment_versions.json`).

## Methodology

1. **World generation.** Ten 100-person synthetic worlds are generated from recorded fixed seeds with conditional dependencies among attributes and relations. The worlds are frozen before questions are selected.
2. **Question construction.** Twenty questions per world (60 SQL, 70 Graph, and 70 Narrative in total) are selected. Each question is an executable query, and its unique answer is confirmed by two independent solvers, SQLite and TreeOracle.
3. **Evidence views.** Each question is rendered at seven cumulative levels: B0 (solving evidence), B1 (local attributes), B2 (one-hop neighborhood), B3 (relevant communities), B4 (relation-based filtering), B5 (preliminary candidates and their direct relations), and B6 (the complete observable world). Every view is re-solved to confirm the same unique answer. Two naming variants (person names and opaque codes) give 2,800 input versions; the length controls add 180 padded inputs.
4. **Model evaluation.** The inputs were sent to GPT-6 Luna (low and high reasoning effort) and Claude Haiku 5.5 (medium reasoning effort) through OpenRouter. Retries, attempt selection, and the reasons for each retry are recorded.
5. **Scoring.** A fixed parser assigns each response one of four states: correct person, incorrect person, explicit empty ranking, or invalid output. Accuracy (Hit@1), response coverage, conditional accuracy, and item-level correctness transitions between levels are computed from these states.
6. **Analysis.** Statistical comparisons use the ten worlds as units, with world-level paired differences, two-sided paired t tests (df = 9), and Holm correction over the prespecified comparison family. All analyses can be recomputed offline from the stored responses.

Full definitions and results are given in the manuscript.

## Citations

If you use this dataset or code, please cite the archived version you used. For `v1.0.0`:

> Tsai, M.-H. (2026). *A reproducible, answer-preserving benchmark for relational identity reasoning: accuracy, answer stability, and response coverage of large language models under controlled evidence conditions* (Version v1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24216316

Associated manuscript:

> Tsai, M.-H. *A reproducible, answer-preserving benchmark for relational identity reasoning: accuracy, answer stability, and response coverage of large language models under controlled evidence conditions.* Manuscript submitted to *PeerJ Computer Science*.

## License and contribution guidelines

### License

Copyright (c) 2026 Ming-Han Tsai.

- **Code** — the world generator, query solvers, validation, scoring, analysis, plotting, restoration, and verification programs — is licensed under the [MIT License](LICENSE-MIT.txt).
- **Data and documentation** — the synthetic worlds, question definitions, evidence views, recorded model inputs and responses, scoring records, and result tables — are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-CC-BY-4.0.txt).

These licenses also apply to the corresponding materials in the `data-2026-11-06` release asset, `paper-a-reproducibility-bundle-2026-11-06.zip`, and to files restored from the split archive. When reusing the data under CC BY 4.0, credit Ming-Han Tsai, cite this repository and the data version used, keep the license notice, and indicate any changes.

### Contributing

To report a problem, ask a question, or propose a correction, please open an issue on GitHub: https://github.com/ParkerTsai/paper-a-relational-reasoning-benchmark/issues. Pull requests are welcome for documentation fixes and for additional verification or analysis scripts; please describe the change and how you tested it. The archived data and recorded model responses are kept unchanged so that the published results remain reproducible, so corrections to them are documented in new files rather than by editing the originals.
