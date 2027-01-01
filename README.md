# Corner motor pads

**Experimental six-layer layout.** The four 3.00 mm non-plated holes keep the original 25.50 mm square pattern. The 5 mm circles on Cmts.User show the nominal grommet diameter. Check compression, tolerances and frame clearance before ordering.

The board measures 34.91 x 35.50 mm. Each motor has three 1.00 mm castellations on a 4.85 mm radius arc around the mount. Adjacent centers are 3.00 mm apart. The 1.80 x 1.30 mm lands are on both faces. Adjacent lands have about 0.48 mm clearance. Phase C MOSFET pairs rotate at the ends of the rows. The gate drivers keep their positions.

A centered 5 mm flange has 0.31 mm to the nearest component courtyard. Phase C copper runs under the solder mask at radius 1.75 mm. Keep metal hardware off both faces.

Each corner adds a via beside each of the A and B pads and a battery via near the phase C high-side FET. A short phase C pour on In2 runs around the mount. Check switching noise where it overlaps phase A on In3. The U3 LO1 trace to the resistor grows from 1.45 to 11.92 mm on the corner layout. Check the gate waveform relative to its source and confirm the curved castellations with the fabricator.

| Cold copper model | Original 4S | Previous corner | Revised corner |
| --- | ---: | ---: | ---: |
| Worst FET-to-pad path | 1.44 mOhm | 1.98 mOhm | 1.88 mOhm |
| Supply and return | 6.86 W | 7.39 W | 7.28 W |
| Motor paths | 3.18 W | 5.24 W | 4.60 W |
| Total at 4 x 20 A | 10.03 W | 12.63 W | 11.88 W |

The model averages phase combinations with two phases conducting per motor. It uses a 0.08 mm mesh, 35 um copper, assumed 20 um hole plating and front pad connections. A second run at 0.06 mm gave the same 0.76 W improvement over the previous corner layout. These estimates exclude switching and component losses. Check waveforms and temperatures on hardware before assigning a current rating.

**No manufacturing release.** The files in `production/` are for the [original 2 mm board](https://github.com/leshow/libreESC/tree/2b2a38eef9749a0656a80b46d3578fee91ed7fa1). Do not use them to order this trial.

| Trial front | Trial back |
| --- | --- |
| ![Front](doc/compact-top.png) | ![Back](doc/compact-bottom.png) |

## License

Forked from [fishpepper's tinyPEPPER2](http://fishpepper.de/projects/tinyPEPPER2). Published under the [CERN Open Hardware Licence v1.2](LICENSE). Retain attribution and release modifications under the same licence. Build and use at your own risk. No warranty is provided.
