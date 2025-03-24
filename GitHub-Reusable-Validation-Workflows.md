# Reusable Validation Workflows

## Overview

This repository provides reusable GitHub Actions workflows for FHIR validation using .NET and the Java-based FHIR validator tool. These workflows can be integrated into other repositories to validate FHIR conformance resources and example instances with terminology server support.

## Available Reusable Workflows

The reusable validation workflows are stored and published in this repository: https://github.com/medizininformatik-initiative/kerndatensatz-meta/tree/master/.github/workflows

### Workflows

- **.NET FHIR Validation**:
  - Uses Firely Terminal: https://github.com/FirelyTeam/firely-terminal-pipeline
  - Due to limitations in the current validation pipeline, the .NET validator is configured to **always pass validation successfully and return no errors**, even when issues are present. Users are strongly advised to check the logs for potential errors and warnings that may not be reflected in the validation result.
  - Incorporates the Simplifier Quality Control Engine, which can be utilized to check e.g. the MII naming conventions for resources. Quality control requires the following file to be present in the repository: `qc/custom.rules.yaml`. Documentation how to write rules can be found here: https://simplifier.net/docs/qualitycontrol/
  - SUSHI is enabled by default and will compile FSH files present in the repository. If the generated FHIR files are not committed before the workflow runs, the GitHub Actions Bot will automatically commit the files located in `fsh-generated/resources/`.

- **Java FHIR Validation**: 
  - Uses the HL7 Java FHIR validator: https://confluence.hl7.org/spaces/FHIR/pages/35718580/Using+the+FHIR+Validator
  - The validation engine uses the SU-TermServ terminology server to validate codes from terminologies such as SNOMED CT: https://www.ontoserver.mii-termserv.de/
  - The Java FHIR validation workflow is configured to fail if errors occur.
  - Known errors can be tolerated and suppressed by using the validator advisor framework. By default the validator output will show message ids for warnings and errors. These messages can be suppressed by id or by id and path. The workflow requires the file `advisor.json` to be present in the repository. Additional information: https://confluence.hl7.org/spaces/FHIR/pages/281216179/Validator+Advisor+Framework 


## How to Use

The reusable validation workflows can be used for the default FSH project structure. Here is an overview how to structure the repository with the necessary files:

```
kerndatensatzmodul
├── .github
|   └── workflows
|       └── main.yml        # Primary GitHub Action workflow file
├── fsh-generated
|   └── resources           # Resources in this folder will be validated
|       └── StructureDefinition.json
├── qc
│   └── custom.rules.yaml   # Simplifier quality control file
├── advisor.json            # Java validator advisor framework file 
├── input
│   └── fsh
│       └── profile.fsh
└── sushi-config.yaml
```

To use these workflows in another repository, create a workflow file (e.g., `.github/workflows/main.yml`) and include the following configuration:

### Example: Using the Reusable Workflows

```yaml
name: CI (FHIR Validation)

on:
  push:
    branches: [ master, main ]
  pull_request:
    branches: [ master, main ]
  workflow_dispatch:

jobs:
  DOTNET_FHIR_VALIDATION:
    uses: medizininformatik-initiative/kerndatensatz-meta/.github/workflows/ci_dotnet_validation.yml@master
    with:
      ref: ${{ github.event.pull_request.head.ref }}
      SUSHI_VERSION: ${{ vars.SUSHI_VERSION }}
    secrets: inherit

  JAVA_FHIR_VALIDATION:
    uses: medizininformatik-initiative/kerndatensatz-meta/.github/workflows/ci_java_validation.yml@master
    with:
      ref: ${{ github.event.pull_request.head.ref }}
      PATH_TO_CONFORMANCE_RESOURCES: fsh-generated/resources
      PATH_TO_EXAMPLES: fsh-generated/resources
      JAVA_VALIDATION_ENABLED: true
      JAVA_VALIDATION_OPTIONS: -advisor-file advisor.json -resolution-context file:fsh-generated/resources/ -show-message-ids -txLog txlog.txt -forPublication -verbose
      JAVA_VALIDATOR_VERSION: ${{ vars.JAVA_VALIDATOR_VERSION }}
    secrets: inherit
```
