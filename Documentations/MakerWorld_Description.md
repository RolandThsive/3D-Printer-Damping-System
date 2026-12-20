# The Damping System – Printer Desk Damper

> ⚠️ **Warning: recalibrate straight away.** As soon as the printer is on the platform, run a full calibration from your printer's maintenance guide before you print anything.

A passive damper that stops a desk from shaking when a 3D printer moves fast. It sits between two glass slabs, and the printer stands on the top slab. Each damper uses a 51108 thrust bearing as a near-frictionless sliding stage. Four stainless springs pull it back to centre, and two TPU layers soak up what is left.

Three dampers sit in a triangle between the slabs. The 3MF holds one damper set, so print it three times.

---

## Proven in use

These dampers have been in daily use for **14 months**. My A1 mini sits on the desk where I work, right beside the bed I sometimes sleep in. On the dampers the printer is dead silent and the desk doesn't wobble at all. Sometimes I have to get up and check whether it is still printing.

The design is properly engineered, and over-engineered on purpose where it matters, so the dampers last through years of abuse.

They are built and tested for the A1 mini. I'm happy to test them on other printers on request.

---

This is not a beginner build. It works well, but only if your printer is already tuned and you know which settings to change on each print (see *Printing on top of the damper* below).

---

## How it works

- **Sliding stage.** A 51108 thrust bearing is clamped between a stiff PLA base and a PETG top plate. When the printer's toolhead jerks, the top slab can slide a little instead of shoving the desk.
- **Centring.** Four 304 stainless extension springs pull the top plate back to centre. Each spring hook is held between two M3 washers, so the springs don't rattle when they move.
- **Damping.** A TPU inner damper sits inside the bearing bore, and a textured TPU squish layer caps the top plate and grips the glass. Together they absorb the small, high-frequency movement.

- **Mass.** The two 12 mm glass slabs look beautiful, and their weight adds damping for both sound and mechanical vibration.

Each material does the job it is best at: PLA for a stiff base, PETG for a top plate that won't creep under load, and TPU where you want spring and grip.

---

## What's included

| File | Material | Qty per damper | Size (mm) |
|---|---|---|---|
| 01_Base_PLA | PLA (white) | 1 | 170 × 170 × 17 |
| 02_Top_Plate_PETG | PETG (white) | 1 | 73 × 73 × 10 |
| 03_Inner_Damper_TPU | TPU 95A (black) | 1 | 42.7 × 42.7 × 5.3 |
| 04_Squish_Layer_TPU | TPU 95A (black) | 1 | 73 × 73 × 9 |

The files come as STL and STEP. The hardware, the full damper assembly and the two glass slabs are included as STEP files for reference.

---

## Print settings

The 3MF is set up for the **Bambu Lab A1 mini** (0.4 mm nozzle, 0.20 mm Standard, Textured PEI plate). It has four plates, one material each, so you only swap the spool between plates.

| Plate | Part | Filament | Walls | Infill | Notes |
|---|---|---|---|---|---|
| 1 | Base | Bambu PLA Basic, white | 4 | 25% | Outer walls at 50 mm/s |
| 2 | Squish Layer | Bambu TPU 95A HF, black | 3 | 20% gyroid | Textured face down |
| 3 | Inner Damper | Bambu TPU 95A HF, black | 3 | 20% gyroid | |
| 4 | Top Plate | Bambu PETG HF, white | 4 | 40% | Outer walls at 50 mm/s |

- No supports are needed. Every part is already oriented flat on the bed.
- The base is 170 mm across, so it fits the A1 mini's 180 mm bed with little to spare. Check that your bed is clean right to the edges.
- Print each plate **three times** for the full three-damper system.
- Any printer with a 175 × 175 mm bed or larger will work. Use the STLs and the same settings.

---

## Hardware (per damper)

| Qty | Part | Notes |
|---|---|---|
| 1 | 51108 thrust bearing | 40 × 60 × 13 mm, carbon steel |
| 4 | Extension spring, 304 stainless | ~0.7 mm wire, ~8.7 mm OD, ~53 mm hook to hook |
| 4 | M3 × 20 bolt | ISO, spring posts |
| 8 | M3 washer | Two per post, with the spring hook between them |
| 2 | M2 × 10 bolt | Holds the inner damper to the base |
| 4 | M2 × 8 bolt | Spring anchors on the top plate |
| — | Bearing grease | Any general-purpose grease |

**For the full system:** multiply the list by three, and add two pieces of 12 mm toughened glass: 400 × 530 mm for the bottom slab and 310 × 460 mm for the top. Any glass works as long as it is flat and thick enough not to flex under your printer.

---

## Assembly

1. **Spring posts.** Push an M3 × 20 bolt up through each of the four arms of the base. On each bolt, stack an M3 washer, the outer hook of a spring, then a second washer.
2. **Bearing washers.** Press one washer of the 51108 bearing into the pocket in the centre of the base, and the other into the pocket on the underside of the PETG top plate.
3. **Inner damper.** Place the TPU inner damper in the centre of the base, inside the washer's bore, and fix it from underneath with the two M2 × 10 bolts.
4. **Balls.** Grease the ball cage well and lay it on the base washer. Orientation matters: try the washers both ways round and keep the arrangement that slides most freely. With the wrong faces against the balls, a thrust bearing slips sideways very easily, and that is exactly what this design uses.
5. **Top plate.** Fit the four M2 × 8 bolts in the rim of the top plate, and hook the inner end of each spring onto its bolt. Lower the top plate onto the bearing. It should sit centred, with the same pull in all four directions.
6. **Squish layer.** Press the TPU squish layer over the top plate, textured face up.
7. **The system.** Lay the bottom glass slab on the desk. Place three dampers on it in a triangle, with two along one long edge and one centred on the opposite side (positions are in the full-system STEP). Lower the top slab onto the squish layers and set the printer on top.

Push the top slab sideways by hand. It should move smoothly and return to centre without clicking or rattling.

---

## Printing on top of the damper

The damper isolates the desk from the printer. It does not make the printer itself any steadier, so:

- **Recalibrate immediately** using your printer's maintenance guide, including vibration compensation (input shaping).
- **Slow the outer walls**, for example to 50 mm/s, on prints where surface finish matters.
- Watch the first few prints. If you see ringing, lower the outer-wall speed and acceleration further.

If you have only just bought your printer, get to know it on a solid surface first.

---

## Links

- **Onshape (editable CAD):** [ONSHAPE LINK]
- **GitHub (STEP, STL, 3MF):** [GITHUB LINK]
- **Build log:** [The Damping System](https://ro-h-bots.blogspot.com/2025/09/The-damping-system.html)
- **Video:** [Fancy Printer Gets A Fancy Damping System](https://youtube.com/shorts/fBm8evngpzk)
- **Instagram:** [@ro_h_bots](https://instagram.com/ro_h_bots)
- **Contact:** [EMAIL]

If you build one, post a make. I'd love to see it under your printer.

Licensed under CC BY-NC-SA 4.0. Remix away, just credit the original and keep it non-commercial.

---

**Tags:** printer damper, vibration damper, anti vibration, desk vibration, thrust bearing, 51108, printer stand, glass, TPU, PETG, PLA, A1 mini, bambu lab, isolation feet, workshop
