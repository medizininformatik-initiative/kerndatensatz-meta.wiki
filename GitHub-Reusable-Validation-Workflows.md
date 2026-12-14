# Reusable Validation Workflows

## Overview

The MII provides reusable GitHub Actions workflows for FHIR validation using .NET and the Java-based FHIR validator tool. These workflows can be integrated into other repositories to validate FHIR conformance resources and example instances with terminology server support.

> **Moved (November 2026).** The reusable validation workflows now live in the module template, [`mii-kds-module-template`](https://github.com/medizininformatik-initiative/mii-kds-module-template), and are released there. Their inputs and secrets are unchanged. The copies in `kerndatensatz-meta` are no longer developed; they stay until no module calls them. Background: [ADR 0005](https://github.com/medizininformatik-initiative/mii-kds-module-template/blob/main/docs/adr/0005-reusable-validation-hosted-here.md).

## Available Reusable Workflows

The reusable validation workflows are stored and released in the module template: https://github.com/medizininformatik-initiative/mii-kds-module-template/tree/main/.github/workflows (`ci_dotnet_validation.yml`, `ci_java_validation.yml`).

A module calls them pinned to the **commit SHA of a template release**, with the version as a trailing comment, never to a branch such as `@master`. Dependabot raises the pin when the template releases. All workflows the template offers to a module (build, validation, release, publication), their switches and the required secrets are described in the template's [`docs/workflows.md`](https://github.com/medizininformatik-initiative/mii-kds-module-template/blob/main/docs/workflows.md).

### Workflows

- **DOTNET_FHIR_VALIDATION**:
  - Uses Firely Terminal: https://github.com/FirelyTeam/firely-terminal-pipeline
  - Due to limitations in the current validation pipeline, the .NET validator is configured to **always pass validation successfully and return no errors**, even when issues are present. Users are strongly advised to check the logs for potential errors and warnings that may not be reflected in the validation result.
  - Incorporates the Simplifier Quality Control Engine, which can be utilized to check e.g. the MII naming conventions for resources. Quality control requires the following file to be present in the repository: `qc/custom.rules.yaml`. Documentation how to write rules can be found here: https://simplifier.net/docs/qualitycontrol/
  - SUSHI is enabled by default and will compile FSH files present in the repository. If the generated FHIR files are not committed before the workflow runs, the GitHub Actions Bot will automatically commit the files located in `fsh-generated/resources/`.

- **JAVA_FHIR_VALIDATION**: 
  - Uses the HL7 Java FHIR validator: https://confluence.hl7.org/spaces/FHIR/pages/35718580/Using+the+FHIR+Validator
  - The validation engine uses the SU-TermServ terminology server to validate codes from terminologies such as SNOMED CT: https://www.ontoserver.mii-termserv.de/
  - The Java FHIR validation workflow is configured to fail if errors occur.
  - Known errors can be tolerated and suppressed by using the validator advisor framework. By default the validator output will show message ids for warnings and errors. These messages can be suppressed by id or by id and path. The workflow requires the file `advisor.json` to be present in the repository. Additional information: https://confluence.hl7.org/spaces/FHIR/pages/281216179/Validator+Advisor+Framework 
  - optional additional filtering out known issues: https://github.com/patrick-werner/validation-outcome-markdown-renderer

- **RELEASE**:
  - The release workflow automates the process of creating GitHub releases for CDS modules.
  - Trigger:
    - Automatically runs when a version tag is pushed (format: `v[major].[minor].[patch][optional-suffix]`)
    - Examples: `v2025.0.0-alpha.1`, `v2025.0.0-rc.1`, `v2025.0.0`
  - Process:
    - Validation: first runs FHIR validation jobs (.NET and Java FHIR validation) to ensure quality
    - Release creation: if validation passes, creates a GitHub release with:
      - Name: Uses the version tag (e.g., "v2025.0.0")
      - Status: Draft release (requires manual publishing)
      - Pre-release: Automatically marked if version contains `-` (e.g., `-alpha.1`, `-rc.1`)
      - Description: Remove the standard template mentioning FHIR package download from Simplifier after adding the package.
      - Release Notes: Under `Changes` there will be auto-generated notes from commits since last release. Add your own change notes here.
    - Manual steps required:
      - Download the package from Simplifier
      - Manually attach the package to the draft release
      - Publish the draft release when ready
  - Usage to create a relase: 
    ```
    git tag v2025.0.0
    git push origin v2025.0.0
    ```

- **NOTIFY_ZULIP**:
  - The Zulip notification workflow automatically announces new releases to the MII Zulip chat [Kerndatensatz > Releases](https://mii.zulipchat.com/#narrow/channel/430086-MII-Kerndatensatz/topic/Releases) channel.
  - Trigger:
    - Automatically runs when a GitHub release is published (not when created as draft)
    - Only triggers after manual publication of the release
  - Process:
    - Message posting: sends a formatted message to the MII-Kerndatensatz Zulip stream with:
      - Stream: "MII-Kerndatensatz"
      - Topic: "Releases"
      - Content: Release tag, repository name, full release notes, and GitHub link
      - Format: Uses Zulip markdown for proper formatting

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

The example pins template release v0.15.0; use the commit SHA of the current release. A module created from the template already carries these calls in `.github/workflows/validation.yml`.

```yaml
name: CI (FHIR Validation & Release)

on:
  push:
    branches: [ master, main ]
    tags:
    - 'v[0-9]+.[0-9]+.[0-9]+*'
  pull_request:
    branches: [ master, main ]
  workflow_dispatch:
  release:
    types: [published]

jobs:
  DOTNET_FHIR_VALIDATION:
    if: github.event_name != 'release'
    uses: medizininformatik-initiative/mii-kds-module-template/.github/workflows/ci_dotnet_validation.yml@0fe43b730ff59ab6fea9c87ffb708f5c64a2dfa0 # v0.15.0
    with:
      ref: ${{ github.event.pull_request.head.ref || github.ref }}
      SUSHI_VERSION: ${{ vars.SUSHI_VERSION }}
    secrets: inherit

  JAVA_FHIR_VALIDATION:
    if: github.event_name != 'release'
    uses: medizininformatik-initiative/mii-kds-module-template/.github/workflows/ci_java_validation.yml@0fe43b730ff59ab6fea9c87ffb708f5c64a2dfa0 # v0.15.0
    with:
      ref: ${{ github.event.pull_request.head.ref || github.ref }}
      PATH_TO_CONFORMANCE_RESOURCES: fsh-generated/resources
      PATH_TO_EXAMPLES: fsh-generated/resources
      JAVA_VALIDATION_ENABLED: true
      JAVA_VALIDATION_OPTIONS: ${{ vars.JAVA_VALIDATION_OPTIONS }}
      JAVA_VALIDATOR_VERSION: ${{ vars.JAVA_VALIDATOR_VERSION }}
      VALIDATION_REPORT_FILTERS: |
        filename | messageId | detailsWildcard | location
    secrets: inherit

  RELEASE:
    if: startsWith(github.ref, 'refs/tags/v') && github.event_name != 'release'
    needs: [DOTNET_FHIR_VALIDATION, JAVA_FHIR_VALIDATION]
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        
      - name: Prepare version
        id: prep-version
        run: |
          VERSION=${GITHUB_REF#refs/tags/}
          echo "version=${VERSION}" >> $GITHUB_OUTPUT
          
      - name: Release
        uses: softprops/action-gh-release@v2
        with:
          name: "${{ steps.prep-version.outputs.version }}"
          draft: true
          prerelease: ${{ contains(steps.prep-version.outputs.version, '-') }}
          generate_release_notes: true
          body: |
            ## MII IG <Modulname> Release ${{ steps.prep-version.outputs.version }}
            
            <!-- DELETE START -->
            Download the FHIR package from Simplifier and manually attach it to this release.
            <!-- DELETE END -->
            
            ### Changes

            <!-- DELETE START -->
            Add your own release notes here.
            <!-- DELETE END -->

            See the auto-generated release notes below.

  NOTIFY_ZULIP:
    if: github.event_name == 'release' && github.event.action == 'published'
    runs-on: ubuntu-latest
    steps:
      - name: Post release to Zulip
        uses: zulip/github-actions-zulip/send-message@v1
        with:
          api-key: ${{ secrets.ZULIP_API_KEY }}
          email: "kds-github-bot@mii.zulipchat.com"
          organization-url: "https://mii.zulipchat.com/"
          to: "MII-Kerndatensatz"
          type: "stream"
          topic: "Releases"
          content: |
            **New Release:** `${{ github.event.release.tag_name }}`
            **Repository:** `${{ github.repository }}`

            ${{ github.event.release.body }}
            
            🔗 [View on GitHub](${{ github.event.release.html_url }})
```
