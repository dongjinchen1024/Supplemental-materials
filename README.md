## Directory Contents

This directory contains the `StageCraft` tool and supplementary materials for the accompanying paper.

-   `StageCraft`: The standalone executable tool.
-   `Dependency_Classification_Checklist.pdf`: This document provides detailed supplementary material for the "dependency-classification" section of the paper, fully describing all rules used for dependency classification within the tool.
-   `Multi-Signal_Language_Identification_Logic.pdf`: This document explains the multi-signal language identification mechanism implemented in the tool, as described in the "lang-identification" section of the paper. It lists the specific signals, detection patterns, and expert-assigned weights used to determine the primary language of a project from its Dockerfile.
-   `Project_Source_List.pdf`: A list of the 521 project sources that were used for the experiments.
-   `Best_Practice_Violations`: Contains the experimental results for Table 2, including corresponding `hadolint` data for each project.
- `Project_Source_List.pdf`: Lists the GitHub repositories of the projects used in our evaluation, along with their final commit hashes, ensuring the reproducibility of our experiments.
- `Multi-Signal_Language_Identification_Logic.pdf`: Illustrates the multi-signal logic used for language and technology stack identification, detailing the file extensions, package manager files, and keywords used as signals.
- `Dependency_Classification_Checklist.pdf`: Provides the complete checklist of rules and patterns used to classify system packages and language-specific libraries as either build-time or runtime dependencies.
- `security_risk_detection_rules.pdf`: Details the security risk detection rules, corresponding risk categories, and their default weights as referenced in the paper. This document outlines the specific checks performed by the tool to quantify security risks.
- `build_artifact_knowledge_base.pdf`: Provides the complete build artifact knowledge base as supplementary material. This document details the internal rules and heuristics the tool uses to identify and migrate build artifacts for various technology stacks.

## Usage Guide

A command-line tool to automatically refactor single-stage Dockerfiles into optimized, multi-stage builds.

The tool is provided as a standalone executable (`StageCraft`). Place it in your desired directory and run it from your terminal.

**Note on Paths**: All file and directory paths provided as arguments (`-f`, `-o`, `-d`) can be either absolute or relative. Relative paths are resolved from the current working directory where you execute the command.

### Optimizing a Single Dockerfile (`single`)

This command refactors a single Dockerfile.

```bash
# General usage
./StageCraft single -f <INPUT_DOCKERFILE_PATH> -o <OUTPUT_DOCKERFILE_PATH>

# Example
./StageCraft single -f ./my-project/Dockerfile -o ./my-project/Dockerfile_optimized
```

-   `-f, --file`: (Required) Path to the input Dockerfile.
-   `-o, --output`: (Optional) Path for the optimized output file. If omitted, a new file with an `_optimized` suffix is created in the same directory.

### Batch Optimizing a Directory (`batch`)

This command processes all Dockerfiles within a specified directory.

```bash
# General usage
./StageCraft batch -d <INPUT_DIRECTORY> -o <OUTPUT_DIRECTORY>

# Example
./StageCraft batch -d ./all-dockerfiles/ -o ./optimized-dockerfiles/
```

-   `-d, --dir`: (Required) The input directory containing Dockerfiles.
-   `-o, --output-dir`: (Required) The directory where optimized files will be saved.
-   `-r, --recursive`: (Optional) Recursively search for Dockerfiles in subdirectories.

### Standalone Corrector (`fix`)

This command applies corrections to an existing Dockerfile without performing multi-stage refactoring.

```bash
# Correct a single file
./StageCraft fix -f <DOCKERFILE_PATH>

# Correct all Dockerfiles in a directory
./StageCraft fix -d <DIRECTORY_PATH>
``` 