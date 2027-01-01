# libreESC v0.4 compact 2S to 4S prototype

**Bench prototype for standard 2S to 4S LiPo packs.** Use 6.6 to 16.8 V at the board for initial evaluation. Low pack voltage, sustained high duty, braking spikes and thermal limits need instrumented testing. This revision has no verified continuous or burst current rating.

| Front | Back |
| --- | --- |
| ![Front of the compact ESC](doc/compact-top.png) | ![Back of the compact ESC](doc/compact-bottom.png) |

[Six-sheet schematic](doc/esc-4s.pdf) | [Design calculations and bench checks](doc/4s-design.md) | [BB21 programming](efmflash/README.md)

## Board revisions

| Revision | Controller and firmware | Fabrication and assembly |
| --- | --- | --- |
| v0.4, 2S to 4S | BB21, `S_H_50` | [Gerbers and drills](production/openBLS_ESC.zip), [BOM](production/bom.csv), [placements](production/positions.csv) |
| [v0.3, 2S to 3S](https://github.com/leshow/libreESC/tree/96bdd4909a5e78560470ecce4b004b8f8b176bd0) | BB21, `S_H_50` | [v0.3 production files](https://github.com/leshow/libreESC/tree/96bdd4909a5e78560470ecce4b004b8f8b176bd0/production) |
| [v0.2, 2S to 3S](https://github.com/leshow/libreESC/tree/v0.2) | BB10, [`S_L_50`](https://github.com/leshow/libreESC/tree/v0.2/efmflash) | [v0.2 production files](https://github.com/leshow/libreESC/tree/v0.2/production) |

## Design

- Four EFM8BB21 controllers, four FD6288Q drivers and 24 DOY180N03T single MOSFETs (C49441966). Each phase uses a high-side and a low-side device on opposite faces, six phase vias, 10 ohm series gate resistors and 10k gate-to-source resistors. Each driver command has a 10k pull-down.
- The battery feeds the bridges directly. The TI LMR54406 buck targets 7.36 V for the drivers, bootstrap diodes and AP7375 logic regulator. The rail follows a low pack with losses.
- The outline measures 30.50 x 34.44 mm including the tabs. The four 2.00 mm mounting holes remain on a 25.5 mm square. Check the frame, the 3 mm tall underside inductor and the [mounting hardware clearance](doc/4s-design.md#layout-and-release-checks) before ordering.
- Both faces identify all twelve motor pads and signal inputs 1 to 4. Motor pads use 1.80 x 1.30 mm lands on both faces with 1.00 mm castellations at 3 mm pitch within each bank. The signal pads have 2.54 mm pitch. Battery polarity is marked on both faces.
- Routed tracks use F.Cu, B.Cu and In3.Cu. In1.Cu and In4.Cu are ground planes. In2.Cu distributes battery power to all four bridges. In3.Cu also carries a second battery pour. All six copper layers are 1 oz.
- Plan for an external 470 uF 35 V low-ESR capacitor at TP1 and TP2 with short leads. This part is outside the assembly BOM.

![Buck regulator and input protection](doc/driver-supply.png)

Open `openBLS_ESC.kicad_pro` in KiCad 10. Each circled transistor symbol includes its body diode. On each motor sheet the upper device connects to battery positive and the lower device to ground. The midpoint is the motor phase. D1 to D12 are separate bootstrap diodes.

### Gate drive and 2S testing

Start with the bundled Bluejay v0.21.0 S_H_50 image at 24 kHz for bench evaluation. The nominal PWM timing offset is about 1.02 us at 49 MHz. Measure both gates relative to their sources to verify non-overlap. At 6.6 V under load the estimated bootstrap voltage is 5.67 V after 41.7 us without a recharge. At 6.0 V it falls to 5.10 V and reaches the 5 V operating minimum in about 0.17 ms. Battery sag and incomplete recharging can exhaust that margin. See the [timing and bootstrap calculations](doc/4s-design.md#2-depleted-2s-and-bootstrap-charge).

### MOSFET footprint

The [DOY180N03T footprint](kicad_misc/custom.pretty/DOY180N03T.kicad_mod) uses copper from the **JLCEDA/EasyEDA Official Library** via [JLCEDA](https://lceda.cn/) and [EasyEDA](https://easyeda.com/), contributed by LCSC for [C49441966](https://easyeda.com/api/products/C49441966/components?version=6.5.22). The package origin, graphics and split drain stencil are adapted for this board. The local STEP model is a visual aid. Check pin 1 and dimensions against the [Doingter drawing](https://www.lcsc.com/product-detail/C49441966.html). See [CAD attribution](kicad_misc/3d/DOY180N03T-source.txt).

## JLCPCB prototype files

Use all three [v0.4 production files](#board-revisions) from the same commit. The files in `gerbers-1s-2s-20x20/` belong to an older board.

| Setting | Selection |
| --- | --- |
| Board | FR-4, 6 layers, 1.6 mm, 30.50 x 34.44 mm |
| Copper | 1 oz outer and 1 oz inner for evaluation |
| Mask, silkscreen and finish | Green, white and ENIG |
| Minimum via drill / diameter | 0.30 / 0.50 mm |
| Via covering | Epoxy-filled and copper-capped, including via-in-pad |
| Castellated holes | Yes on all four edges. No edge plating or gold fingers. |
| Assembly | Standard, both sides, panel by JLCPCB |
| Review | Confirm production files and parts placement |

### Mounting and placement

Keep metal screw heads, washers and standoffs off both PCB faces. A centered 3 mm spacer leaves only 0.05 mm to a maximum-width MOSFET before tolerances. Check the actual fastener, insulating supports and frame against the [mounting clearances](doc/4s-design.md#layout-and-release-checks).

The placement file includes the rotation offsets for Q1 through Q24 and U1 through U9. For C49441966, Fabrication Toolkit applies `FT Position Offset` of `-0.8452,0` mm in local footprint coordinates to account for the difference between the KiCad body center and the EasyEDA library anchor. Do not apply this shift again. Check pin 1, the four small leads and the drain on both faces in the JLCPCB preview.

### PCB remarks

```text
Epoxy-fill and copper-cap all plated holes 0.35 mm and smaller, including holes in solder pads. Keep panel tabs clear of all 18 castellations.
```

### Assembly remarks

```text
Keep four center paste windows on each BB21 and each Q1-Q24 drain. Verify pin 1 and diode polarity. Send both sides for placement review.
```

### Before approving a prototype

- Check the quoted stack, all four mounting holes and all 18 open castellations. Confirm the small plated holes in component pads will also be filled and capped.
- Expect 214 placements, 111 on top and 103 on the bottom. The 22 BOM rows use 19 order codes. Some parts use two different land patterns.
- Verify the two placement previews against the [schematic](doc/esc-4s.pdf) and PCB, especially pin 1 on U1 through U11 and Q1 through Q24, and the cathodes on D1 through D12. Confirm 12 MOSFETs on each side. An odd Q number is high-side and the following even number is low-side. Check the exact U1 regulator.
- Confirm four center windows plus four drain lead openings per MOSFET. Check the [BB21 stencil](doc/option-b.md#bb21-footprint). Review any proposed substitutions against the voltage, DC bias and current assumptions in the [design review](doc/4s-design.md).
- Arrange a current-limited first power-up and differential probing before committing to motor testing. Use the BB21 images in the flash notes. The BB10 images are incompatible.

## License

Forked from [fishpepper's tinyPEPPER2](http://fishpepper.de/projects/tinyPEPPER2). Published under the [CERN Open Hardware Licence v1.2](LICENSE). Retain attribution and release modifications under the same licence. Build and use at your own risk. No warranty is provided.
