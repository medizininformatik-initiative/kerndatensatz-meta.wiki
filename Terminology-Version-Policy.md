## Terminology Version Policy for MII Core Data Set Releases

### SNOMED CT

To ensure stable and reproducible ValueSet expansions, each MII Core Data Set release (CalVer) is bound to a specific SNOMED CT International Release.

MII Release (CalVer) | SNOMED CT Version (International) | Specific version string
-- | -- | --
v2025.* | 2024-07-01 | `http://snomed.info/sct/900000000000207008/version/20240701`
v2026.* | 2025-07-01 | `http://snomed.info/sct/900000000000207008/version/20250701`
v2027.* | 2026-07-01 | `http://snomed.info/sct/900000000000207008/version/20260701`

Note: ValueSets within a given CalVer release should use the same SNOMED CT version listed above.

### LOINC

MII Release (CalVer) | LOINC Version | Specific version string
-- | -- | --
v2027.* | 2.82 | `2.82`

### Example

This ValueSet follows the recommended FHIR pattern for binding to a specific SNOMED CT release:
* `system` remains the generic SNOMED CT URI (`http://snomed.info/sct`), as required by FHIR.
* `version` provides the exact SNOMED CT International Release used in the current MII CalVer (e.g., …/version/20240701).

filter ensures the ValueSet is expanded within that fixed version, making expansions reproducible and preventing results from shifting when new SNOMED releases appear.

Using this pattern guarantees consistent, reproducible ValueSet expansions across all MII IG modules and across different terminology servers.

Here is a minimal example with non-essential elements removed:

```json
{
  "resourceType": "ValueSet",
  "compose": {
    "include": [
      {
        "system": "http://snomed.info/sct",
        "version": "http://snomed.info/sct/900000000000207008/version/20240701",
        "filter": [
          {
            "property": "concept",
            "op": "descendent-of",
            "value": "71388002"
          }
        ]
      }
    ]
  }
}
``` 

### Additional Note on Instance-Level Coding

The requirement to use a fixed SNOMED CT version applies only to ValueSets within a given CalVer release.
At the moment, MII profiles do not enforce population of `Coding.version` for SNOMED CT in instance data.
This means:
* ValueSets → version required (for stable expansion)
* Instances → version not required for SNOMED CT

For comparison, MII profiles do currently enforce `Coding.version` for the following code systems:
* ICD-10-GM
* OPS
* ATC

Versioning constraints for SNOMED CT at the instance level may be introduced in future releases, but are not part of the current rules.