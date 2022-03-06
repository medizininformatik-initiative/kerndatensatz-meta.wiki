Die nachfolgenden Schritte sollten eingehalten werden um ein neues Release des Kerndatensatzmoduls 'Person' zu veröffentlichen:

## Release Branch erstellen

[] Es muss sichergestellt werden, dass der lokale develop Branch die letzten Änderungen enthält und keine ausstehenden Änderungen existieren.

[] Ein Release Branch sollte erstellt werden. Namenskonvention: release/vX.X.X
   - [] Falls das Update inhaltliche Änderungen (d.h. Änderungen die auch Auswirkungen auf das ArtDecor Model haben) an den FHIR Profilen enthält ist die Minor Version der Versionsnummer zu erhöhen
   - [] Falls das Update rein technische Korrekturen an den FHIR Profilen enthält ist die Patch Version der Versionsnummer zu erhöhen

## Dependency Checks

[] Im jeweiligen Modul auf Simplifier ist zu überprüfen ob alle Dependencies in der aktuellen Version vorliegen. Es ist zu beachten, dass nicht alle Dependencies alte Versionen auf "deprecated" setzen. Die Dependencies sollten manuell nochmals überprüft werden.

[] Die Dependencies und die Versionsnummer sind manuell in GitHub im Release Branch in package.json anzupassen

## Validation Checks

[] Nach dem Veröffentlichen des Release Branches ist ein Pull Request gegen den aktuellen Master Branch des Moduls in GitHub zu erstellen.

[] Alle Validation Checks müssen erfolgreich durchlaufen werden

[] Ein Review des Pull Requests für den Release Branch muss durch min. eine zweite Person bestätigt werden

[] Merge Release Branch in den Master Branch

[] Es ist sicherzustellen, dass alle Änderungen in Simplifier synchronisiert wurden. Andernfalls ist ein Re-Import in Simplifier anzustoßen.

[] Der letzte Commit des Release Branches ist mit einem Release Tag "vX.X.X" zu versehen, sodass das Release auf GitHub als Release geführt wird

## Simplifier Package Management

[] Zunächst sollte ein Alpha Package für das neue Release erstellt werden. Hierzu ist in Simplifier beim Erstellen des Packages "-alpha" an die Versionsnummer anzuhängen.

[] Nach dem Veröffentlichen des Alpha Packages ist im Tab "Files" im entsprechenden Package sicherzustellen, dass alle Conformance Ressourcen die gleiche Versionsnummer enthalten.

[] Es muss überprüft werden, dass im CapabilityStatement des Moduls die versionierten Canonicals entsprechend des neuen Releases angepasst wurden.

[] Anschließend ist das finale Package auf Simplifier zu veröffentlichen. Entsprechende Release Notes sind zugeben.

## Veröffentlichung des Moduls TMF

[] Eine Mitteilung über das Update ist im FHIR Chat im Stream der Medizininformatik Initiative zu veröffentlichen

[] Der ImplementationGuide muss in einer neuen Version exportiert werden:
  - [] Falls das Update inhaltliche Änderungen (d.h. Änderungen die auch Auswirkungen auf das ArtDecor Model haben) an den FHIR Profilen enthält ist die Versionsnummer im ImplementationGuide Editor von Simplifier unter den IG Settings anzupassen.
  - [] Der Hinweis auf der Hauptseite des ImplementationGuides, dass es sich um eine Arbeitsversion handelt ist für das Release kurzfristig zu entfernen
  - [] Das Datum der Veröffentlichung ist im ImplementationGuide anzupassen
  - [] Export des ImplementationGuides als statisches HTML

[] Der ImplementationGuide ist auf dem SharePoint der TMF als .zip unter den Kerndatensatz-Modulen abzulegen

[] Benachrichtigung der TMF, dass eine neue Version des ImplementationGuides vorliegt

[] Der Hinweis, dass es sich bei dem ImplementationGuide um eine Arbeitsversion ist wiederherzustellen 