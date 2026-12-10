# Digitale Geländemodelle nach der Registrierung

Diese beiden GeoTIFF-Dateien wurden mit `07_DTM.ipynb` aus den registrierten LAZ-Punktwolken erstellt. Verwendet wurden ausschließlich Punkte mit **Classification = 2**. Die beiden Jahre wurden getrennt modelliert, nicht zu einem gemeinsamen Geländemodell zusammengeführt.

| Datei | Datengrundlage | Gültige Rasterabdeckung |
|---|---|---:|
| `DTM_2022_zur_Pruefung.tif` | Unveränderte Referenzpunktwolke von 2022 | 100 % |
| `DTM_2025_zur_Pruefung.tif` | Auf 2022 registrierte Punktwolke von 2025 | 76 % |

## Einheitliches Raster

- Horizontales Koordinatenreferenzsystem: **EPSG:25833**.
- Rastergrenzen: **X 448755 bis 448795 m**, **Y 5638645 bis 5638685 m**.
- Zellgröße: **0,5 × 0,5 m**; Rastergröße: **80 × 80 Zellen**.
- NoData: **−9999**. Datenlücken sind keine Nullhöhen und dürfen nicht als Gelände interpretiert werden.
- Ein Höhenband pro Datei, gespeichert als Float32 mit Georeferenzierung.

## Methode

Je ausreichend besetzter Rasterzelle wird der Median der Bodenhöhen als Stützpunkt verwendet. Es müssen mindestens drei Bodenpunkte vorliegen. Die lineare TIN-Interpolation wird auf maximal 1 m Abstand zum nächsten Stützpunkt und maximal 2 m Dreieckskantenlänge begrenzt. Außerhalb zuverlässiger Stützung bleiben NoData-Lücken erhalten.

Beide Jahre verwenden dieselben Grenzen, Zellzentren, Parameter und NoData-Werte. Die vollständigen LAZ bleiben unverändert; Punkte außerhalb des festen DTM-Rasters werden nur bei der Rasterberechnung ausgeschlossen.

## Prüfstatus

**zur_Pruefung** bedeutet: noch nicht endgültig fachlich freigegeben. Die numerische Registrierung hat die Prüfungen bestanden, aber die zeitliche Stabilität der verwendeten Bodenflächen ist noch nicht vollständig bestätigt. Gleiche horizontale Koordinatenreferenzsysteme belegen außerdem keinen unabhängig geprüften Höhenbezug.

Die Rasterabdeckung beschreibt die Datenstützung, nicht die Höhengenauigkeit. Die Registrierung behebt keine Fehler der Bodenklassifikation. Eine Differenz beider DTM darf daher nicht ohne weitere Prüfung als tatsächliche Geländeänderung interpretiert werden. Für gemeinsame Auswertungen nur Zellen verwenden, die in beiden DTM gültig sind.

## Öffnen

Die GeoTIFFs können beispielsweise in QGIS als Raster geladen werden. Die Dateien sind klein und werden direkt in Git gespeichert; für diese beiden TIFFs ist kein Git LFS erforderlich.

Der Quellcode liegt unter [`2.Classification & Registration/07_DTM.ipynb`](../../2.Classification%20%26%20Registration/07_DTM.ipynb). Er enthält die lokale Projektpfadlogik; bei einer anderen Ordnerstruktur sind die Notebook- und Eingabepfade entsprechend anzupassen.
