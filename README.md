[![Shipping files](https://github.com/neuefische/ds-visualisation-group-work/actions/workflows/workflow-03.yml/badge.svg?branch=main&event=workflow_dispatch)](https://github.com/neuefische/ds-visualisation-group-work/actions/workflows/workflow-03.yml)
# Visualisierungs-Gruppenarbeit

In diesem Repo findest du die Aufgabe und die Daten für unsere Visualisierungs-Gruppenarbeit. Schau dir diese [Datei](2-visualisation-task.md) für eine detaillierte Beschreibung der Aufgabe an.

## Virtuelle Umgebung

In diesem Repo findest du eine [requirements.txt](requirements.txt) Datei. Sie enthält alle Bibliotheken, die du für diese Übung benötigst.

### Einrichten der Umgebung
Plotly in Jupyter Lab erfordert Node.js. Überprüfe dies mit folgendem Befehl:

```sh
node -v
```

Falls du es noch nicht installiert hast, beginne bei `Schritt 1`. Andernfalls fahre mit `Schritt 2` fort.

### **`macOS`** – Gib die folgenden Befehle ein:

`Schritt 1:` Aktualisiere Homebrew und installiere Node mit diesen Befehlen:
```sh
brew update
brew install node
```

`Schritt 2:` Installiere die virtuelle Umgebung und die benötigten Pakete mit diesen Befehlen:

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### **`WindowsOS`** – Gib die folgenden Befehle ein:

`Schritt 1:` Aktualisiere Chocolatey und installiere Node mit diesen Befehlen:
```sh
choco upgrade chocolatey
choco install nodejs
```

`Schritt 2:` Installiere die virtuelle Umgebung und die benötigten Pakete mit diesen Befehlen.

Für die `PowerShell` CLI:

```powershell
pyenv local 3.11.3
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install -r requirements.txt
```

Für die `Git-Bash` CLI:
```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/Scripts/activate
pip install --upgrade pip
pip install -r requirements.txt
```

**`Hinweis:`**
Falls ein Fehler beim Ausführen von `pip install --upgrade pip` auftritt, versuche es mit dem folgenden Befehl:
```bash
python.exe -m pip install --upgrade pip
```