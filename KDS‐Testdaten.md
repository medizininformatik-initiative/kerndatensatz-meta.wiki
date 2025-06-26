Damit die technische Infrastruktur der Medizininformatik-Initiative zuverlässig entwickelt und getestet werden kann, ist es essenziell, dass die Kerndatensatzmodule geeignete Testdaten (Instanzen) bereitstellen. Folgende Anforderungen werden an die Testdaten gestellt:
* Für jedes veröffentlichte Profil MUSS mindestens eine zu dem Profil konforme Instanz in den Testdaten vorliegen.
* Jedes in einem Profil mit _Must Support_ (MS) gekennzeichnete Element MUSS mindestens in einer Instanz korrekt befüllt vorhanden sein.
* Die referenzielle Integrität der bereitgestellten Instanzen MUSS sichergestellt sein. Das bedeutet, Referenzen MÜSSEN auflösen und die Zielressource einer Referenz MUSS in den Testdaten vorhanden sein.
* Die Testdaten werden als eine Bundle-Ressource pro Patient veröffentlicht. Instanzen KÖNNEN in ein bestehendes Bundle hinzugefügt werden. Alternativ KANN ein Modul ein eigenes vollständiges Bundle bereitstellen.
* Die Bereitstellung von Testdaten erfolgt über das GitHub-Repository https://github.com/medizininformatik-initiative/mii-testdata unter dem Pfad _kds-testdata_.
* Testdaten KÖNNEN mittels FHIR Shorthand (FSH) erstellt werden in _kds-testdata/input/fsh_, oder OPTIONAL als FHIR-JSON in _kds-testdata/input/predefined-resources_ hinterlegt werden, oder OPTIONAL im GitHub Repository des KDS-Moduls vorliegen (als ein Bundle pro Patient wie zuvor beschrieben).
