# Compact BB21 ESC design review

The 2S to 4S range is a bench target. See the [current board and renders](../README.md) and [six-sheet schematic](esc-4s.pdf). This design builds on the 3S hardware at c22dd09.

## What changed

| Measure | 3S source | Compact v1 | Routed prototype |
| --- | ---: | ---: | ---: |
| Overall size in mm | 29.50 x 31.8368 | same | same |
| Mount pitch in mm | 25.5 | 25.5 | 25.5 |
| Layers | 6 | 6 | 6 |
| Placements | 168 | 177 | 202 |
| Unique order codes | 15 | 19 | 19 |
| Vias | 363 | 374 | 375 |
| Parts for 5 boards in USD | 102.15 | 107.12 | 107.20 |

The first compact version added U10, L1, R97, R98, C40 through C43 and U11. The 36 V buck supplies the gate drivers, bootstrap diodes and 3.3 V regulator. The pack still feeds the bridges directly. The design uses the original 3S motor pads and mounting holes. U1 and C1 moved to accommodate the buck. The 12 back EMF divider low legs changed from 2.2k to 1.5k. The [OpenESC mini schematic](https://github.com/OpenDrone-hw/OpenESC-20x20/blob/790e3ad02ca86814ed8864a36b2fbec5a318327e/hardware/4in1-mini.kicad_sch) is a reference for the converter, with different feedback and motor circuitry.

The routed prototype adds R99 through R122 and C44. It changes L1, the battery ceramics and the bootstrap ceramics. The 12 bridge capacitors now have 3.78 mm center spacing within each bank. The bootstrap diodes have 1.83 mm spacing. The four banks use mirrored placement. Motor 1 groups four pull-downs in a column to leave room for battery copper. R99 through R122 reuse C25744. The bootstrap parts reuse C23733 and offset the addition of a 50 V part number.

Catalog snapshots use exact quantities and exclude attrition, assembly, setup, fabrication, freight, taxes and the external electrolytic. More placements may cost extra. Check [U1](https://jlcpcb.com/partdetail/-/C44209887) before ordering. The snapshot showed 135 overseas and zero available for presale. [L1](https://jlcpcb.com/partdetail/-/C6808097) and [the 50 V capacitor](https://jlcpcb.com/partdetail/-/C2932476) showed 5,238 and 380,418 available for presale. Stock and pricing can change.

## Four electrical checks

### 1. Startup and reset

The [BB21 manual](https://www.silabs.com/documents/public/reference-manuals/efm8bb2-rm.pdf) describes weak pull-ups during reset. The [BB21 electrical table](https://www.silabs.com/documents/public/data-sheets/efm8bb2-datasheet.pdf#page=27) gives up to 30 uA at a grounded pin and 3.6 V supply. The [FD6288Q](https://www.100y.com.tw/pdf_file/80-Fortior-FD6288Q.pdf#page=2) has internal pull-downs of 140 to 260 kohm. Those alone give little assurance that every input will stay below 0.8 V. Existing gate resistors act downstream of the driver.

Each of the 24 driver commands now has a 10k 1% pull-down. At 30 uA the simple upper estimate is 0.303 V, ignoring the driver's own pull-down. Each high output adds about 0.33 mA at 3.3 V. Check both logic levels over temperature and during power-up, programming, brownout and watchdog reset. Confirm push-pull drive and a safe boot sequence in firmware. A floating MCU and an actively driven high are different cases.

| Phase | MCU high / low | Driver high / low |
| --- | --- | --- |
| A | P1.1 / P1.0 | HIN3 / LIN3 |
| B | P1.3 / P1.2 | HIN2 / LIN2 |
| C | P1.5 / P1.4 | HIN1 / LIN1 |

### 2. Depleted 2S and bootstrap charge

The FD6288Q recommends at least 5 V on VCC and VB minus VS. A buck loses regulation on a low pack. The [PMEG4010BEA](https://assets.nexperia.com/documents/data-sheet/PMEG4010BEA.pdf) has 0.64 V maximum drop at 1 A and 25 C. Diode pulse current can differ greatly from average rail current.

C9-C11, C17-C19, C25-C27 and C33-C35 change from [1 uF 25 V](https://product.samsungsem.com/mlcc/CL05A105KA5NQN.do) to [4.7 uF 10 V](https://product.samsungsem.com/mlcc/CL05A475MP5NRN.do). At 5.17 V the typical effective capacitance rises from about 0.54 to 1.01 uF. Each capacitor sees VB minus VS. The 10 V rating leaves only 2.41 V above a 7.59 V rail before allowing for diode drop, overshoot and negative phase excursions. Measure the peak differential voltage as well as droop. Reconsider the 25 V part if the peak margin is insufficient.

| Voltage at ESC pads | Estimated VDRV | End of 41.7 us high interval, old cap | New cap |
| ---: | ---: | ---: | ---: |
| 6.0 | 5.81 | 5.07 | 5.12 |
| 6.4 | 6.20 | 5.46 | 5.50 |
| 6.6 | 6.40 | 5.65 | 5.70 |
| 8.4 or regulated | 7.36 | 6.58 | 6.64 |

These are screening calculations using the new inductor for both columns. VDRV is the lesser of 7.36 V and 0.98 times battery voltage minus 0.1 A times (0.450 + 0.247) ohm. Start with VDRV minus 0.64 V. Subtract 19 nC plus 41.7 us of 270 uA bias and the 10k gate load, divided by typical effective capacitance. Duty and switch resistance are typical. Leakage, refresh time, temperature, tolerances, charging pulses and load steps need measurement. Use 6.6 V under load at the pads as a test target. The model does not establish a safe cutoff or guarantee operation down to 6.0 V.

### 3. Battery ceramics and 4S spikes

The [TVS1800](https://www.ti.com/lit/ds/symlink/tvs1800.pdf#page=6) has 18 V standoff. The 24.7 V maximum applies to a specified 35 A, 8/20 us pulse at 125 C with prebias. It does not bound a braking event. The unchanged [SiZ340DT](https://www.vishay.com/docs/62877/siz340dt.pdf) has a 30 V drain rating. Only 5.3 V separates that rating from the cited clamp test. Local overshoot can consume that margin.

The 14 pack ceramics now use [10 uF 50 V 0805 X5R](https://product.samsungsem.com/mlcc/CL21A106KBYQNN.do) instead of [22 uF 25 V](https://product.samsungsem.com/mlcc/CL21A226MAQNNN.do). C44 adds a fifteenth near the converter. The new voltage margin comes at a cost. Samsung typical bias data at 16.8 V gives 1.88 uF versus 2.58 uF each. The three ceramics per bridge bank fall from 7.73 to 5.64 uF. Check local ripple and temperature against the X5R 85 C limit. C40 and C44 together give about 3.76 uF at 16.8 V, or 3.39 uF with only the negative tolerance applied. C41 adds a local 100 nF. TI's typical input guidance is 2.2 uF or more. C43 stays 22 uF 25 V on VDRV.

Plan for a 470 uF 35 V low-ESR electrolytic directly at TP1 and TP2 with short leads. Verify its ripple current and temperature. Test plug-in, braking, TVS heating, phase undershoot and local VDS at every bank with the intended harness. Sustained regeneration requires separate evaluation.

### 4. Inductor, converter and thermal margin

The [TI LMR54406DBVR](https://www.ti.com/lit/ds/symlink/lmr54406.pdf) is a 0.6 A buck with 4 to 36 V recommended input. EN follows VIN. C42 connects CB to SW. The feedback target is 0.8 x (1 + 82/10) = 7.36 V. Static resistor and feedback limits give roughly 7.14 to 7.59 V in regulation.

[APV ANR4030T150M, page 10](https://datasheet.lcsc.com/datasheet/pdf/b6a995df68f480491f657219372ba9fa.pdf?productCode=C6364785#page=10) uses the same 4 x 4 mm land pattern as the ANR4020 but is nominally 3 mm tall instead of 2 mm. Check underside stack clearance. Maximum winding resistance falls from 0.296 to 0.247 ohm. Typical saturation current rises from 1.5 to 1.8 A versus TI's upper peak limit of 1.3 A. Hot saturation remains unverified. At 16.8 V the continuous conduction ripple estimate is 0.251 A peak to peak, reaching 0.369 A with 12 uH and 935 kHz, slightly above the 0.36 A design target.

At 24 kHz, 12 pairs at 19 and 35 nC total about 15.55 mA of gate charge current, double at 48 kHz. Charging the rail, logic and twelve floating capacitors could require about 620 uC under the screening assumptions. Over a typical 1.8 ms soft start plus 60 mA running load that averages about 405 mA. Actual sequencing and peak current matter. At 45 mA the [AP7375](https://www.diodes.com/datasheet/download/AP7375.pdf) dissipates about 0.183 W from 7.36 V versus 0.608 W from 16.8 V. Check regulator and bridge temperatures. Lower gate drive can increase conduction losses.

## Layout and release checks

- All 24 outline objects and 416 route and via objects on the 48 driver output and MOSFET gate nets match the 3S source. Input, bootstrap, sense and power routing changed. F.Cu, B.Cu and In3.Cu carry traces. In1 and In4 are ground, In2 is battery power.
- All four bridges use the uninterrupted In2 battery pour with nine battery vias per bank. No tracks run on In2. Motor 1 also retains a parallel front pour. Moving four pull-downs, nudging R3, adding one BH signal via and adjusting the VDRV and D3 cathode routes restored this path. Eroding the filled VCC polygon from both sides until it separates gives an estimated 0.52 mm minimum passage, compared with 0.48 mm before the pull-downs. Compare plane voltage drop, ripple and heating between banks under simultaneous load. Connectivity alone cannot establish current capacity.
- All 662 prior compact pins retain their connectivity groups. Each added resistor reaches one matching MCU command, driver input and ground. C40 and C44 span VCC and ground. C43 spans VDRV and ground. The back EMF equal-phase estimate is 2.19 V at 16.8 V and 0.86 V at 6.6 V. Check zero crossing and low-speed synchronization with unequal phases.
- KiCad 10.0.8 reported zero ERC messages, DRC violations, unconnected pads and parity errors after refill and reopen. The checks use the existing project rule exclusions. No changes to project rule severity were needed.
- Start with a current-limited supply, motors disconnected and propellers removed. Verify startup, reset and logic before switching. Arrange differential probing for floating outputs, then an instrumented guarded motor test before assigning a pack range or current rating. No hardware, thermal or EMI tests have been performed.


## Bench acceptance checks

| Test | What to capture | Reason to stop |
| --- | --- | --- |
| Supply startup, no motors | VDRV at C43, local VCC after R3/R27/R51/R75 and 3.3 V at each MCU through power-up and reset | Repeated startup, unexpected gate activity, a supply outside its operating range or loss of reset control |
| Low pack with controlled load | Start with 6.6 V measured at TP1/TP2. Capture VCC to COM, VB to VS and actual gate-to-source voltage during high duty and after rapid load changes. | Driver bias falling below 5 V, a bootstrap approaching 10 V or evidence of incomplete refresh |
| Commutation | Differential measurements of both gates, each relative to its own source, and phase voltage on all banks. Start at 24 kHz. | Simultaneous conduction, spurious turn-on, missed commutation or excessive negative VS |
| 4S braking and input surge | With the intended leads, bulk capacitor and a source or load that can absorb returned energy, increase voltage and load gradually. Capture VDS locally at each bridge and bus voltage at TP1/TP2. | Inadequate margin to 30 V VDS, excessive clamp heating or sustained overvoltage |
| Thermal soak | Record phase current, battery current, ambient, airflow, duration, FET and capacitor temperatures, regulator temperature and plane voltage drop under simultaneous load. | Continued temperature rise, loss of voltage margin, or any component approaching its limits |

A simple [SiZ340DT](https://www.vishay.com/docs/62877/siz340dt.pdf) loss check illustrates why the current rating needs a guarded load test. At 4.5 V gate drive and 25 C the two specified maximum on-resistances sum to 20.7 milliohm. An example conduction path of one high side and one low side at constant 12 A dissipates 2.98 W across a motor channel. At 20 A it dissipates 8.28 W. The 10 V resistance figures would give 2.10 W and 5.84 W, but the buck cannot provide 10 V. These examples exclude switching, recirculation, winding ripple, hot resistance and PCB loss. Phase current and battery current are different quantities.

A 470 uF capacitor alone absorbs about 9.8 mJ from 16.8 to 18 V, from 0.5 x C x (V2 squared minus V1 squared). That is a scale estimate for a disconnected or high impedance source. It cannot establish what a particular pack absorbs or bound voltage at a FET. An ordinary bench supply may be unable to sink braking current. Use appropriate instrumentation and a guarded dynamometer. Never attach an earth-referenced probe ground to a switching phase.

Record the firmware image, motor, load, harness, pack and current limits with each trace. Hardware measurements are pending.
