English version: [Conformance (English)](https://github.com/medizininformatik-initiative/kerndatensatz-meta/wiki/Conformance-English)

Diese Seite beschreibt die Konformitätsanforderungen, die für alle Module des MII-Kerndatensatzes gelten: allgemeine Anforderungen, die Bedeutung von *Must Support* und den Umgang mit fehlenden Daten.

Quelle: [Konformität im Basismodul](https://medizininformatik-initiative.github.io/kerndatensatz-basis/de/conformance.html) ([Allgemeine Anforderungen](https://medizininformatik-initiative.github.io/kerndatensatz-basis/de/general-requirements.html), [Must Support](https://medizininformatik-initiative.github.io/kerndatensatz-basis/de/must-support.html), [Fehlende Daten](https://medizininformatik-initiative.github.io/kerndatensatz-basis/de/missing-data.html)).

---

## Anforderungsdokumentation

Dieser Abschnitt dokumentiert Anforderungen, die für alle MII-Akteure gelten. Die verwendeten Konformitätsverben – **MUSS**, **SOLL**, **KANN** – sind in den [FHIR Conformance Rules](http://hl7.org/fhir/R4/conformance-rules.html#conflang) definiert.

### Konformitätsverben

Anforderungen in den Spezifikationen des MII-Kerndatensatzes werden durch die folgenden Schlüsselwörter gekennzeichnet, die in Großbuchstaben geschrieben sind und auf [RFC-2119](https://datatracker.ietf.org/doc/html/rfc2119) basieren:

| Deutsch | Englisch | Bedeutung |
| --- | --- | --- |
| MUSS / MÜSSEN | MUST / SHALL | Erforderlich, verpflichtend |
| DARF NICHT / DÜRFEN NICHT | MUST NOT / SHALL NOT | Verboten |
| VERPFLICHTEND | REQUIRED | Durch Spezifikation erforderlich |
| SOLL / SOLLEN | SHOULD | Empfohlen |
| SOLL NICHT / SOLLEN NICHT | SHOULD NOT | Nicht empfohlen |
| EMPFOHLEN | RECOMMENDED | Empfohlen |
| KANN / OPTIONAL | MAY | Optional |

### MII-Konformitätsartefakte

Jedes Modul listet die für seinen Implementierungsleitfaden definierten MII-Profile auf. MII-Profil-[StructureDefinitions](http://hl7.org/fhir/R4/structuredefinition.html) definieren die *minimalen* Elemente, Extensions, Vokabulare und ValueSets, die vorhanden sein **MÜSSEN**, und schränken ein, wie die Elemente bei Verwendung des Profils verwendet werden.

Die MII-Profilelemente umfassen *verpflichtende* und *Must Support* Anforderungen. Verpflichtende Elemente sind erforderlich und haben eine Mindest-Kardinalität von 1 (min=1). Die Erwartungen an Server und Clients für *Must Support* Elemente definiert die MII; siehe [Must Support (MS)](#must-support-ms).

Die CapabilityStatements eines Moduls beschreiben die Konformitätsanforderungen und -erwartungen für MII-Server und Client-Anwendungen. Sie identifizieren die spezifischen Profile und RESTful-Transaktionen, die unterstützt werden müssen. Die MII-Profile identifizieren die strukturellen Einschränkungen, Terminologiebindungen und Invarianten. Für Details zu den RESTful-Transaktionen, spezifischen Profilen und den für jeden MII-Akteur anwendbaren Suchparametern sind die CapabilityStatements maßgeblich.

### Standards und Harmonisierung

Die MII-Kerndatensatz-Spezifikationen basieren, wo möglich, auf internationalen Standards und Terminologien. Insbesondere werden folgende Standards hervorgehoben:

* **[International Patient Summary (IPS)](http://hl7.org/fhir/uv/ips/)** – Internationaler Standard für Patientenkurzakten
* **[Deutsche Basisprofile (Basisprofil DE R4)](https://ig.fhir.de/basisprofile-de/)** – Anpassung an die Rahmenbedingungen des deutschen Gesundheitswesens
* **[KBV FHIR-Spezifikationen](https://simplifier.net/organization/kassenrztlichebundesvereinigungkbv)** – Kompatibilität mit Spezifikationen der Kassenärztlichen Bundesvereinigung
* **[gematik FHIR-Spezifikationen](https://simplifier.net/organization/gematik)** – Kompatibilität mit gematik-Spezifikationen
* **[ISiK (Informationssysteme im Krankenhaus)](https://fachportal.gematik.de/informationen-fuer/isik)** – Referenzspezifikation für Informationssysteme im Krankenhaus

Die Notwendigkeit der Anpassung der FHIR-Profile an die Anwendungsfälle der Medizininformatik-Initiative wird auf jeder Profilseite in Textform erläutert.

### Beanspruchung der Konformität zu MII-Profilen

#### Profilunterstützung

Systeme können ein oder mehrere MII-Profile zur Repräsentation klinischer Informationen bereitstellen und unterstützen. Sie verwenden das Inhaltsmodell des Profils ohne Erwartung, die MII-Interaktionen zu implementieren.

Um ein MII-Profil zu unterstützen:

* **MUSS** ein Server in der Lage sein, alle Profildatenelemente zu befüllen, die verpflichtend sind und als *Must Support* gekennzeichnet sind, wie in der StructureDefinition dieses Profils definiert.
* **SOLL** ein Server die Unterstützung für ein MII-Profil deklarieren, indem er dessen offizielle URL im Element `CapabilityStatement.rest.resource.supportedProfile` angibt.
  * Die offizielle oder „kanonische“ URL eines MII-Profils steht auf der jeweiligen Profilseite.

#### Profilunterstützung + Interaktionsunterstützung

Systeme können ein oder mehrere MII-Profile zur Darstellung klinischer Informationen bereitstellen und unterstützen *und* die für diese Ressourcen definierten RESTful-Interaktionen unterstützen.

Ein konformer Server:

* **MUSS** in der Lage sein, alle Profildatenelemente zu befüllen, die verpflichtend und/oder als *Must Support* gekennzeichnet sind, wie in der StructureDefinition dieses Profils definiert.
* **SOLL** die Konformität mit dem entsprechenden MII-CapabilityStatement deklarieren, indem er dessen offizielle URL im Element `CapabilityStatement.instantiates` angibt.
* **MUSS** die vollständigen Fähigkeiten aus dem MII-CapabilityStatement angeben, das er zu implementieren beansprucht:
  * Er **MUSS** die Unterstützung für das MII-Profil deklarieren, indem er dessen offizielle URL im Element `CapabilityStatement.rest.resource.supportedProfile` angibt.
  * Er **MUSS** die Unterstützung für die FHIR-RESTful-Transaktionen des MII-Profils deklarieren.

### Verwendung von Codes in MII-Profilen

Die folgenden Regeln fassen die durch [FHIR Terminology](http://hl7.org/fhir/R4/terminologies.html) definierten Anforderungen für codierte Elemente (Datentypen `CodeableConcept`, `Coding` und `code`) zusammen.

#### Required Binding für codierte Elemente

Ein [Required Binding](http://hl7.org/fhir/R4/terminologies.html#required) an ein ValueSet bedeutet, dass einer der Codes aus dem angegebenen ValueSet verwendet werden **MUSS**. Für `CodeableConcept`, das mehrere Codings und ein Textelement zulässt, gilt diese Regel für *mindestens* eines der Codings; nur Text ist *nicht* gültig.

Bei Beanspruchung der Konformität zu einem Profil mit Required Bindings:

* **MÜSSEN** MII-Server mindestens einen Code aus dem gebundenen ValueSet bereitstellen (zusätzliche Codes aus anderen Systemen **KÖNNEN** bereitgestellt werden).
* **MÜSSEN** MII-Clients in der Lage sein, den Code aus dem gebundenen ValueSet zu verarbeiten.

#### Extensible Binding für codierte Elemente

Ein [Extensible Binding](http://hl7.org/fhir/R4/terminologies.html#extensible) bedeutet, dass einer der Codes aus dem angegebenen ValueSet verwendet werden **MUSS**, wenn ein passendes Konzept vorhanden ist. Wenn kein geeigneter Code im ValueSet existiert, können alternative Codes angegeben werden. Für `CodeableConcept` gilt diese Regel für *mindestens* eines der Codings. Wenn nur Text verfügbar ist und dieser keine konzeptionelle Überschneidung mit den gebundenen Codes hat, kann nur Text verwendet werden.

Bei Beanspruchung der Konformität zu einem Profil mit Extensible Bindings:

* **MÜSSEN** MII-Server Folgendes bereitstellen:
  * einen Code aus dem gebundenen ValueSet, *wenn das Konzept* im ValueSet existiert,
  * oder einen alternativen Code, *wenn das Konzept nicht* im ValueSet existiert,
  * oder Text, wenn nur Text verfügbar ist.
* **MÜSSEN** MII-Clients in der Lage sein, Codes aus dem gebundenen ValueSet, alternative Codes oder Text zu verarbeiten.

#### Mehrere Codes im Datentyp CodeableConcept

Alternative Codes können zusätzlich zu den Standardcodes aus Required- oder Extensible-ValueSets angegeben werden. Diese „zusätzlichen Codings“ können dem Standardkonzept in ihrer Bedeutung entsprechen oder enger gefasst sein.

Beispielsweise kann eine Diagnose sowohl einen ICD-10-GM-Code als auch einen SNOMED-CT-Code enthalten:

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

### Anforderungen an die FHIR RESTful Search API

Für alle unterstützten Suchinteraktionen gilt:

* Server **MÜSSEN** die HTTP-`POST`-basierte Suche unterstützen.
* Server **MÜSSEN** die `GET`-basierte Suche unterstützen.

Für die einzelnen Suchparametertypen gilt:

* **Token-Suchparameter** – [(Suche nach Token)](http://hl7.org/fhir/R4/search.html#token)
  * Der Client **MUSS** mindestens einen Code-Wert angeben und **KANN** sowohl System als auch Code angeben.
  * Der Server **MUSS** sowohl die Suche nur nach Code als auch nach System und Code unterstützen.
* **Referenz-Suchparameter** – [(Suche nach Referenz)](http://hl7.org/fhir/R4/search.html#reference)
  * Der Client **MUSS** mindestens eine ID angeben und **KANN** sowohl Typ als auch ID angeben.
  * Der Server **MUSS** sowohl die Suche nur nach ID als auch nach Typ und ID unterstützen.
* **Datums-Suchparameter** – [(Suche nach Datum)](http://hl7.org/fhir/R4/search.html#date)
  * Der Client **MUSS** Werte mit einer Genauigkeit auf den *Tag* für Elemente vom Datentyp `date` und auf die *Sekunde mit Zeitzonenversatz* für Elemente vom Datentyp `dateTime` angeben.
  * Der Server **MUSS** Werte mit einer Genauigkeit auf den *Tag* für `date` und auf die *Sekunde mit Zeitzonenversatz* für `dateTime` unterstützen.

### Modifier-Elemente

Ein FHIR-[Modifier-Element](http://hl7.org/fhir/R4/conformance-rules.html#isModifier) ist ein Element, das die Bedeutung eines Ressourcenelements verändert. Nicht alle Modifier-Elemente sind verpflichtend oder *Must Support*, und es besteht keine Anforderung, sie zu unterstützen. Für Modifier-Elemente, die verpflichtend oder *Must Support* sind, **MÜSSEN** Server und Clients in der Lage sein, sie zu verarbeiten.

FHIR-Clients müssen mit unerwarteten Modifier-Elementen in den empfangenen Daten rechnen, da diese die Bedeutung der Daten verändern und bei unsachgemäßer Handhabung zu Fehlern oder Sicherheitsrisiken führen können. Sofern ein Client nicht feststellt, dass er sie sicher verarbeiten kann, ist die Ablehnung in der Regel die einzig sichere Maßnahme, wenn unerwartete Modifier-Elemente vorhanden sind.

Beispiele für Modifier, die in MII-Profilen möglicherweise keine *Must Support* Elemente sind:

* das Element `modifierExtension`, das alle Profile haben
* `Observation.valueQuantity.comparator`
* `Patient.active`

Implementierer **SOLLEN** die Profilseiten sorgfältig prüfen, um zu verstehen, welche Elemente Modifier sind und wie sie die Interpretation der Ressource beeinflussen.

Zum Umgang mit fehlenden Daten siehe [Fehlende Daten](#fehlende-daten).

---

## Must Support (MS)

Beim Abfragen und Lesen von MII-Profilen **MUSS** *Must Support* für jedes Profildatenelement wie folgt interpretiert werden.

### Verpflichtende Elemente

Elemente einer FHIR-Ressource können in einem Profil als verpflichtend oder als [Must Support](http://hl7.org/fhir/R4/profiling.html#mustsupport) definiert werden. Verpflichtende Elemente sind Elemente mit einer Mindest-Kardinalität von 1 (min=1). Bei einem verpflichtenden Element wird erwartet, dass die Daten immer vorhanden sind. In seltenen Fällen können Daten trotz einer Mindest-Kardinalität von 1 fehlen; siehe [Fehlende Daten](#fehlende-daten).

### Must Support Elemente

Ressourcenelemente, die in einem Profil als *Must Support* (MS) gekennzeichnet sind, müssen von Systemen unterstützt werden, die Konformität zu diesem Profil beanspruchen. Das ist unabhängig von der Kardinalität: Ein Element kann eine Mindest-Kardinalität von 0 haben und trotzdem von Systemen unterstützt werden müssen.

Es wird zwischen datenanfordernden Systemen (Empfänger/Clients) und datenbereitstellenden Systemen (Sender/Server) unterschieden. Im Kontext der MII-Infrastruktur ist die FHIR-API eines Datenintegrationszentrums (DIZ) das sendende System, das Anfragen entgegennimmt.

#### Server-Erwartungen

Für *Must Support* Elemente **MUSS** der Server (Sender) in der Lage sein,

* das Element sinnvoll mit Daten zu befüllen (z. B. über ETL-Prozesse aus den Primärsystemen), sofern die Daten lokal verfügbar sind,
* das Element in einer Ressource zu speichern,
* es auf Anfrage bereitzustellen (z. B. bei einer Machbarkeitsanfrage).

#### Client-Erwartungen

Für *Must Support* Elemente **MUSS** der Client (Empfänger) in der Lage sein,

* das Element dem Benutzer anzuzeigen,
* es für Berechnungen oder andere Weiterverarbeitung zu berücksichtigen,
* Ressourceninstanzen mit *Must Support* Elementen zu verarbeiten, ohne einen Fehler zu erzeugen oder die Anwendung zum Absturz zu bringen.

#### Fehlende Must-Support-Daten

* Wenn Informationen zu einem Datenelement nicht vorhanden sind und der Grund für das Fehlen unbekannt ist, **DÜRFEN** MII-Server das Datenelement **NICHT** in die Ressourceninstanz aufnehmen, die als Teil der Suchergebnisse zurückgegeben wird.
* Beim Abfragen von MII-Servern **MÜSSEN** MII-Clients fehlende Datenelemente in Ressourceninstanzen als Daten interpretieren, die im System des MII-Servers nicht vorhanden sind.
* Wenn Informationen zu einem Datenelement fehlen und der MII-Server den genauen Grund dafür kennt, **SOLLEN** MII-Server den Grund gemäß [Fehlende Daten](#fehlende-daten) übermitteln.

### Darstellung von Must Support und verpflichtenden Elementen

Auf jeder Profilseite werden mehrere formale Ansichten des Profilinhalts als Baum angezeigt, unter den Registerkarten „Differential Table“, „Key Elements Table“ und „Snapshot Table“.

#### Ansicht „Differential Table“

Elemente, deren Kardinalität in der Spalte „Card.“ mit 1 beginnt (z. B. `1..1`), sind *verpflichtende* Elemente. *Must Support* Elemente sind in der Ansicht „Differential Table“ mit einem roten **S** markiert.

#### Must Support – primitive Elemente

Primitive Elemente sind einzelne Elemente mit einem primitiven Wert. Für *Must Support* primitive Elemente **MUSS** der Server in der Lage sein, den Wert bereitzustellen, und der Client **MUSS** in der Lage sein, den Wert zu verarbeiten.

Beispiel: `Patient.birthDate` ist als *Must Support* gekennzeichnet.

* MII-Server **MÜSSEN** in der Lage sein, einen Wert in `Patient.birthDate` bereitzustellen.
* MII-Clients **MÜSSEN** in der Lage sein, den Wert in `Patient.birthDate` zu verarbeiten.

#### Must Support – komplexe Elemente

Komplexe Elemente setzen sich aus primitiven und anderen komplexen Elementen zusammen. Für jedes komplexe Element, das als *Must Support* gekennzeichnet ist, **MUSS** der Server in der Lage sein, die als *Must Support* gekennzeichneten Unterelemente bereitzustellen. Ist kein Unterelement als *Must Support* gekennzeichnet, **MUSS** der Server mindestens einen Unterelementwert bereitstellen können. Der Client **MUSS** in der Lage sein, die als *Must Support* gekennzeichneten Unterelemente zu verarbeiten. Sind Unterelemente eines komplexen Elements als *Must Support* gekennzeichnet, ist die Erwartung an das übergeordnete Element durch die Unterstützung dieser Unterelemente erfüllt.

Beispiel: `Patient.name` ist als *Must Support* gekennzeichnet und hat die *Must Support* Unterelemente `family` und `given`.

* MII-Server **MÜSSEN** in der Lage sein, Werte in `Patient.name.family` und `Patient.name.given` bereitzustellen.
* MII-Clients **MÜSSEN** in der Lage sein, die Werte in `Patient.name.family` und `Patient.name.given` zu verarbeiten.

Ist ein Unterelement als *Must Support* gekennzeichnet, das übergeordnete Element aber nicht, besteht *keine Erwartung*, das übergeordnete Element zu unterstützen. Ist das übergeordnete Element jedoch in der Struktur vorhanden, **MÜSSEN** Server die als *Must Support* gekennzeichneten Unterelemente unterstützen.

#### Must Support – Ressourcenreferenzen

Ist ein Element vom Typ `Reference` als *Must Support* gekennzeichnet und verweist auf ein einzelnes Zielprofil, **MUSS** dieses Zielprofil unterstützt werden.

Beispiel: `Condition.subject` verweist auf das MII-Patient-Profil und ist als *Must Support* gekennzeichnet.

* MII-Server **MÜSSEN** in der Lage sein, `Condition.subject` mit einer gültigen Referenz auf eine MII-Patient-Ressource bereitzustellen.
* MII-Clients **MÜSSEN** in der Lage sein, `Condition.subject` mit einer gültigen Referenz auf eine MII-Patient-Ressource zu verarbeiten.

Verweist ein *Must Support* Referenzelement auf mehrere Zielprofile, von denen keines als *Must Support* gekennzeichnet ist, **MUSS** *mindestens ein* Zielprofil unterstützt werden.

#### Must Support – Auswahl von Datentypen

Für *Must Support* Elemente mit einer Auswahl an Datentypen (`[x]`) **MUSS** der Server die als *Must Support* gekennzeichneten Datentypen unterstützen, und der Client **MUSS** alle als *Must Support* gekennzeichneten Datentypen verarbeiten können.

Beispiel: `Observation.value[x]` hat mehrere *Must Support* Datentypen.

* MII-Server **MÜSSEN** in der Lage sein, die als *Must Support* gekennzeichneten Datentypen zu befüllen (z. B. `valueQuantity`, `valueCodeableConcept`, `valueString`).
* MII-Clients **MÜSSEN** in der Lage sein, alle als *Must Support* gekennzeichneten Datentypen zu verarbeiten.
* Systeme **KÖNNEN** weitere Datentypen unterstützen; dies ist jedoch keine Anforderung.

#### Must Support – Slices

FHIR-Profile verwenden [Slicing](http://hl7.org/fhir/R4/profiling.html#slicing), um Einschränkungen für wiederholbare Elemente zu definieren. Das Element, das den Slicing-Diskriminator definiert, kann als *Must Support* gekennzeichnet sein; jeder Slice muss aber explizit als *Must Support* gekennzeichnet werden, um seine Konformitätsanforderungen festzulegen. Für *Must Support* Slices **MUSS** der Server Daten bereitstellen können, die den explizit als *Must Support* gekennzeichneten Slices entsprechen, und der Client **MUSS** solche Daten verarbeiten können.

Beispiel: `identifier` ist ein *Must Support* Element mit Slices für verschiedene Identifikatortypen. Erforderlich sind nur die explizit als *Must Support* gekennzeichneten Slices.

* MII-Server **MÜSSEN** in der Lage sein, Identifikatoren bereitzustellen, die den *Must Support* Slices entsprechen.
* MII-Clients **MÜSSEN** in der Lage sein, Identifikatoren zu verarbeiten, die den *Must Support* Slices entsprechen.
* Systeme **KÖNNEN** weitere Slices unterstützen; dies ist jedoch nicht erforderlich.

---

## Fehlende Daten

Es gibt Situationen, in denen Informationen zu einem bestimmten Datenelement fehlen und das Quellsystem den Grund für das Fehlen nicht kennt.

Dieser Abschnitt beschreibt für MII-DIZ-Server den Umgang mit fehlenden Daten in Ressourcen der MII-Kerndatensatz-Module. Die Regeln stimmen mit der [FHIR-Kernspezifikation](https://hl7.org/fhir/R4/extensibility.html#Special-Case) überein und sind konsistent mit internationalen Best Practices, wie sie in der [International Patient Summary (IPS)](https://hl7.org/fhir/uv/ips/Empty-Sections-and-Missing-Data.html) definiert sind.

### Elemente mit Mindest-Kardinalität 0

**Regel:** Hat das Quellsystem keine Daten für ein Element mit einer Mindest-Kardinalität von 0 (einschließlich der als [Must Support](#must-support-ms) gekennzeichneten Elemente), **MUSS** das Datenelement in der Ressource weggelassen werden.

Das gilt für nicht-codierte und codierte Elemente mit min = 0 gleichermaßen.

### Verpflichtende Elemente (Mindest-Kardinalität > 0)

**Regel:** Ist das Datenelement verpflichtend (Mindest-Kardinalität > 0), **MUSS** es vorhanden sein, auch wenn das Quellsystem keine Daten hat oder den Grund für das Fehlen nicht kennt.

Wie fehlende Daten in verpflichtenden Elementen dargestellt werden, hängt davon ab, ob das Element codiert oder nicht-codiert ist.

#### Nicht-codierte Datenelemente

Für verpflichtende nicht-codierte Datenelemente (z. B. `string`, `HumanName`, `Address`) ohne Daten **MUSS** die Extension [DataAbsentReason](http://hl7.org/fhir/R4/extension-data-absent-reason.html) am Datentyp mit dem Code `unknown` verwendet werden.

**Code:** `unknown` – Ein Wert wird erwartet, ist aber nicht bekannt.

**Beispiel:** Patient-Ressource, bei der der Name des Patienten nicht verfügbar ist:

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

#### Codierte Datenelemente

Für codierte Datenelemente hängt das Vorgehen von der Bindungsstärke des Elements ab.

##### Bindungsstärke „example“, „preferred“ oder „extensible“

Für verpflichtende Elemente mit Binding `example`, `preferred` oder `extensible` (Datentypen `CodeableConcept` oder `Coding`):

1. **Hat das Quellsystem Text, aber keine codierten Daten**, **MUSS** ausschließlich das Element `text` verwendet werden.
   * Beim Datentyp `Coding` wird der Text im Element `display` angegeben.
2. **Sind weder Text noch codierte Daten vorhanden**, **MUSS**
   * der passende „unbekannt“-Code aus dem gebundenen ValueSet verwendet werden, falls vorhanden,
   * andernfalls der Code `unknown` aus dem CodeSystem [DataAbsentReason](http://hl7.org/fhir/R4/codesystem-data-absent-reason.html).

**Beispiel:** Condition-Ressource, bei der der Wert des verpflichtenden Elements `Condition.code` unbekannt ist:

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

##### Bindungsstärke „required“

Für Elemente mit Binding `required` (Datentypen `CodeableConcept`, `Coding` oder `code`):

1. Enthält das ValueSet einen passenden „unbekannt“-Code, wird dieser verwendet.
2. Enthält das ValueSet keinen passenden „unbekannt“-Code, **MUSS** ein Konzept aus dem ValueSet verwendet werden, da die Instanz sonst nicht konform ist.

### Siehe auch

* [Must Support (MS)](#must-support-ms) – Erwartungen an Server und Clients für *Must Support* Elemente
* [Anforderungsdokumentation](#anforderungsdokumentation) – Verwendung von Codes und Beanspruchung der Konformität
* [FHIR R4 Conformance Rules](http://hl7.org/fhir/R4/conformance-rules.html#missing) – Fehlende Daten in der FHIR-Kernspezifikation
