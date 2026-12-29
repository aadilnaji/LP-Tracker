# LP-Tracker

Compact, low-power LTE and GNSS vehicle tracker for motorcycles and cars, based on the Nordic nRF9151.

![LP-Tracker C-INT](gallery/tracker-c-int/scene-coin-top-dark.png)

## C-INT

Internal antennas and a rechargeable pouch cell.

| | |
|---|---|
| Modem | nRF9151, LTE-M / NB-IoT / GNSS |
| Power | 12 V vehicle input, LMR36506 buck, nPM1300 charger |
| Battery | 802050 LiPo, 1 cell |
| Other parts | LIS2DW12 motion sensor, 8 MB flash, nano SIM |
| Board | 79 x 21 mm, 4 layers |
| Case | 91.8 x 28 x 17.4 mm |

**Status:** Rev A

![Board](gallery/tracker-c-int/open.png)

![Exploded view](gallery/tracker-c-int/exploded-labelled.png)

## PCB layers

Copper layers are seen from the top.

| | |
|---|---|
| Top<br>![Top copper](gallery/tracker-c-int/layers/layer-1-top.png) | Ground<br>![Ground layer](gallery/tracker-c-int/layers/layer-2-ground.png) |
| Power and ground<br>![Power layer](gallery/tracker-c-int/layers/layer-3-power.png) | Bottom<br>![Bottom copper](gallery/tracker-c-int/layers/layer-4-bottom.png) |
| Top silkscreen<br>![Top silkscreen](gallery/tracker-c-int/layers/silkscreen-top.png) | Bottom silkscreen, seen from below<br>![Bottom silkscreen](gallery/tracker-c-int/layers/silkscreen-bottom.png) |

## Fabrication

| | |
|---|---|
| Size | 79 × 21 mm |
| Layers / thickness | 4 / 0.8 mm |
| Material | FR-4 |
| Stackup | JLC04081H-7628 |
| Copper | 1 oz outer, 0.5 oz inner |
| Finish | ENIG |
| Solder mask / silkscreen | Green / white |
| Min track / clearance | 0.15 / 0.15 mm |
| Min via | 0.45 mm pad, 0.25 mm drill, through-hole only, tented |
| Impedance control | Yes: 50 Ω on the top layer, 0.30 mm track, 0.20 mm gap, ground on layer 2 |
| Assembly | Top side only |

## Files

| Folder | Contents |
|---|---|
| [PCB](PCB/tracker-c-int/KiCad) | KiCad 10 project with its own library |
| [fab](fab/tracker-c-int) | Gerbers, BOM and placement for JLCPCB |
| [mech](mech/tracker-c-int) | Case STEP files and assembly notes |
| [gallery](gallery/tracker-c-int) | Pictures |

## License

Copyright (c) 2026 Aadil Naji

Hardware design files are licensed under CERN-OHL-P-2.0. See [LICENSE](LICENSE).
