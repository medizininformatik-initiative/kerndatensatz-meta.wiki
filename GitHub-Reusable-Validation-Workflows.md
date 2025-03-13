# Reusable Validation Workflows

## Overview

This repository provides reusable GitHub Actions workflows for FHIR validation using .NET and Java-based tools. These workflows can be integrated into other repositories to validate FHIR conformance resources and example instances with terminology server support.

## Available Reusable Workflows

The reusable validation workflows are stored and published in this repository: [[medizininformatik-initiative/kerndatensatz-meta](https://github.com/medizininformatik-initiative/kerndatensatz-meta)](https://github.com/medizininformatik-initiative/kerndatensatz-meta)

### Workflows

- **DOTNET FHIR Validation**: Uses Firely.Terminal for validation.
- **JAVA FHIR Validation**: Uses the HL7 Java FHIR Validator.

## How to Use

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
    secrets: inherit

  JAVA_FHIR_VALIDATION:
    uses: medizininformatik-initiative/kerndatensatz-meta/.github/workflows/ci_java_validation.yml@master
    with:
      ref: ${{ github.event.pull_request.head.ref }}
      PATH_TO_CONFORMANCE_RESOURCES: fsh-generated/resources
      PATH_TO_EXAMPLES: fsh-generated/resources
      JAVA_VALIDATION_ENABLED: true
      JAVA_VALIDATION_OPTIONS: -advisor-file advisor.json -resolution-context file:fsh-generated/resources/ -show-message-ids
      JAVA_VALIDATOR_VERSION: ${{ vars.JAVA_VALIDATOR_VERSION }}
    secrets: inherit
```

## Additional Requirements for JAVA\_FHIR\_VALIDATION

For the **JAVA\_FHIR\_VALIDATION** workflow to function properly, an `advisor.json` file is required. More details about configuring this file can be found in the HL7 documentation: [Validator Advisor Framework](https://confluence.hl7.org/spaces/FHIR/pages/281216179/Validator+Advisor+Framework)