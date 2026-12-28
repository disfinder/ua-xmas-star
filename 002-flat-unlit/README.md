# Flat unlit star

![The star from the front](images/star_front.png)

A flat eight-ray carolling star, the *zvizda* (звізда), to carry on a telescopic paint pole. A round disc, eight identical rays and a mount for the pole, printed flat on an ordinary 256 mm (10 in) bed and screwed or glued together. No light inside. About **84 cm (33 in)** across and 0.56 kg (1.2 lb) with the mount. The same parts make a smaller **kids' star** at 70 %, and a star with the Ukrainian coat of arms cross-stitched on the disc.

**Version 0.36.1** — not 1.0 yet: the parts are being printed and checked one by one. A 255 star has been built and carried from an earlier version of these files; the files here are the current ones, and not all of them have been printed yet — the flush pins and the bearing's hole pattern have passed their checks, the rest is under way. Slice every file and look at the preview before you print it.

![Front, back, mount, a ray on the plate, a section](images/overview.png)

## How it is built

- **Disc** Ø248 × 6 mm (9.76 × 0.24 in), printed face down.
- **Rays**: eight identical parts, 5 mm (0.2 in) thick; each one fills the diagonal of the bed, 351 mm (13.8 in). The root of a ray lies behind the disc in a shallow pocket.
- **Joint**: two M3 screws per ray into the disc, plus epoxy for a permanent star. Instead of the screws, a glued star can use printed **flush pins**, which hold the ray while the glue sets and close the screw holes flush.
- **Mount**: a flange bolted to the back of the disc with four M3 screws, and behind it a socket with the thread of the **Wooster Sherlock** paint pole's tip; an M4 thumbscrew keeps it from unscrewing. With a 3″ lazy-susan bearing between the disc and the mount, the star turns.

