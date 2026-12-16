CARE-AssetNet — Anonymous Reproducibility Package
This repository contains the anonymized implementation and supporting materials for CARE-AssetNet (Continuous-Time Availability, Recurrence, and Economic Asset Risk Network). The package is organized to support data auditing, cohort construction, timestamp-valid feature preparation, model development, evaluation, and supplementary analyses for professional-basketball injury and roster-asset forecasting research.
Package Contents
Source Code
The src/care_assetnet/ package contains:
- CARE-AssetNet model architecture and component definitions;
- dataset loading and tensor construction utilities;
- raw-source parsing and schema handling;
- injury taxonomy and spelling-normalization utilities;
- injury-spell construction and event pairing;
- cohort construction and timestamp-valid preprocessing;
- chronological data splitting and outcome-window purging;
- fold-specific preprocessing and feature scaling;
- training and evaluation engines;
- model losses and AS-GDRO utilities;
- calibration, metric, and statistical-analysis utilities;
- baseline-model adapters;
- analysis and reporting utilities;
- workflow orchestration, configuration loading, and command-line interfaces.
Configuration Files
The configs/ directory contains:
- default.yaml for the main study configuration;
- schema.yaml for source-field and canonical-schema definitions;
- baselines.yaml for comparator-model settings;
- ablations.yaml for component-ablation settings.
Workflow Scripts
The scripts/ directory contains ordered entry points for:
- auditing raw source files;
- constructing study cohorts;
- creating chronological folds;
- cross-validation training;
- later-period refitting and evaluation;
- baseline-model evaluation;
- ablation analysis;
- robustness analysis;
- statistical comparisons;
- interpretability analysis;
- efficiency profiling.
It also includes a public-data download helper, synthetic smoke-data generation, shared script utilities, and a model smoke-test script.
Tests and Validation Tools
The tests/ directory contains unit tests for preprocessing, data splitting, injury taxonomy, injury-spell handling, metric computation, and model tensor shapes.

The tools/ directory contains utilities for:
- checking repository anonymization;
- running core validation tests;
- validating the structure and arithmetic consistency of reference artifacts;
- preventing simulated reference artifacts from being used as executable inputs.
Data Directories
The data/ directory provides empty raw/, interim/, and processed/ locations for locally obtained and generated data. Public source files are not redistributed in this repository. Expected source names, local placement, study roles, and canonical processed records are documented in DATA.md and CODEBOOK.md.
Output Directories
The outputs/ directory is reserved for artifacts created by local executions, including audit records, split manifests, preprocessing states, checkpoints, predictions, calibration files, tables, and run manifests. It is empty in the distributed package except for a placeholder file.

The reference_outputs/ directory contains clearly labelled simulated logs and tables for checking parsers, schemas, aggregation, rounding, and report structure. These files are non-empirical reference artifacts and are isolated from executable outputs.
Documentation
The repository includes:
- DATA.md — public data-source and local-placement guidance;
- CODEBOOK.md — canonical tensor keys, shapes, types, and meanings;
- REPRODUCIBILITY.md — workflow and reproducibility documentation;
- AI_REPRODUCTION_GUIDE.md — stage-oriented implementation and validation guidance;
- ANONYMIZATION.md — anonymization scope and checks;
- MANIFEST.md — archive-content summary;
- reference_outputs/README.md — status and permitted use of simulated reference artifacts.
Environment and Project Files
The package also contains:
- pyproject.toml for Python package metadata, dependencies, and command-line registration;
- requirements-lock.txt for a pinned dependency specification;
- Makefile and run_all.sh for workflow coordination;
- .gitignore for local data, environment, cache, and output exclusions;
- LICENSE containing the MIT License.
Package Boundaries
The distributed repository does not include public-source datasets, private data, credentials, author identities, institutional paths, machine-specific absolute paths, empirical prediction files, or trained checkpoints.
