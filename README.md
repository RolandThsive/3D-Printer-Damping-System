<div align="center">

# The Damping System
### *A spring-centred sliding damper that stops a fast 3D printer from shaking the desk*

<img src="Pictures/Showcasing/00_Header.png" alt="The Damping System" width="720"/>

[![Blog](https://img.shields.io/badge/Build%20Guide-ro--h--bots-FF5722?style=for-the-badge&logo=blogger&logoColor=white)](https://ro-h-bots.blogspot.com/2025/09/The-damping-system.html)
[![YouTube](https://img.shields.io/badge/See%20it%20run-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/shorts/fBm8evngpzk)
[![Onshape](https://img.shields.io/badge/Open%20in-Onshape-0A6EB4?style=for-the-badge&logo=onshape&logoColor=white)](https://cad.onshape.com/documents/700d2a31fecfbe2a0f900af6/w/10f90df25f87ca336aef549f/e/b27f179d6ed2135b84684cb6?renderMode=0&uiState=6b27c167ffe9cc8ee20004b1)

[![Instagram](https://img.shields.io/badge/@ro__h__bots-Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/ro_h_bots)
[![MakerWorld](https://img.shields.io/badge/Download%20on-MakerWorld-00AE42?style=for-the-badge&logo=bambulab&logoColor=white)](https://makerworld.com/en/models/3865549-3d-printer-damping-system)

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg?style=flat-square)](http://creativecommons.org/licenses/by-nc-sa/4.0/)

</div>

> [!WARNING]
> **Recalibrate immediately.** As soon as the printer is on the platform, run a full calibration from your printer's maintenance guide before you print anything.

---

## Overview

I got an expensive desk and a fancy 3D printer, and the two did not get along. Every time the printer threw its axes around, the desk wobbled with it.

The fix is a passive, spring-centred sliding damper. Three of them sit in a triangle between two slabs of **12 mm Saint-Gobain glass**, and the printer stands on the top slab. Each damper uses a **51108 thrust bearing** as a near-frictionless sliding stage. Four **304 stainless springs** pull it back to centre, and two **TPU** layers soak up what is left.

They have been in daily use for **14 months** under my A1 mini, on the desk where I work and right beside the bed I sometimes sleep in. The printer is dead silent and the desk doesn't wobble at all. Sometimes I have to get up and check whether it is still printing. Everything is properly engineered, and over-engineered on purpose where it matters, so the dampers last through years of abuse. They are built for the A1 mini, and I'm happy to test them on other printers on request.

The idea came from the glass itself: when the slabs arrived they kept slipping on each other, so I put the slidy thing between the slidy things.

---

## Features

- **Thrust bearing as a sliding stage.** A 51108 with the "wrong" faces against the balls slips sideways very easily, and that is exactly what this design uses.
- **Spring-centred.** Four stainless extension springs return the top plate to centre. The hooks sit between M3 washers, so they don't rattle.
- **Two stages of TPU damping.** A flexure-style inner damper sits in the bearing bore, and a textured squish layer grips the glass.
- **Glass for mass.** The two 12 mm glass slabs look beautiful, and their weight adds damping for both sound and mechanical vibration.
- **Each material does its own job.** PLA for a stiff base, PETG for a top plate that won't creep, and TPU for spring and grip.
- **Fits the A1 mini.** The largest part is 170 mm across.

---

## Gallery

<div align="center">

| The real thing |  |  |
| :---: | :---: | :---: |
| <img src="Pictures/Real%20Pictures%20of%20The%20Damping%20System/IMG_20250911_2234519083.jpg" width="260"/> | <img src="Pictures/Real%20Pictures%20of%20The%20Damping%20System/IMG_20250911_2248214082.jpg" width="260"/> | <img src="Pictures/Real%20Pictures%20of%20The%20Damping%20System/IMG_20250911_2248358422.jpg" width="260"/> |

| Damper | Exploded View | Full System |
| :---: | :---: | :---: |
| <img src="Pictures/Showcasing/05_Damper.png" width="260"/> | <img src="Pictures/Showcasing/03_Exploded_View.png" width="260"/> | <img src="Pictures/Showcasing/02_Full_System.png" width="260"/> |

| Bearing & Springs | Top View | Printed Parts |
| :---: | :---: | :---: |
| <img src="Pictures/Showcasing/04_Bearing_And_Springs.png" width="260"/> | <img src="Pictures/Showcasing/06_Top_View.png" width="260"/> | <img src="Pictures/Showcasing/07_Printed_Parts.png" width="260"/> |

*Want to spin these around? The blog post has interactive 3D viewers for each of them.*

</div>

---

## Instructions

For the full story, interactive 3D models and the video, head to the official blog post:
[The Damping System](https://ro-h-bots.blogspot.com/2025/09/The-damping-system.html)

Print settings are below, followed by the step-by-step assembly.

> [!NOTE]
> This is not for someone who just bought their printer. Slow the outer walls (for example to 50 mm/s) on prints where surface finish matters.

---

## Printing

The Bambu Studio project in `CAD/Printables/Bambu 3MF files/` is set up for the **A1 mini** with four plates, one material each. Print it **three times** for the full system.

| Plate | Part | Material |
| :---: | :--- | :--- |
| 1 | Base | PLA |
| 2 | Top Plate | PETG |
| 3 | Inner Damper | TPU 95A |
| 4 | Squish Layer | TPU 95A |

All plates use 0.20 mm layers, 3 walls and **100% infill**. No supports are needed. Every part is already oriented flat on the bed.

---

## Bill of Materials (BOM)

Per damper. Multiply by **three** for the full system.

| Quantity | Item Description |
| :---: | :--- |
| **1x** | 51108 thrust bearing *(40 × 60 × 13 mm, carbon steel)* |
| **4x** | Extension spring, 304 stainless *(~0.7 mm wire, ~8.7 mm OD, ~53 mm hook to hook)* |
| **4x** | M3 × 20 mm Allen bolts |
| **8x** | M3 washers *(two per spring post)* |
| **2x** | M2 × 10 mm Allen bolts |
| **4x** | M2 × 8 mm Allen bolts |
| **—** | Bearing grease |
| **1x** | Set of 3D printed parts *(Found in the `CAD/Printables` folder)* |

**For the full system you also need** two slabs of 12 mm glass: **400 × 530 mm** for the bottom and **310 × 460 mm** for the top. Both are in `CAD/Step Files/Glass Plates/`.

---

## Assembly

1. **Spring posts.** Push an M3 × 20 bolt up through each of the four arms of the base. On each bolt, stack an M3 washer, the outer hook of a spring, then a second washer.
2. **Bearing washers.** Press one washer of the 51108 bearing into the pocket in the centre of the base, and the other into the pocket on the underside of the PETG top plate.
3. **Inner damper.** Place the TPU inner damper in the centre of the base, inside the washer's bore, and fix it from underneath with the two M2 × 10 bolts.
4. **Balls.** Grease the ball cage well and lay it on the base washer. Try the washers both ways round and keep the arrangement that slides most freely.
5. **Top plate.** Fit the four M2 × 8 bolts in the rim of the top plate, and hook the inner end of each spring onto its bolt. Lower the top plate onto the bearing. It should sit centred, with the same pull in all four directions.
6. **Squish layer.** Press the TPU squish layer over the top plate, textured face up.
7. **The system.** Lay the bottom glass slab on the desk. Place three dampers on it in a triangle, with two along one long edge and one centred on the opposite side (positions are in `CAD/Step Files/Full System With Glass/`). Lower the top slab onto the squish layers and set the printer on top.

Push the top slab sideways by hand. It should move smoothly and return to centre without clicking or rattling. Then **recalibrate the printer** before printing anything.

<img src="Pictures/Showcasing/03_Exploded_View.png" alt="Exploded view" width="100%"/>

---

## Repository Structure

```
3D-Printer-Damping-System/
├── CAD/
│   ├── Printables/                       # STL + STEP files to print
│   │   └── Bambu 3MF files/              # A1 mini project, 4 plates
│   ├── Step Files/
│   │   ├── Damper Assembly Step File/    # One damper, full assembly
│   │   ├── Damper Unique Step Files/     # Every part, printed and hardware
│   │   ├── Full System With Glass/       # 3 dampers between both glass slabs
│   │   └── Glass Plates/                 # 400×530×12 and 310×460×12
│   ├── Blender Project/
│   │   └── Full Assembly/                # Render scene
│   └── GLTF Model/                       # Web-ready 3D models + model-viewer pages
│       ├── Damper Assembly/
│       ├── Damper Exploded/
│       └── Full System/
├── Pictures/
│   ├── Real Pictures of The Damping System/
│   └── Showcasing/                       # Header, cover, renders and alt_ renders
├── LICENSE
└── README.md
```

---

## Connect With Me
* **Blog:** [ro-h-bots.blogspot.com](https://ro-h-bots.blogspot.com/)
* **Insta:** [@ro_h_bots](https://www.instagram.com/ro_h_bots)
* **MakerWorld:** [@RolandThsive](https://makerworld.com/@RolandThsive)
* **Contact:** [rolandthsive@yahoo.com](mailto:rolandthsive@yahoo.com)

---

## License

[![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

This work is licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg

<div align="center">

Made with love by **RolandThsive ([@RolandThsive](https://github.com/RolandThsive))**

</div>
