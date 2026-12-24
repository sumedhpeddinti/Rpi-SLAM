# Raspberry Pi SLAM camera rig

A printable holder that keeps a Raspberry Pi and its camera rigidly together, by hand or on a tripod. No custom circuit board is needed because the Pi already has everything.

![Rig](images/mount.png)

## Status

Design v1.0. **It has not been printed yet.** It was checked in 3D against the outline of a Pi 4, and the camera tilts freely from 30 degrees down to 45 degrees up.

## Parts

| File (`mount/`) | Use |
|---|---|
| `slam-pi-base.stl` | Holds the Pi, with a slot for a tripod nut and the camera hinge |
| `slam-camera-head.stl` | Holds the camera, tilts and locks |
| `slam-hand-grip.stl` | Optional handle |

Each part also comes as an editable `.step` file.

**Fits:** Raspberry Pi 4 Model B, and boards with the same 58 x 49 mm holes. Camera Module 2 or 3 (holes 21 x 12.5 mm). The repository does not say which models you use, so check these sizes first. A USB webcam does not fit the camera head.

## Printing and assembly

PETG or PLA, 0.2 mm layers, 4 walls, 30 % infill. Print the camera head with supports.

You need: 4 x M2.5 x 8 mm and 4 x M2 x 5 mm self-tapping screws, 1 x M3 x 25 mm screw with nut, a 1/4"-20 nut, and for the handle a 1/4"-20 bolt about 19 mm (3/4") long.

1. Put the 1/4" nut into the pocket **before** fitting the Pi, because the Pi covers it.
2. Screw on the Pi and the camera, then connect the ribbon cable (150 mm or longer).
3. Set the tilt and tighten the M3 screw.

Lock the tilt before calibrating or recording. Calibrate the camera again if you change the camera, lens focus or resolution.
