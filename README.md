# Corner motor pads

**Experimental six-layer layout.** The four 3.00 mm non-plated holes keep the original 25.50 mm square pattern. The 5 mm circles on Cmts.User show the nominal grommet diameter. Check compression, tolerances and frame clearance before ordering.

The board measures 34.91 x 35.50 mm. Each motor has three 1.00 mm castellations on a 4.85 mm radius arc around the mount. Adjacent centers are 3.00 mm apart. The 1.80 x 1.30 mm lands are on both faces. Adjacent lands have about 0.48 mm clearance. Phase C MOSFET pairs rotate at the ends of the rows. The gate drivers keep their positions.

A centered 5 mm flange has 0.31 mm to the nearest component courtyard. Phase C copper runs under the solder mask at radius 1.75 mm. Keep metal hardware off both faces.

Local phase A and B pours share parts of the inner layers near the edge. In2 retains the battery plane. The longest modeled motor path is 1.98 milliohms vs 1.44 on the original. The U3 LO1 trace to the resistor grows from 1.45 to 11.92 mm. Check the gate waveform relative to its source and validate the curved castellations with the fabricator.

**No manufacturing release.** The files in `production/` are for the [original 2 mm board](https://github.com/leshow/libreESC/tree/2b2a38eef9749a0656a80b46d3578fee91ed7fa1). Do not use them to order this trial. Resistance estimates use a 0.08 mm cold copper mesh with 35 um copper, assumed 20 um hole plating and connections to the front lands. The current rating, switching performance and temperatures have not been verified on hardware.

| Trial front | Trial back |
| --- | --- |
| ![Front](doc/compact-top.png) | ![Back](doc/compact-bottom.png) |

## License

Forked from [fishpepper's tinyPEPPER2](http://fishpepper.de/projects/tinyPEPPER2). Published under the [CERN Open Hardware Licence v1.2](LICENSE). Retain attribution and release modifications under the same licence. Build and use at your own risk. No warranty is provided.
