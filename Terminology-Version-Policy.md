## SNOMED CT Version Policy for MII Core Data Set Releases

To ensure stable and reproducible ValueSet expansions, each MII Core Data Set release (CalVer) is bound to a specific SNOMED CT International Release.

MII Release (CalVer) | SNOMED CT Version (International) | Specific version string
-- | -- | --
v2025.* | 2024-07-01 | `http://snomed.info/sct/900000000000207008/version/20240701`
v2026.* | 2025-07-01 | `http://snomed.info/sct/900000000000207008/version/20250701`

Note: All profiles, ValueSets, and bindings within a given CalVer release should use the same SNOMED CT version listed above.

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