![The 255 star's sizes: 837 mm across the tips, 53.4 mm deep with the mount](images/dimensions.png)

## Which star

| Star | Files | Printer | Size |
|---|---|---|---|
| **255 set** (recommended) | `print/body_255.3mf` × 1, `print/ray_255.3mf` × 8 | 256 mm bed: Bambu Lab P1S (laid out for it), X1, X2D with one nozzle; Snapmaker U1 | Ø837 mm (33.0 in), ≈515 g |
| **270 set** | `print/body_270.3mf` × 1, `print/ray_270.3mf` × 8 | 270 mm bed: Snapmaker U1 | Ø884 mm (34.8 in), ≈575 g |
| **C1 · tryzub** | `print/c1_tryzub_255.3mf` | Snapmaker U1, five filaments | the 255 set |
| **Kids' star**, 70 % | `print/kids70_split.3mf` | Bambu Lab X2D (for another multi-colour printer, switch the printer in the slicer), four filaments | Ø582 mm (22.9 in), ≈260 g |

The disc and the rays must come from the same set: a ray's root is shaped for its disc. Every star takes the same mount.

## Files

| File | What | Notes |
|---|---|---|
| [print/body_255.3mf](print/body_255.3mf) | the 255 disc | Bambu Studio project |
| [print/ray_255.3mf](print/ray_255.3mf) | a 255 ray | print eight; on the plate's diagonal |
| [print/body_270.3mf](print/body_270.3mf), [print/ray_270.3mf](print/ray_270.3mf) | the 270 disc and ray | plain 3MF: set the settings by hand |
| [print/flush_pins.3mf](print/flush_pins.3mf) | flush pins for a glued star | plate 1 a fit test; plates 2–4 twenty pins each at 0.05, 0.10, 0.15 mm clearance |
| [print/X1-back_cover_255.3mf](print/X1-back_cover_255.3mf) | a round back cover for the 255 star | glued onto the rays' roots |
| [print/c1_tryzub_255.3mf](print/c1_tryzub_255.3mf) | the C1 star: the coat of arms on the disc, blue and gold rays with wheat | Snapmaker Orca project, four plates |
| [print/kids70_split.3mf](print/kids70_split.3mf) | the kids' star: disc, two-colour rays, a face to draw on | Bambu Studio project, eight plates |
| [print/U1-kids_face_thin.3mf](print/U1-kids_face_thin.3mf) | a thinner face for the kids' star on TPU fins | Snapmaker U1, PLA and TPU 95A |
| [print/X1-kids_back_cover.3mf](print/X1-kids_back_cover.3mf), [print/X1-kids_back_cover_circle.3mf](print/X1-kids_back_cover_circle.3mf) | back covers for the kids' star | between the roots, or a whole circle |
| [mounts/sherlock_mount.3mf](mounts/sherlock_mount.3mf) | the mount, printed standing | also goes on the bearing |
| [mounts/X1-sherlock_mount_mp59_lying_off31_thread180.3mf](mounts/X1-sherlock_mount_mp59_lying_off31_thread180.3mf) | the mount, printed lying: stronger | the socket 5 mm further out |
| [mounts/wall_mount_255.3mf](mounts/wall_mount_255.3mf), [mounts/wall_mount_kids70.3mf](mounts/wall_mount_kids70.3mf) | wall mounts, instead of the pole | 255 file: print plate 1 |
| [mounts/sherlock_dowel_adapters.3mf](mounts/sherlock_dowel_adapters.3mf) | the pole's thread on a 1″, ¾″, ½″ or ¼″ wooden dowel | one plate per size |
| [mounts/U1-tpu_collars.3mf](mounts/U1-tpu_collars.3mf) | TPU collars to hang ribbons under the star | for the 1″ and ¾″ adapters |
| [faces/spinning_patterns_letter.pdf](faces/spinning_patterns_letter.pdf) | eight drawings for the kids' star's face | US Letter paper |

## Print settings

The Bambu Studio and Snapmaker Orca projects open with their settings; check them against this table. Set them by hand for the 270 set.

| Setting | Disc and rays | Mount |
|---|---|---|
| Material | PLA (PETG for rays that take knocks in the cold) | PETG or PLA |
| Nozzle / layer | 0.4 mm / 0.2 mm | 0.4 mm / 0.16 mm, for a clean thread |
| Walls | 3 | 4 |
| Top / bottom layers | 4 / 4 — the bottom is the show face | 5 / 5 |
| Infill | 15 % gyroid | 40 % gyroid |
| Supports | off | off |
| Brim | off: a ray spans the plate corner to corner | 5 mm standing; none lying |
| Plate | textured PEI: the front takes its texture | any |
| Orientation | as in the file: face down, the ray on the diagonal | as in the file |

Do not run *Arrange* or *Auto-orient* on a ray: it fits only on the diagonal. Keep every part where the file puts it: the 255 files keep 4 mm from each edge and clear the P1S purge line in the front left corner. On the X2D print the rays with one nozzle: with both, the plate is only 235.5 mm wide.

## Hardware

| Part | Qty | Where |
|---|---|---|
| M3 × 6 button-head screw (ISO 7380) | 16 | rays to the disc — **not longer than 6 mm** |
| M3 heat-set insert, 3 mm long, for a Ø4.0 mm hole | 4 | the four holes in the centre of the disc |
| M3 × 6 screw | 4 | mount to the disc — **not longer than 6 mm** |
| M4 thumbscrew, 16–20 mm, and an M4 nut | 1 + 1 | locks the star on the pole's thread |
| Two-part epoxy | — | a permanent star |
| Wooster Sherlock telescopic paint pole | 1 | or a wooden dowel with an adapter, below |

Every blind hole keeps 1.6 mm of plastic in front of it: a longer screw comes through the show face.

## Assembly

![Exploded view: the star face down, every part above its place](images/exploded.png)

1. Heat-set the 4 inserts into the centre of the disc, at about 200–220 °C, flush with the surface and no deeper.
2. Cut the thread in the 16 holes of the ray pockets once with an M3 screw.
3. Lay each ray's root into its pocket, show face (the side printed on the bed) towards the disc, and fit two M3 × 6.
4. For a permanent star, one ray at a time: unscrew it, put epoxy on the root, screw it back as a clamp and wipe off what squeezes out.
5. The mount: 4 × M3 × 6 through its pockets into the disc's inserts. Drop the M4 nut into the slot of its boss and turn in the thumbscrew.
6. Screw the star onto the pole's tip until it stops, then tighten the thumbscrew.
7. Optional: tassels through the Ø2 mm holes near the tips.

Without glue the star comes apart and packs flat.

### A glued star without screws: flush pins

![A flush pin in a ray's screw hole, the pin, the fit test](images/flush_pin.png)

`print/flush_pins.3mf`: print plate 1 first, three pins at each clearance — 0.05, 0.10 and 0.15 mm (0.002–0.006 in) per side. Lay a ray in its pocket, dry, and push one row of pins through its holes into the disc: the right one goes in by hand, sits flush with the ray's back, and the ray no longer slides. Then print the plate of that clearance — twenty pins, a star's sixteen and four spare — in the colour round the holes on the rays' back. Glue the rays one at a time, each held by its two pins. The same pins fit the 255, 270 and kids' stars.

### A rotating star

![The lazy-susan bearing between the disc and the mount](images/exploded_bearing.png)

The disc and the mount carry the holes of a **3″ square lazy-susan bearing, 5/16″ thick**, on a 59 mm (2.32 in) square. Instead of the four M3 × 6 of the mount:

| Part | Qty | Where |
|---|---|---|
| 3″ square lazy-susan bearing, 5/16″ thick | 1 | between the disc and the mount |
| M3 × 4 button-head or countersunk screw | 4 | the bearing's star-side plate to the disc's inserts |
| M3 × 8 button-head screw and M3 nut | 4 + 4 | the pole-side plate to the mount, nuts in the mount's hex pockets |

1. Measure your bearing first: 76.2 mm (3 in) square, 7.94 mm (5/16 in) thick, its holes 59 mm apart along a side.
2. Turn the two bearing plates 45° apart, so the corner holes of the pole-side plate are free; bolt it to the mount, 4 × M3 × 8 with the nuts in the hex pockets.
3. Turn the mount 45° again; 4 × M3 × 4 from behind, past the mount, through the star-side plate into the disc's inserts.
4. Check that the star turns freely; use countersunk screws if the bearing's holes are countersunk.

### The back cover

![The 255 star from behind, without and with the round cover](images/back_cover_255.png)

`print/X1-back_cover_255.3mf` hides the disc's back and the rays' roots: one circle Ø248 mm, 1.8 mm thick, with grooves for the roots and a hole for the mount. Lay it on the roots dry, the hole's rounded corners towards the top ray; then glue it on with a few dots of CA or epoxy on each root's back, none on the disc, and press until the glue holds. The mount goes back on in the hole and still comes off. PLA, 0.2 mm layers, 3 walls, 15 % gyroid, about 64 g. Leave it off with the wall mount.

## The mount, printed lying

![The mount printed lying](images/mount_lying.png)

`mounts/X1-sherlock_mount_mp59_lying_off31_thread180.3mf` is the same mount printed lying on its flange, so that its layers run along the pole where the pole bends the socket — stronger than the standing one. Its socket sits 31 mm behind the flange instead of 26, so the star clears the pole's collar, and the thread is turned 180°: screwed home, the star faces away from the pole's lock button. 0.16 mm layers, 4 walls, 5 / 5, 40 % gyroid, no supports, no brim; about 49 g. The same screws, and it goes on the bearing too.

## On a wall

![The wall mounts behind their stars](images/wall_mount.png)

An inverted U behind the star, bolted with 2 × M3 × 8 to the disc's two top inserts instead of the pole mount; it hangs on a picture nail or a screw and keeps the star 8 mm (0.3 in) off the wall. `mounts/wall_mount_255.3mf` for the 255 star — print **plate 1**; plate 2 is for older discs — and `mounts/wall_mount_kids70.3mf` for the kids' star. PLA, 0.2 mm layers, 4 walls, 5 / 5, 40 % gyroid, no supports.

## On a wooden dowel

![The dowel adapters](images/dowel_adapters.png)

`mounts/sherlock_dowel_adapters.3mf` puts the pole's thread on the end of a 1″, ¾″, ½″ or ¼″ wooden dowel (25.4, 19.05, 12.7, 6.35 mm), glued with epoxy and held by a flat-head wood screw; the star's mount screws onto it like onto the pole. Printed standing, no supports. A 1″ dowel carries the 255 star in any wind it will meet, a ¾″ one up to about 19 m/s (42 mph), a ½″ one up to about 10 m/s (22 mph), a ¼″ one only a light star in still air. `mounts/U1-tpu_collars.3mf`: TPU collars for the 1″ and ¾″ adapters that sit under the star and carry ribbons, for the Snapmaker U1.

## The C1 · tryzub star

![The C1 plates and fronts](images/c1_plates.png)

`print/c1_tryzub_255.3mf` is the 255 star with the Lesser Coat of Arms of Ukraine cross-stitched on the disc, four blue rays and four gold ones with wheat. A Snapmaker Orca project for the Snapmaker U1: plate 1 the disc, five filaments in its first five layers (beige, blue, gold and two colours for the gaps between the stitches — give those any toolhead you have); plate 2 a blue ray, print four; plate 3 a gold ray, print four; plate 4 another disc with the colours in two layers. The disc takes about 9 h 45 min, each ray about 2 h.

## The kids' star

![The plates of the kids' star](images/kids70_plates.png)

The 255 star at 70 %: Ø582 mm (22.9 in), about 260 g, with round 8 mm tips, two-colour rays and a face for children to draw on. The same screws, inserts and mount fit. `print/kids70_split.3mf` is a Bambu Studio project for the X2D with eight plates; set the colours in the slicer.

| Plate | Part | Print |
|---|---|---|
| 1 | disc, with four holes for the face's pegs | once |
| 2 | a split ray: a light body, the dark half 1 mm thick on the front and the back | eight times — or plate 4 twice |
| 3 | the face to draw on, Ø172.6 × 2 mm (6.80 × 0.08 in), four pegs | one per drawing |
| 4 / 5 | four rays head to tail, a straight or a zigzag seam | twice |
| 6 | a test disc, three layers: hold it against the bearing and the mount | once |
| 7 / 8 | four short rays (0.75), straight or zigzag seam, for a star of four long and four short rays | once, with plate 4 or 5 once |

Filaments: 1 beige (disc, face); 2 the light colour; 3 the dark front and core; 4 the dark back. Blue star: Sky Blue `#7ECCEE` and Dark Blue `#375172`; orange star: Orange `#FF7F32` and Terracotta `#B15533`. Per star about 160 g of the light colour, 35 g of the dark and 70 g of beige. After slicing, look at the preview by filament through the first and the last five layers: the slicer sometimes drops a colour change; if so, slice again. Push the face on last.

**The face.** The 2 mm face of plate 3 can sit loose on its pegs. `print/U1-kids_face_thin.3mf` is a face 1 mm thin on four pegs with TPU fins, printed in PLA and TPU 95A on the Snapmaker U1, with a finger recess at the rim beside each peg to lift it off. Its four plates have four different fins; print one face of each, keep the one that goes on and comes off by hand. To draw on the face, print a page of [faces/spinning_patterns_letter.pdf](faces/spinning_patterns_letter.pdf) on US Letter paper, cut out the circle and glue it on.

![Eight drawings for the face](images/faces.png)

![The thin face on TPU fins](images/kids_face_thin.png)

**Back covers.** `print/X1-kids_back_cover.3mf` fills the disc's back between the roots; `print/X1-kids_back_cover_circle.3mf` is a whole circle, Ø173.6 mm, glued onto the roots like the 255 star's, about 25 g.

## Notes

- PLA softens at 55–60 °C (130–140 °F): do not leave the star in a hot car. In frost it is more brittle; PETG rays hold knocks better.
- The show faces are printed on the bed, so a drawing on the front lies mirrored on the plate.

## Licence

[CC BY-NC-SA 4.0](../LICENSE) — © 2026 disfinder.
