## Terminology Version Policy for MII Core Data Set Releases

### SNOMED CT

To ensure stable and reproducible ValueSet expansions, each MII Core Data Set release (CalVer) is bound to a specific SNOMED CT release. Up to v2026 this is the International Edition; from v2027 it is the German Edition (Germany National Extension, module `11000274103`). The German Edition contains the International content of the release it is based on plus the German descriptions.

MII Release (CalVer) | SNOMED CT Edition | Based on International Release | Specific version string
-- | -- | -- | --
v2025.* | International | 2024-07-01 | `http://snomed.info/sct/900000000000207008/version/20240701`
v2026.* | International | 2025-07-01 | `http://snomed.info/sct/900000000000207008/version/20250701`
v2027.* | German Edition 2026-11-15 | 2026-10-01 | `http://snomed.info/sct/11000274103/version/20261115`

Note: ValueSets within a given CalVer release should use the same SNOMED CT version listed above. The German Edition is available on the MII terminology server (`ontoserver.mii-termserv.de`); tx.fhir.org resolves it through its terminology server registry to the HL7 Germany terminology server (`tx.fhir.de`).

### LOINC

MII Release (CalVer) | LOINC Version | Specific version string
-- | -- | --
v2027.* | 2.83 | `2.83`

### Example

This ValueSet follows the recommended FHIR pattern for binding to a specific SNOMED CT release:
* `system` remains the generic SNOMED CT URI (`http://snomed.info/sct`), as required by FHIR.
* `version` provides the exact SNOMED CT Release used in the current MII CalVer (e.g., …/version/20240701).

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
        "version": "http://snomed.info/sct/11000274103/version/20261115",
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