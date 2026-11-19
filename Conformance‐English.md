Deutsche Fassung: [Conformance](https://github.com/medizininformatik-initiative/kerndatensatz-meta/wiki/Conformance)

This page describes the conformance requirements that apply to all modules of the MII core data set: general requirements, the meaning of *Must Support*, and how to handle missing data.

Source: [Conformance in the Base module](https://medizininformatik-initiative.github.io/kerndatensatz-basis/en/conformance.html) ([General Requirements](https://medizininformatik-initiative.github.io/kerndatensatz-basis/en/general-requirements.html), [Must Support](https://medizininformatik-initiative.github.io/kerndatensatz-basis/en/must-support.html), [Missing Data](https://medizininformatik-initiative.github.io/kerndatensatz-basis/en/missing-data.html)).

---

## General Requirements

This section documents requirements common to all MII actors. The conformance verbs – **SHALL**, **SHOULD**, **MAY** – are defined in the [FHIR Conformance Rules](http://hl7.org/fhir/R4/conformance-rules.html#conflang).

### Conformance Verbs

Requirements in the MII core data set specifications are indicated by the following keywords, written in capital letters and based on [RFC-2119](https://datatracker.ietf.org/doc/html/rfc2119):

| English | German | Meaning |
| --- | --- | --- |
| MUST / SHALL | MUSS / MÜSSEN | Required, mandatory |
| MUST NOT / SHALL NOT | DARF NICHT / DÜRFEN NICHT | Prohibited |
| REQUIRED | VERPFLICHTEND | Required by specification |
| SHOULD | SOLL / SOLLEN | Recommended |
| SHOULD NOT | SOLL NICHT / SOLLEN NICHT | Not recommended |
| RECOMMENDED | EMPFOHLEN | Recommended |
| MAY | KANN / OPTIONAL | Optional |

### MII Conformance Artifacts

Each module lists the MII profiles defined for its implementation guide. MII profile [StructureDefinitions](http://hl7.org/fhir/R4/structuredefinition.html) define the *minimum* elements, extensions, vocabularies and ValueSets that **SHALL** be present, and constrain how the elements are used when using the profile.

The MII profile elements include *Mandatory* and *Must Support* requirements. Mandatory elements are required and have a minimum cardinality of 1 (min=1). The server and client expectations for *Must Support* elements are defined by MII; see [Must Support (MS)](#must-support-ms).

The CapabilityStatements of a module outline the conformance requirements and expectations for MII servers and client applications. They identify the specific profiles and RESTful transactions that need support. The MII profiles identify the structural constraints, terminology bindings and invariants. Implementers must refer to the CapabilityStatements for details on the RESTful transactions, specific profiles, and the search parameters applicable to each MII actor.

### Standards and Alignment

The MII core data set specifications are based, where possible, on international standards and terminologies. In particular, the following standards are highlighted:

* **[International Patient Summary (IPS)](http://hl7.org/fhir/uv/ips/)** – International standard for patient summaries
* **[German Base Profiles (Basisprofil DE R4)](https://ig.fhir.de/basisprofile-de/)** – Adaptation to the general conditions of the German healthcare system
* **[KBV FHIR Specifications](https://simplifier.net/organization/kassenrztlichebundesvereinigungkbv)** – Compatibility with specifications of the National Association of Statutory Health Insurance Physicians
* **[gematik FHIR Specifications](https://simplifier.net/organization/gematik)** – Compatibility with gematik specifications
* **[ISiK (Informationssysteme im Krankenhaus)](https://fachportal.gematik.de/informationen-fuer/isik)** – Reference specification for information systems in hospitals

Why a FHIR profile had to be adapted to the use cases of the Medical Informatics Initiative is explained in textual form on each profile page.

### Claiming Conformance to MII Profiles

#### Profile Support

Systems may deploy and support one or more MII profiles to represent clinical information. They use the profile's content model without any expectations to implement the MII interactions.

To support an MII profile:

* Servers **SHALL** be able to populate all profile data elements that are mandatory and flagged as *Must Support* as defined by that profile's StructureDefinition.
* Servers **SHOULD** declare support for an MII profile by including its official URL in the server's `CapabilityStatement.rest.resource.supportedProfile` element.
  * The official or "canonical" URL of an MII profile is given on its profile page.

#### Profile Support + Interaction Support

Systems may deploy and support one or more MII profiles to represent clinical information *and* support the RESTful interactions defined for those resources.

A conformant server:

* **SHALL** be able to populate all profile data elements that are mandatory and/or flagged as *Must Support* as defined by that profile's StructureDefinition.
* **SHOULD** declare conformance with the appropriate MII CapabilityStatement by including its official URL in the server's `CapabilityStatement.instantiates` element.
* **SHALL** specify the full capability details from the MII CapabilityStatement it claims to implement:
  * It **SHALL** declare support for the MII profile by including its official URL in the server's `CapabilityStatement.rest.resource.supportedProfile` element.
  * It **SHALL** declare support for the MII profile's FHIR RESTful transactions.

### Using Codes in MII Profiles

The following rules summarize the requirements defined by [FHIR Terminology](http://hl7.org/fhir/R4/terminologies.html) for coded elements (datatypes `CodeableConcept`, `Coding` and `code`).

#### Required Binding for Coded Elements

A [required binding](http://hl7.org/fhir/R4/terminologies.html#required) to a ValueSet means that one of the codes from the specified ValueSet **SHALL** be used. For `CodeableConcept`, which permits multiple codings and a text element, this rule applies to *at least* one of the codings; text alone is *not* valid.

When claiming conformance to a profile with required bindings:

* MII servers **SHALL** provide at least one code from the bound ValueSet (additional codes from other systems **MAY** be provided).
* MII clients **SHALL** be capable of processing the code from the bound ValueSet.

#### Extensible Binding for Coded Elements

An [extensible binding](http://hl7.org/fhir/R4/terminologies.html#extensible) means that one of the codes from the specified ValueSet **SHALL** be used if an applicable concept is present. If no suitable code exists in the ValueSet, alternate codes may be provided. For `CodeableConcept`, this rule applies to *at least* one of the codings. If only text is available and it has no conceptual overlap with the bound coded values, text alone may be used.

When claiming conformance to a profile with extensible bindings:

* MII servers **SHALL** provide:
  * a code from the bound ValueSet *if the concept exists* in the ValueSet,
  * or an alternative code *if the concept does not exist* in the ValueSet,
  * or text if only text is available.
* MII clients **SHALL** be capable of processing codes from the bound ValueSet, alternative codes, or text.

#### Multiple Codes in the CodeableConcept Datatype

Alternate codes may be provided in addition to the standard codes defined in required or extensible ValueSets. These "additional codings" may be equivalent to or narrower in meaning than the standard concept code.

For example, a diagnosis may include both an ICD-10-GM code and a SNOMED CT code:

```json
"code": {
  "coding": [
    {
      "system": "http://fhir.de/CodeSystem/bfarm/icd-10-gm",
      "code": "E11.90",
      "display": "Diabetes mellitus, Typ 2, ohne Komplikationen"
    },
    {
      "system": "http://snomed.info/sct",
      "code": "44054006",
      "display": "Diabetes mellitus type 2"
    }
  ]
}
```

### FHIR RESTful Search API Requirements

For all supported search interactions:

* Servers **SHALL** support the HTTP `POST`-based search.
* Servers **SHALL** support the `GET`-based search.

For the individual search parameter types:

* **Token search parameters** – [(how to search by token)](http://hl7.org/fhir/R4/search.html#token)
  * The client **SHALL** provide at least a code value and **MAY** provide both the system and code values.
  * The server **SHALL** support both code-only and system+code token searches.
* **Reference search parameters** – [(how to search by reference)](http://hl7.org/fhir/R4/search.html#reference)
  * The client **SHALL** provide at least an id value and **MAY** provide both the type and id values.
  * The server **SHALL** support both id-only and type+id reference searches.
* **Date search parameters** – [(how to search by date)](http://hl7.org/fhir/R4/search.html#date)
  * The client **SHALL** provide values precise to the *day* for elements of datatype `date` and to the *second + time offset* for elements of datatype `dateTime`.
  * The server **SHALL** support values precise to the *day* for `date` and to the *second + time offset* for `dateTime`.

### Modifier Elements

A FHIR [modifier element](http://hl7.org/fhir/R4/conformance-rules.html#isModifier) is an element that modifies the meaning of a resource element. Not all modifier elements are mandatory or *Must Support*, and there is no requirement to support them. For modifier elements that are mandatory or *Must Support*, servers and clients **SHALL** be able to process them.

FHIR clients need to be aware of unexpected modifier elements in the data they receive, because these can alter the meaning of the data and can lead to errors or even security risks if not properly handled. Unless a client determines it can process them safely, rejection is typically the only safe action if unexpected modifier elements are present.

Examples of modifiers that may not be *Must Support* elements in MII profiles:

* the `modifierExtension` element common to all profiles
* `Observation.valueQuantity.comparator`
* `Patient.active`

Implementers **SHOULD** review the profile pages carefully to understand which elements are modifiers and how they affect the interpretation of the resource.

For missing data, see [Handling Missing Data](#handling-missing-data).

---

## Must Support (MS)

For querying and reading MII profiles, *Must Support* on any profile data element **SHALL** be interpreted as follows.

### Mandatory Elements

Elements of a FHIR resource can be defined in a profile as mandatory or as [Must Support](http://hl7.org/fhir/R4/profiling.html#mustsupport). Mandatory elements are elements with a minimum cardinality of 1 (min=1). When an element is mandatory, the data is expected to always be present. In rare cases, data may be missing despite a minimum cardinality of 1; see [Handling Missing Data](#handling-missing-data).

### Must Support Elements

Resource elements marked as *Must Support* (MS) in a profile must be supported by systems that claim conformance to that profile. This is independent of cardinality: an element can have a minimum cardinality of 0 and still have to be supported by systems.

A distinction is made between data-requesting systems (recipients/clients) and data-providing systems (senders/servers). In the context of the MII infrastructure, the FHIR API of a Data Integration Center (DIZ) is the sending system that accepts requests.

#### Server Expectations

For *Must Support* elements, the server (sender) **SHALL** be capable of

* meaningfully populating the element with data (e.g. via ETL processes from the primary systems), if the data is locally available,
* storing the element in a resource,
* making it retrievable upon request (e.g. for a feasibility query).

#### Client Expectations

For *Must Support* elements, the client (recipient) **SHALL** be capable of

* displaying the element to the user,
* considering it for calculations or other further processing,
* processing resource instances containing *Must Support* elements without generating an error or causing the application to fail.

#### Missing Must Support Data

* When information on a particular data element is not present and the reason for absence is unknown, MII servers **SHALL NOT** include the data element in the resource instance returned as part of the query results.
* When querying MII servers, MII clients **SHALL** interpret missing data elements within resource instances as data not present in the MII server's system.
* When information on a particular data element is missing and the MII server knows the precise reason for the absence, MII servers **SHOULD** send the reason following [Handling Missing Data](#handling-missing-data).

### Presentation of Must Support and Mandatory Elements

On each profile page, several formal views of the profile contents are displayed as a tree, under tabs labeled "Differential Table", "Key Elements Table" and "Snapshot Table".

#### Differential Table View

Elements whose cardinality in the "Card." column starts with 1 (e.g. `1..1`) are *mandatory* elements. *Must Support* elements are flagged with a red **S** in the "Differential Table" view.

#### Must Support – Primitive Elements

Primitive elements are single elements with a primitive value. For *Must Support* primitive elements, the server **SHALL** be capable of providing the element value, and the client **SHALL** be capable of processing the element value.

Example: `Patient.birthDate` is marked as *Must Support*.

* MII servers **SHALL** be capable of providing a value in `Patient.birthDate`.
* MII clients **SHALL** be capable of processing the value in `Patient.birthDate`.

#### Must Support – Complex Elements

Complex elements are composed of primitive and other complex elements. For any complex element marked as *Must Support*, the server **SHALL** be capable of providing the sub-element values that are marked as *Must Support*. If no sub-elements are marked as *Must Support*, the server **SHALL** be capable of providing at least one sub-element value. The client **SHALL** be capable of processing the *Must Support* sub-element values. When sub-elements of a complex element are marked as *Must Support*, the expectation for the parent element is fulfilled by supporting those sub-elements.

Example: `Patient.name` is marked as *Must Support* and has the *Must Support* sub-elements `family` and `given`.

* MII servers **SHALL** be capable of providing values in `Patient.name.family` and `Patient.name.given`.
* MII clients **SHALL** be capable of processing the values in `Patient.name.family` and `Patient.name.given`.

If a sub-element is marked as *Must Support* and the parent element is not, there is *no expectation* to support the parent. However, if the parent element is represented in the structure, servers **SHALL** support the *Must Support* sub-elements.

#### Must Support – Resource References

When a *Must Support* element of type `Reference` has a single target profile, that target profile **SHALL** be supported.

Example: `Condition.subject` references the MII Patient profile and is marked as *Must Support*.

* MII servers **SHALL** be capable of providing `Condition.subject` with a valid reference to an MII Patient resource.
* MII clients **SHALL** be capable of processing `Condition.subject` with a valid reference to an MII Patient resource.

When a *Must Support* reference element has multiple target profiles and none of them is marked as *Must Support*, *at least one* target profile **SHALL** be supported.

#### Must Support – Choice of Data Types

For *Must Support* elements with a choice of datatypes (`[x]`), the server **SHALL** support the datatypes marked as *Must Support*, and the client **SHALL** be capable of processing all datatypes marked as *Must Support*.

Example: `Observation.value[x]` has several *Must Support* datatypes.

* MII servers **SHALL** be capable of populating the datatypes marked as *Must Support* (e.g. `valueQuantity`, `valueCodeableConcept`, `valueString`).
* MII clients **SHALL** be capable of processing all datatypes marked as *Must Support*.
* Systems **MAY** support other datatypes, but this is not a requirement.

#### Must Support – Slices

FHIR profiles use [slicing](http://hl7.org/fhir/R4/profiling.html#slicing) to define constraints on repeating elements. The element that defines the slicing discriminator may be marked as *Must Support*, but each slice must be explicitly marked as *Must Support* to define its conformance requirements. For *Must Support* slices, the server **SHALL** be capable of providing data that conforms to the slices explicitly marked as *Must Support*, and the client **SHALL** be capable of processing such data.

Example: `identifier` is a *Must Support* element with slices for different identifier types. Only the slices explicitly marked as *Must Support* are required.

* MII servers **SHALL** be capable of providing identifiers that conform to the *Must Support* slices.
* MII clients **SHALL** be capable of processing identifiers that conform to the *Must Support* slices.
* Systems **MAY** support other slices, but this is not required.

---

## Handling Missing Data

There are situations when information on a particular data element is missing and the source system does not know the reason for the absence of data.

This section provides guidance for MII DIZ servers on handling missing data in resources of the MII core data set modules. The rules align with the [FHIR core specification](https://hl7.org/fhir/R4/extensibility.html#Special-Case) and are consistent with international best practices as defined in the [International Patient Summary (IPS)](https://hl7.org/fhir/uv/ips/Empty-Sections-and-Missing-Data.html).

### Elements with Minimum Cardinality 0

**Rule:** If the source system has no data for an element with a minimum cardinality of 0 (including elements marked as [Must Support](#must-support-ms)), the data element **SHALL** be omitted from the resource.

This applies to both non-coded and coded elements with min = 0.

### Mandatory Elements (Minimum Cardinality > 0)

**Rule:** If the data element is mandatory (minimum cardinality > 0), it **SHALL** be present even if the source system has no data or does not know the reason for the absence of data.

How missing data is represented in mandatory elements depends on whether the element is coded or non-coded.

#### Non-Coded Data Elements

For mandatory non-coded data elements (e.g. `string`, `HumanName`, `Address`) without data, systems **SHALL** use the [DataAbsentReason](http://hl7.org/fhir/R4/extension-data-absent-reason.html) extension in the datatype with the code `unknown`.

**Code:** `unknown` – The value is expected to exist but is not known.

**Example:** Patient resource where the patient's name is not available:

```json
{
  "resourceType": "Patient",
  "id": "example-missing-name",
  "name": [
    {
      "extension": [
        {
          "url": "http://hl7.org/fhir/StructureDefinition/data-absent-reason",
          "valueCode": "unknown"
        }
      ]
    }
  ],
  "gender": "unknown",
  "birthDate": "1990-01-01"
}
```

#### Coded Data Elements

For coded data elements, the approach depends on the binding strength of the element.

##### Example, Preferred or Extensible Binding Strength

For mandatory elements with an `example`, `preferred` or `extensible` binding (datatypes `CodeableConcept` or `Coding`):

1. **If the source system has text but no coded data**, systems **SHALL** use only the `text` element.
   * For the `Coding` datatype, the text is given in the `display` element.
2. **If there is neither text nor coded data**, systems **SHALL** use
   * the appropriate "unknown" concept code from the bound ValueSet, if available,
   * otherwise the code `unknown` from the [DataAbsentReason](http://hl7.org/fhir/R4/codesystem-data-absent-reason.html) CodeSystem.

**Example:** Condition resource where the value of the mandatory element `Condition.code` is unknown:

```json
{
  "resourceType": "Condition",
  "id": "example-unknown-code",
  "clinicalStatus": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/condition-clinical",
        "code": "active"
      }
    ]
  },
  "code": {
    "coding": [
      {
        "system": "http://hl7.org/fhir/CodeSystem/data-absent-reason",
        "code": "unknown",
        "display": "Unknown"
      }
    ]
  },
  "subject": {
    "reference": "Patient/example"
  }
}
```

##### Required Binding Strength

For elements with a `required` binding (datatypes `CodeableConcept`, `Coding` or `code`):

1. If the ValueSet contains an appropriate "unknown" concept code, that code is used.
2. If the ValueSet does not contain an appropriate "unknown" concept code, a concept from the ValueSet **SHALL** be used; otherwise the instance is not conformant.

### See Also

* [Must Support (MS)](#must-support-ms) – Server and client expectations for *Must Support* elements
* [General Requirements](#general-requirements) – Using codes and claiming conformance
* [FHIR R4 Conformance Rules](http://hl7.org/fhir/R4/conformance-rules.html#missing) – Missing data in the FHIR core specification
