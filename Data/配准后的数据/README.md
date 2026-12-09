# 配准后的数据 / Registrierte Punktwolken

这两份LAZ来自06配准流程，保留05的分类标签和其他点属性。

| 文件 | 说明 |
|---|---|
| `06_06_2025_registered_pending_review.laz` | 已变换到2022参考坐标的完整2025点云 |
| `06_07_2022_reference_pending_review.laz` | 坐标保持不变的2022参考点云 |

- 水平坐标参考系：EPSG:25833。
- `Classification = 2` 为地面点，可用于后续DTM建模。
- `pending_review` 表示区域跨期稳定性尚未全部确认；这些文件不是已完成科学验收的最终成果。
- 配准已收敛，三个独立检查区点到平面RMSE约为8.85、7.55和7.11厘米。这些指标表示相对一致性，不是外部绝对定位精度。

Die 2025-Punktwolke ist auf die unveraenderte Referenz von 2022 registriert. Die Bodenklassen aus Schritt05 bleiben erhalten. Die zeitliche Stabilitaet der ausgewaehlten Flaechen ist noch nicht vollstaendig bestaetigt; daher bleiben beide Dateien als `pending_review` gekennzeichnet.

## Download mit Git LFS

Die neuen LAZ-Dateien werden mit Git LFS gespeichert. Nach Installation von Git LFS:

```powershell
git lfs install
git clone https://github.com/Yenyi5/GIT13-UAV-LiDAR-ChangeDetection.git
cd GIT13-UAV-LiDAR-ChangeDetection
git lfs pull
```

Bei einem bereits vorhandenen Klon genuegen `git pull` und `git lfs pull`. Die Ausgabe von `git lfs ls-files` zeigt die LFS-Dateien. Kein lokaler Installationspfad ist fuer diese Daten erforderlich.
