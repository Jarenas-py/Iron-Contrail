# Aircraft models and control surfaces

`flight-surfaces.js` contains separately hinged F-15 and F/A-18 flap meshes adapted from the FlightGear models:

- [Zaretto/fg-aircraft](https://github.com/Zaretto/fg-aircraft) — F-15 model, GPL-2.0-or-later.
- [FGMEMBERS/f18](https://github.com/FGMEMBERS/f18) — F/A-18 model, GPL-2.0-or-later.

`flightgear-f16/F-16.js` is the game-ready geometry conversion of [`flightgear-f16/F-16.ac`](./flightgear-f16/F-16.ac), from [NikolaiVChr/f16](https://github.com/NikolaiVChr/f16), GPL-2.0. Its control surfaces remain separate meshes on source-derived hinge lines; duplicate skin beneath the four independently animated speedbrake doors is removed, and missiles mount to the source station pylons. The model's lateral and longitudinal dimensions are enlarged for in-game visual scale. The source and license are kept beside the converted data.

The F-14 uses polygon-clipped trailing-edge flap and aileron panels that stay attached to its swept wings. The F-35's original flaperons serve as both ailerons and combat flaps, with their footprints cut out of the parent wing mesh. F-15 and F/A-18 flap panels are source meshes, with their footprints cut out of the parent wing mesh.

The F-14 folding-wing roots overlap the fixed wing skin to prevent gaps while sweeping. External missile mounts use the skin directly beneath each hardpoint, with support rails where required, to avoid floating stores.
