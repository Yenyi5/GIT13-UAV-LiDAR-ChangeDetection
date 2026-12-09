# Registrierte Punktwolken

Dieser Ordner enthält die Ergebnisse der Punktwolkenregistrierung aus Schritt 06. Die Klassifikation aus Schritt 05 und die weiteren Punktattribute bleiben erhalten.

## Dateien

| Datei | Beschreibung |
|---|---|
| `06_06_2025_registriert_zur_Pruefung.laz` | Vollständige Punktwolke von 2025, auf die Referenz von 2022 registriert. |
| `06_07_2022_Referenz_zur_Pruefung.laz` | Vollständige Referenzpunktwolke von 2022. Ihre Koordinaten bleiben unverändert. |

## Bearbeitungsstand

Die Bezeichnung **zur_Pruefung** bedeutet, dass die Ergebnisse noch geprüft werden müssen. Die zeitliche Stabilität der ausgewählten Bodenflächen wurde noch nicht vollständig bestätigt. Die Dateien sind deshalb noch keine endgültig freigegebenen Ergebnisse.

Die Registrierung ist numerisch konvergiert. Die Punkt-zu-Ebene-RMSE der drei räumlich getrennten Kontrollflächen beträgt etwa **8,85 cm**, **7,55 cm** und **7,11 cm**. Diese Werte beschreiben die relative Übereinstimmung der beiden Datensätze, nicht ihre absolute Lagegenauigkeit.

## Koordinaten und Klassifikation

- Horizontales Koordinatenreferenzsystem: **EPSG:25833**.
- Punkte mit **Classification = 2** sind als Boden klassifiziert und können für die DTM-Erstellung ausgewählt werden.
- Für 2022 wurde CSF verwendet. Für 2025 wurden die vorhandenen Klassifikationswerte übernommen.
- Die Registrierung verändert die Koordinaten von 2025, aber nicht die Klassifikationswerte. Mögliche Klassifikationsfehler werden dadurch nicht behoben.

## Download mit Git LFS

Die LAZ-Dateien werden mit Git LFS gespeichert. Nach der Installation von Git LFS:

```powershell
git lfs install
git clone https://github.com/Yenyi5/GIT13-UAV-LiDAR-ChangeDetection.git
cd GIT13-UAV-LiDAR-ChangeDetection
git lfs pull
```

Bei einem bereits vorhandenen Klon:

```powershell
git pull
git lfs pull
```

Zum Prüfen in CloudCompare beide Dateien mit derselben globalen Verschiebung und demselben Maßstab laden. Für den Vergleich der Bodenflächen die Klasse 2 auswählen und identische Schnittbereiche verwenden.
