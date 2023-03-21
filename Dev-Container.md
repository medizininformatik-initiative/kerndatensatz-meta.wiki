Für die Profilierung kann in VS Code ein bereitgestellter Dev Container genutzt werden. Hierfür wird folgendes benötigt:
* Docker
* VS Code
  * Erweiterung Dev Containers (`ms-vscode-remote.remote-containers`)

Es können die bereitgestellten Docker Images verwendet werden
```
ghcr.io/cybernop/vscode-ig-publisher:sushi-<version>-<alpine|ubuntu>
```

Durch `<version>` kann entschieden werden welche sushi Version verwendet werden soll, z.B. `2.9.0` oder `3.0.0-beta.2`. Des Weiteren gibt es die Möglichkeit zwischen der `alpine` und `ubuntu` Variante zu wählen, wobei das `alpine` Image meistens kleiner ist.

Innerhalb eines Projekts kann ein Image beispielsweise wie folgt genutzt werden, indem ein Order `.devcontainer` angelegt wird und die Dateien `devcontainer.json` und optional die Datei `Dockerfile` angelegt wird.

Die einfachste Variante wäre hier
```yaml
{
    "name": "Sushi + IG Pub",
    "image": "ghcr.io/cybernop/vscode-ig-publisher:sushi-3.0.0-beta.2-alpine",
    "mounts": [
        "source=${localEnv:HOME}${localEnv:USERPROFILE}/.fhir,target=/home/vscode/.fhir,type=bind"
    ]
}
```

Das Image enthält sowohl die angegebene Version von sushi als auch alle Abhängigkeiten, um den IG Publisher zu verwenden. sushi kann direkt aus den FSH Projekt Ordner ausgeführt werden. Um den IG Publisher verwenden zu können, kann man entweder die Scripte verwenden, die beim Initialisieren des  Sushi Projekts angelegt wurden oder sie über das mitgelieferte Script unter `/workspace/_updatePublisher.sh` herunterladen lassen.