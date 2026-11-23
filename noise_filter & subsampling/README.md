# G13 – UAV LiDAR Change Detection

## 1. Beschreibung der Jupyter Notebooks

**01_metadata.ipynb — Metadatenanalyse der Punktwolken**

Liest und vergleicht die grundlegenden Informationen der LAS/LAZ-Punktwolken von 2022 und 2025, darunter Punktanzahl, Koordinatenreferenzsystem (CRS), räumliche Ausdehnung, Punktklassifikation und Rücklaufinformationen.

**02_density_overlap.ipynb — Punktdichte- und Überlappungsanalyse**

Analysiert auf Grundlage eines einheitlichen zweidimensionalen Rasters die räumliche Abdeckung, die Verteilung der Punktdichte und den Überlappungsbereich beider Datensätze. Dadurch werden Unterschiede in der Abdeckung und Punktdichte sichtbar.

**03_noise_filter.ipynb — Rauschentfernung**

Verwendet die statistische Ausreißererkennung (Statistical Outlier Removal, SOR) von PDAL, um potenzielle Rauschpunkte zu identifizieren. Eine zusätzliche lokale Überprüfung soll verhindern, dass echte Punkte in Bereichen geringer Punktdichte fälschlicherweise entfernt werden.

Es werden sowohl eine bereinigte Punktwolke als auch eine Punktwolke mit allen ursprünglichen Punkten ausgegeben, in der die erkannten Rauschpunkte als Klasse 7 markiert sind.

**04_subsampling.ipynb — Downsampling der Punktwolken**

Verwendet ein voxelbasiertes Downsampling (Voxel Grid). Für jedes Voxel wird der ursprüngliche Punkt ausgewählt, der dem Voxelzentrum am nächsten liegt.

Mit einer Voxelgröße von 0,2 m und einer gemeinsamen Rasterdefinition wird die Punktanzahl reduziert, um Daten für die anschließende Co-Registrierung bereitzustellen.

## 2. Datendownload

Da die LAZ-Punktwolkendateien sehr groß sind, werden die verarbeiteten Daten über TU Dresden Datashare bereitgestellt und nicht direkt im GitHub-Repository gespeichert.

**[TU Dresden Datashare: Verarbeitete LiDAR-Daten herunterladen](https://datashare.tu-dresden.de/s/jD79oAYy2S3mJF7)**

### Rauschentfernung (Noise Filtering)

| Dateiname | Beschreibung |
|---|---|
| `noise_filtered_cleaned_2022.laz` | Bereinigte Punktwolke von 2022; die erkannten Rauschpunkte wurden entfernt. |
| `noise_filtered_marked_2022.laz` | Punktwolke von 2022 mit allen Punkten; erkannte Rauschpunkte sind als Klasse 7 markiert. |
| `noise_filtered_cleaned_2025.laz` | Bereinigte Punktwolke von 2025; die erkannten Rauschpunkte wurden entfernt. |
| `noise_filtered_marked_2025.laz` | Punktwolke von 2025 mit allen Punkten; erkannte Rauschpunkte sind als Klasse 7 markiert. |

### Downsampling (Subsampling)

| Dateiname | Beschreibung |
|---|---|
| `subsampled_2022.laz` | Punktwolke von 2022 nach Rauschentfernung und Downsampling. |
| `subsampled_2025.laz` | Punktwolke von 2025 nach Rauschentfernung und Downsampling. |

**Hinweis:** Die `cleaned`-Dateien enthalten keine als Rauschen identifizierten Punkte mehr. Die `marked`-Dateien enthalten weiterhin alle Punkte; erkannte Rauschpunkte sind mit Classification 7 gekennzeichnet. Sie dienen ausschließlich der Analyse der Rauscherkennung. Die Downsampling-Dateien wurden aus den jeweiligen `cleaned`-Dateien erzeugt und können für die nachfolgenden Verarbeitungsschritte verwendet werden.
