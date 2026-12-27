# libreESC v0.4 compact 2S to 4S prototype

**Bench prototype for review.** The circuit is routed and the fabrication files match the board. Low-battery gate drive, 4S braking spikes, dead time and thermal performance still need bench measurements. The branch name does not establish a 20 A rating.

| Front | Back |
| --- | --- |
| ![Front of the compact ESC](doc/compact-top.png) | ![Back of the compact ESC](doc/compact-bottom.png) |

[Six-sheet schematic](doc/esc-4s.pdf) | [Design calculations and bench checks](doc/4s-design.md) | [BB21 programming](efmflash/README.md)

## Design

- Four EFM8BB21 controllers, four FD6288Q drivers and twelve SiZ340DT dual MOSFETs. Each driver command has a 10k pull-down.
- The battery feeds the bridges directly. The TI LMR54406 buck targets 7.36 V for the drivers, bootstrap diodes and AP7375 logic regulator. The rail follows a low pack with losses. The initial test window is 6.6 to 16.8 V at the board.
- The original 3S outline measures 29.50 x 31.84 mm with 25.5 mm mounting pitch. This revision keeps the original twelve 0.80 mm motor castellations and a 3 mm pitch. Allow clearance beneath the 3 mm tall inductor.
- Routed tracks use F.Cu, B.Cu and In3.Cu. In1.Cu and In4.Cu are ground planes. In2.Cu distributes battery power to all four bridges. Motor 1 has an additional front copper connection.
- Plan for an external 470 uF 35 V low-ESR capacitor at TP1 and TP2 with short leads. This part is outside the assembly BOM.

![Buck regulator and input protection](doc/driver-supply.png)

Open `openBLS_ESC.kicad_pro` in KiCad 10. Project footprints are in `kicad_misc`. The SiZ340DT render uses a generic package model. Check the actual copper, paste and pin numbering for assembly.

## JLCPCB prototype files

Use the [Gerber and drill archive](production/openBLS_ESC.zip), [BOM](production/bom.csv) and [positions](production/positions.csv) from the same commit. The files in `gerbers-1s-2s-20x20/` belong to an older board.

| Setting | Selection |
| --- | --- |
| Board | FR-4, 6 layers, 1.6 mm, 29.50 x 31.84 mm |
| Copper | 1 oz outer and 1 oz inner for evaluation |
| Mask, silkscreen and finish | Green, white and ENIG |
| Minimum via drill / diameter | 0.30 / 0.50 mm |
| Via covering | Epoxy-filled and copper-capped, including via-in-pad |
| Castellated holes | Yes on all four edges. No edge plating or gold fingers. |
| Assembly | Standard, both sides, panel by JLCPCB |
| Review | Confirm production files and parts placement |

### PCB remarks

```text
Epoxy-fill and copper-cap all plated holes 0.35 mm and smaller, including holes in solder pads. Keep panel tabs clear of all 18 castellations.
```

### Assembly remarks

```text
Keep the four center paste windows on each BB21. Please send both sides for placement review.
```

### Before approving a prototype

- Check the quoted stack, all four mounting holes and all 18 open castellations. Confirm the small plated holes in component pads will also be filled and capped.
- Expect 202 placements, 105 on top and 97 on the bottom. The 22 BOM rows use 19 order codes. Some parts use two different land patterns.
- Verify the two placement previews against the [schematic](doc/esc-4s.pdf) and PCB, especially pin 1 on U1 through U11 and FET1 through FET12, and the cathodes on D1 through D12. Confirm availability of the exact U1 regulator.
- Check the [BB21 stencil](doc/option-b.md#bb21-footprint). Review any proposed substitutions against the voltage, DC bias and current assumptions in the [design review](doc/4s-design.md).
- Arrange a current-limited first power-up and differential probing before committing to motor testing. Use the BB21 images in the flash notes. The BB10 images are incompatible.

## License

Forked from [fishpepper's tinyPEPPER2](http://fishpepper.de/projects/tinyPEPPER2). Published under the [CERN Open Hardware Licence v1.2](LICENSE). Retain attribution and release modifications under the same licence. Build and use at your own risk. No warranty is provided.
