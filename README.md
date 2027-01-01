# Corner motor pads

**Experimental six-layer layout.** The four 3.00 mm non-plated holes keep the original 25.50 mm square pattern. The 5 mm circles on Cmts.User show the nominal grommet diameter. Check compression, tolerances and frame clearance before ordering.

The board measures 34.72 x 35.50 mm. Each motor has three 1.00 mm castellations on a 4.76 mm radius arc around the mount. Adjacent centers are 3.00 mm apart. The 1.80 x 1.30 mm lands are on both faces. Adjacent lands have about 0.47 mm clearance. Phase C MOSFET pairs rotate at the ends of the rows. The gate drivers keep their positions.

A centered 5 mm flange has 0.31 mm to the nearest component courtyard. Phase C copper runs under the solder mask at radius 1.75 mm. Keep metal hardware off both faces.

Phase A now has a third parallel path along the edge. Phase B wraps around both sides of the mount on In1 and In4. Each phase C high-side FET has one fewer battery via at the edge. All gate traces are unchanged from dca479f. The U3 LO1 run to the resistor is 11.92 mm, up from 1.45 mm on the original 4S. Check gate-to-source voltage and switching noise on the bench, especially where phase C on In2 overlaps phase A on In3. Confirm the curved castellations with the fabricator.

| Cold copper model | Original 4S | Corner dca479f | Revised corner |
| --- | ---: | ---: | ---: |
| Worst FET-to-pad path | 1.44 mOhm | 1.88 mOhm | 1.59 mOhm |
| Supply and return | 6.86 W | 7.28 W | 7.38 W |
| Motor paths | 3.18 W | 4.60 W | 4.29 W |
| Average at 4 x 20 A | 10.03 W | 11.88 W | 11.67 W |
| Worst at 4 x 20 A | 10.68 W | 12.75 W | 12.54 W |

The comparison gives each of the 1,296 combinations of conducting phases equal weight. Each motor draws 20 A through one high-side and one low-side FET on different phases. Compared with dca479f, 1,191 combinations improved. The other 105 lost up to 0.27 W more across the board.

The model uses a 0.08 mm mesh, 35 um copper, assumed 20 um hole plating and front pad connections. The average improvement was 0.21 W at that resolution and 0.19 W at 0.06 mm. These estimates exclude switching and component losses. Check waveforms and temperatures on hardware before assigning a current rating.

**No manufacturing release.** The files in `production/` are for the [original 2 mm board](https://github.com/leshow/libreESC/tree/2b2a38eef9749a0656a80b46d3578fee91ed7fa1). Do not use them to order this trial.

| Trial front | Trial back |
| --- | --- |
| ![Front](doc/compact-top.png) | ![Back](doc/compact-bottom.png) |

## License

Forked from [fishpepper's tinyPEPPER2](http://fishpepper.de/projects/tinyPEPPER2). Published under the [CERN Open Hardware Licence v1.2](LICENSE). Retain attribution and release modifications under the same licence. Build and use at your own risk. No warranty is provided.
