# Conda-Umgebung: Objekterkennung

Diese Dateien stehen im Ordner `Environment` im Hauptverzeichnis des Repositorys.
Die Umgebung enthaelt die Bibliotheken fuer Bodenklassifikation, DTM-Erstellung und Registrierung, einschliesslich PDAL, Rasterio und LAZ-Unterstuetzung.

## 1. Umgebung erstellen

Voraussetzung: Miniconda oder Anaconda. Das Repository herunterladen und ein Terminal im Hauptverzeichnis oeffnen.

```powershell
conda env create -f "Environment/Objekterkennung.yml"
conda activate Objekterkennung
```

Die Installation benoetigt eine Internetverbindung. Der Umgebungsname muss `Objekterkennung` bleiben, da die Projekt-Notebooks ihn pruefen. Eine bereits vorhandene Umgebung dieses Namens wird mit `conda env create` nicht ueberschrieben.

## 2. Jupyter-Kernel registrieren

Nach der Aktivierung:

```powershell
python -m ipykernel install --user --name objekterkennung --display-name "Python (Objekterkennung)"
```

In VS Code die Erweiterungen **Python** und **Jupyter** installieren. Das Repository als Ordner oeffnen, dann im Notebook rechts oben **Kernel auswaehlen / Select Kernel** und **Python (Objekterkennung)** waehlen.

## 3. Installation pruefen

```powershell
python -c "import numpy, scipy, laspy, lazrs, rasterio, matplotlib, pandas, pyproj, psutil; print('Python-Bibliotheken OK')"
pdal --version
pdal --drivers
```

In der Treiberliste muss `filters.csf` vorhanden sein. Die Notebooks verwenden die PDAL-Kommandozeile, unter Windows `Library/bin/pdal.exe`.

## 4. Welche Datei verwenden?

- **`Objekterkennung.yml`**: kompakte Installationsdatei mit den direkt benoetigten Bibliotheken und den im Projekt verwendeten Hauptversionen. Empfohlener Einstieg.
- **`Objekterkennung-win64-snapshot.yml`**: vollstaendiger Export der vorhandenen Windows-64-Bit-Umgebung, einschliesslich indirekter Pakete. Build-Strings und der lokale Installationspfad wurden entfernt. Diese Datei ist groesser und plattformspezifisch.

Alternativ kann die vollstaendige Umgebung erstellt werden mit:

```powershell
conda env create -f "Environment/Objekterkennung-win64-snapshot.yml"
```

Nur eine der beiden Installationsvarianten ausfuehren. Beide verwenden denselben Umgebungsnamen. Die vollstaendige Variante enthaelt auch Pakete, die fuer 05 und 06 nicht direkt erforderlich sind.

## 5. Daten und Projektpfade

Die Installation erstellt nur die Softwareumgebung. Sie laedt keine Punktwolken oder Verarbeitungsergebnisse herunter. Eingabedaten und Ergebnisse der vorangehenden Schritte muessen separat vorhanden sein.

Die hochgeladenen Notebooks enthalten die Pfadlogik des lokalen Projekts. Bei einer abweichenden Ordnerstruktur insbesondere `NOTEBOOK_PATH`, die Ausgabeordner und die Eingabesuche `find_inputs` anpassen. Eine passende Umgebung allein korrigiert diese Pfade nicht.

Die verwendeten Versionen stammen aus einer funktionierenden Windows-64-Bit-Umgebung. Eine vollstaendige Neuinstallation auf einem zweiten Rechner wurde noch nicht getestet. Fuer Linux oder macOS muessen insbesondere Windows-spezifische Paketnamen und der PDAL-Programmpfad angepasst werden. In den YAML-Dateien ist kein persoenlicher `prefix` enthalten.
