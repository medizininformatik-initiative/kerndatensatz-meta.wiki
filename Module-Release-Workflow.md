This guide describes the step-by-step process to create a new release of a MII CDS Module.

> **Transition phase (release 2027).** During the transition, the packages of the modules are published centrally by Thomas Debertshäuser. After the 2027 release, each module releases on its own through the release workflow.
>
> For speed, the procedure in the transition is:
> - The package is **built with the IG Publisher**.
> - It is then uploaded to Simplifier with the **Simplifier CLI**, not through the website.
> - Packages are **no longer released through the Simplifier package release page** (step 6 below).
> - After the manual upload the packages remain available on Simplifier as before.
>
> Exceptions in release 2027: the **Base** module and **Soziodemographische Daten** release directly into the IG registry.

## Prerequisites

- Write access to the module's GitHub repository
- Admin access to the module's Simplifier project
- GitHub repository must be configured with [GitHub Reusable Validation Workflows](https://github.com/medizininformatik-initiative/kerndatensatz-meta/wiki/GitHub-Reusable-Validation-Workflows)

## Release Process

### 1. Create Release Branch

Create a new branch for the release preparation:

```bash
git checkout main
git pull origin main
git checkout -b release/v2025.0.1
```

Replace `2025.0.1` with your target version number.

### 2. Update Version Information

Update the version number in all relevant files:

> As long as packages are published through Simplifier, the version in `package.json` (2.2) must be updated as well, also for modules built with the IG Publisher. It may have to be set by hand before the upload. `guide.yaml` (2.4) applies only where the module still has a Simplifier guide.

#### 2.1 SUSHI Configuration
- **File**: `sushi-config.yaml`
- **Parameter**: `version`
- **Example**: `version: 2025.0.1`

#### 2.2 NPM Package Configuration
- **File**: `package.json`
- **Parameter**: `version`
- **Example**: `"version": "2025.0.1"`

#### 2.3 Quality Control Rules
- **File**: `qc/custom.rules.yaml`
- **Update**: Version checks and validation rules as needed

#### 2.4 Implementation Guide Configuration
- **File**: `implementation-guides/ImplementationGuide-2025/guide.yaml`
- **Parameter**: `version`
- **Example**: `version: 2025.0.1`

#### 2.5 FHIR Resources
Update version references in:
- Conformance resources (`StructureDefinition.version`, `ValueSet.version`, etc.)
- Example instances (`Resource.meta.profile`)
- CapabilityStatement resources
- Implementation Guide resource

### 3. Update Release Notes

#### 3.1 Implementation Guide Release Notes
- **File**: Update the Release Notes page in the Implementation Guide using the IG Editor on Simplifier, or by editing the Markdown file in source control (whichever method you’re using).
- **Content**: Add change notes for the new version

### 4. Create Pull Request

```bash
git add .
git commit -m "Prepare release v2025.0.1"
git push origin release/v2025.0.1
```

1. Open a Pull Request from `release/v2025.0.1` to `main`
2. Title: e.g. `Release v2025.0.1`
3. Wait for all validation workflows to complete successfully:
   - DOTNET_FHIR_VALIDATION
   - JAVA_FHIR_VALIDATION

### 5. Merge and Tag Release

1. **Merge the PR** into `main` branch
2. **Create and push the git tag**:

```bash
git checkout main
git pull origin main
git tag v2025.0.1
git push origin v2025.0.1
```

3. **Monitor the [RELEASE](https://github.com/medizininformatik-initiative/kerndatensatz-meta/wiki/GitHub-Reusable-Validation-Workflows#workflows) workflow**: The GitHub Actions workflow will automatically create a draft release.

### 6. Simplifier Package Publishing

> **Not used for release 2027.** Packages are built with the IG Publisher and uploaded with the Simplifier CLI; see the note at the top of this page. The steps below describe the earlier procedure.

#### 6.1 Sync to Simplifier
- Ensure the `main` branch is synced to Simplifier (or whichever branch is synced to Simplifier)
- Verify all changes are reflected in the Simplifier project

#### 6.2 Update Dependencies
1. Navigate to your project in Simplifier
2. Go to **Dependencies** tab
3. Click **Restore**
4. Verify all dependencies are up to date

#### 6.3 Publish Package
1. Make sure your Simplifier project is configured to use the [Bake Pipeline](https://docs.fire.ly/projects/Simplifier/data_governance_and_quality_control/simplifierPackages.html#bake-pipeline) with the recommended **package.bake.yaml** file configuration:
```yaml
to-json:
  - source: input
  - category: Resource
  - transform: json
  - target: staging
 
generate-snapshots:
  - source: staging
  - category: StructureDefinition
  - action: snapshot
  - target: staging
 
move-conformance-resources:
  - source: staging
  - category: Conformance
  - filter: status='active'
  - move: /package/
  - target: output
 
move-examples:
  - source: staging
  - category: Instance
  - move: /package/examples
  - target: output
 
manifest:
  - files: package.json
  - move: /package
 
index-file:
  - source: output
  - files: /package/**/*.json
  - action: create-package-index
  - move: /package
```
2. In Simplifier, navigate to the **Releases** tab
3. Next to the last released package, click the 'hamburger menu' icon (☰) and chose **Create a new version**
4. Enter the version matches your release (e.g., `2025.0.1`) and release notes in the designated fields
5. Click publish and wait for the process to finish
6. Download the published package (.tgz file)

### 7. Finalize GitHub Release

1. **Navigate to the draft release** created by the GitHub Actions workflow
2. **Edit the release**:
   - Verify the release title: `v2025.0.1`
   - Update the description with detailed release notes
   - Remove placeholder comments (marked with `<!-- DELETE START -->` and `<!-- DELETE END -->`)
3. **Attach the package**:
   - Attach the package the IG Publisher built for this release (`output/package.tgz` of the release build), not a download from Simplifier.
   - Modules that use the module template's `module-release.yml` get the package attached to the draft release automatically; check that it is there.
4. **Publish the release** (change from draft to published)
5. **[NOTIFY_ZULIP](https://github.com/medizininformatik-initiative/kerndatensatz-meta/wiki/GitHub-Reusable-Validation-Workflows#workflows) job** from GitHub Actions workflow will automatically announce the release on the MII Zulip.

### 8. Implementation Guide Export and Updates

1. In Simplifier, navigate to the **Guides** tab
2. Next to the implementation guide, click the 'hamburger menu' icon (☰) and chose **Export**
3. Upload the implementation guide .zip file to the TMF SharePoint under the Core Dataset Modules section
4. Notify TMF that a new version of the Implementation Guide is available

## Post-Release Checklist

- [ ] Verify the release is visible on GitHub
- [ ] Announce the release to other relevant stakeholders
- [ ] Update the [CDS Modules Version overview list](https://github.com/medizininformatik-initiative/kerndatensatz-meta/wiki/%C3%9Cbersicht-%C3%BCber-Versionen-der-Kerndatensatz%E2%80%90Module)










