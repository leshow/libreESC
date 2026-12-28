# Compact BB21 ESC design review

The 2S to 4S range is a bench target. See the [current board and renders](../README.md) and [six-sheet schematic](esc-4s.pdf). This design builds on the 3S hardware at c22dd09.

## What changed

| Measure | 3S source | Previous 4S dual MOSFET | 4S single MOSFET |
| --- | ---: | ---: | ---: |
| Overall size in mm | 29.50 x 31.8368 | same | 30.50 x 34.4368 |
| Mount pitch in mm | 25.5 | 25.5 | 25.5 |
| Layers | 6 | 6 | 6 |
| Placements | 168 | 202 | 214 |
| Unique order codes | 15 | 19 | 19 |
| Vias | 363 | 375 | 360 |

The 4S design adds a buck supply for the drivers, bootstrap diodes and logic regulator plus input protection. The pack feeds the bridges directly. The back EMF divider low legs are 1.5k. The [OpenESC mini schematic](https://github.com/OpenDrone-hw/OpenESC-20x20/blob/790e3ad02ca86814ed8864a36b2fbec5a318327e/hardware/4in1-mini.kicad_sch) provided a converter reference. The motor tabs extend 1.30 mm at each end and the signal tab extends 1.00 mm to the left. The battery pads and mounting holes remain in place.

This revision replaces twelve SiZ340DT packages with 24 [DOY180N03T](https://www.lcsc.com/product-detail/C49441966.html) singles. For former bridge number n, Q(2n-1) is high-side and Q(2n) is low-side. Source pins 1 to 3 share a net. Pin 4 is gate. One continuous drain land numbered 5 spans terminals 5 to 8 and the exposed drain. No new order codes beyond the MOSFET swap are needed. The board has no measured current rating.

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

| Pack at TP1/TP2 | VDRV | Effective C at initial bias | VB minus VS after 41.7 us | After 167 us | After 400 us |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 6.0 V | 5.81 V | 1.015 uF | 5.10 V | 5.00 V | 4.82 V |
| 6.4 V | 6.20 V | 0.924 uF | 5.48 V | 5.37 V | 5.16 V |
| 6.6 V | 6.40 V | 0.884 uF | 5.67 V | 5.55 V | 5.33 V |
| 7.4 V | 7.18 V | 0.750 uF | 6.44 V | 6.28 V | 6.00 V |
| 8.4 V | 7.36 V | 0.725 uF | 6.61 V | 6.45 V | 6.15 V |

Each column assumes one turn-on followed by continuous high-side conduction without refresh. A 24 kHz PWM period is 41.7 us. At high duty the low-side recharge interval can be too short, and a phase can remain high across PWM periods. Repeated switching with partial recharge needs its own waveform check.

- Estimate VDRV as the lesser of 7.36 V and 0.98 times pack voltage minus 0.10 A times (0.450 + 0.247) ohm. The [LMR54406](https://www.ti.com/lit/ds/symlink/lmr54406.pdf) duty and switch resistance are typical. The bootstrap diodes connect directly to VDRV. Only the low-side driver VCC path goes through R3, R27, R51 or R75.
- Start at V0 = VDRV minus 0.64 V. Use the Samsung typical capacitance at V0. Remove 39.8 nC plus (270 uA + V0 / 10 kohm) times the high interval. Divide charge by capacitance for droop. Doingter gives typical gate charge at 10 V, 20 V VDS and 30 A, without a guaranteed maximum. The driver current, diode drop and capacitance also depend on operating conditions.
- At 6.6 V the estimated time to 5 V is 745 us. At 6.0 V it is 169 us. With 150 mA rail load and 80 percent of typical biased capacitance, those estimates fall to 565 and 91 us. These examples exclude incomplete initial charge, leakage, further temperature effects and dynamic losses. Use 6.6 V at the pads under load for initial low-pack testing. No safe cutoff has been established.

#### Gate timing

[Bluejay v0.21.0](https://github.com/bird-sanctuary/bluejay/blob/v0.21.0/src/Bluejay.asm#L129-L140) uses center-aligned PWM for nonzero dead time. The [BB21 duty calculation](https://github.com/bird-sanctuary/bluejay/blob/v0.21.0/src/Modules/Isrs.asm#L419-L445) subtracts 50 counts in S_H_50. The [PCA clock](https://github.com/bird-sanctuary/bluejay/blob/v0.21.0/src/Modules/Common.asm) follows the system clock. This gives about 1.02 us at 49 MHz where the compare values are unclipped. The calculation clamps at the duty limit. The firmware offset alone cannot guarantee switch non-overlap or sufficient bootstrap recharge.

[FD6288Q, page 3](https://www.100y.com.tw/pdf_file/80-Fortior-FD6288Q.pdf#page=3) specifies 100/200/300 ns minimum/typical/maximum internal dead time and typical turn-on/off propagation delays of 300/100 ns at 15 V and 25 C. Do not add these times to the firmware offset. The 12 ns typical output edges use a 1 nF test load. [Doingter, page 2](https://www.lcsc.com/product-detail/C49441966.html) gives 55.4 ns turn-off delay and 11.1 ns fall time at 10 V drive and 1.6 ohm gate resistance. This board uses 10 ohms and lower drive. Neither table bounds the actual switching interval here.

Start with the 24 kHz image. At 24 kHz, charging all 24 gates once per cycle at 39.8 nC averages 22.9 mA, or 45.8 mA at 48 kHz. Three low-side gates per driver account for about 2.87 mA through the 10 ohm filter at 24 kHz, about 29 mV average loss before driver bias and pull-down load. Measure startup, commutation, sustained high duty, rapid braking and low pack sag. Check both VGS traces, the floating supply and bus current together. Keep the 10 ohm gate parts provisional until those measurements.

### 3. Battery ceramics and 4S spikes

The [TVS1800](https://www.ti.com/lit/ds/symlink/tvs1800.pdf#page=6) has 18 V standoff. The 24.7 V maximum applies to a specified 35 A, 8/20 us pulse at 125 C with prebias. It does not bound a braking event. The [DOY180N03T](https://www.lcsc.com/product-detail/C49441966.html) has a 30 V drain rating. Only 5.3 V separates that rating from the cited clamp test. Local overshoot can consume that margin.

The 14 pack ceramics now use [10 uF 50 V 0805 X5R](https://product.samsungsem.com/mlcc/CL21A106KBYQNN.do) instead of [22 uF 25 V](https://product.samsungsem.com/mlcc/CL21A226MAQNNN.do). C44 adds a fifteenth near the converter. The new voltage margin comes at a cost. Samsung typical bias data at 16.8 V gives 1.88 uF versus 2.58 uF each. The three ceramics per bridge bank fall from 7.73 to 5.64 uF. Check local ripple and temperature against the X5R 85 C limit. C40 and C44 together give about 3.76 uF at 16.8 V, or 3.39 uF with only the negative tolerance applied. C41 adds a local 100 nF. TI's typical input guidance is 2.2 uF or more. C43 stays 22 uF 25 V on VDRV.

Plan for a 470 uF 35 V low-ESR electrolytic directly at TP1 and TP2 with short leads. Verify its ripple current and temperature. Test plug-in, braking, TVS heating, phase undershoot and local VDS at every bank with the intended harness. Sustained regeneration requires separate evaluation.

### 4. Inductor, converter and thermal margin

The [TI LMR54406DBVR](https://www.ti.com/lit/ds/symlink/lmr54406.pdf) is a 0.6 A buck with 4 to 36 V recommended input. EN follows VIN. C42 connects CB to SW. The feedback target is 0.8 x (1 + 82/10) = 7.36 V. Static resistor and feedback limits give roughly 7.14 to 7.59 V in regulation.

[APV ANR4030T150M, page 10](https://datasheet.lcsc.com/datasheet/pdf/b6a995df68f480491f657219372ba9fa.pdf?productCode=C6364785#page=10) uses the same 4 x 4 mm land pattern as the ANR4020 but is nominally 3 mm tall instead of 2 mm. Check underside stack clearance. Maximum winding resistance falls from 0.296 to 0.247 ohm. Typical saturation current rises from 1.5 to 1.8 A versus TI's upper peak limit of 1.3 A. Hot saturation remains unverified. At 16.8 V the continuous conduction ripple estimate is 0.251 A peak to peak, reaching 0.369 A with 12 uH and 935 kHz, slightly above the 0.36 A design target.

Verify soft start while charging C43, four local driver bypasses and twelve floating capacitors. Check startup and hot restarts with the actual phase voltages. At 45 mA the [AP7375](https://www.diodes.com/datasheet/download/AP7375.pdf) dissipates about 0.183 W from 7.36 V versus 0.608 W from 16.8 V.

## Layout and release checks

- Check the mounting hardware on both faces. Moving R9/R15, R33/R39, R57/R63 and R81/R87 puts the closest resistor pad 1.83 mm from each hole center, up from 1.36 mm. A centered 3 mm diameter spacer leaves only 0.05 mm to a maximum-width FET before placement and hole tolerances. A flat 4 mm spacer overlaps the FET. Verify actual fit and use insulated hardware with adequate clearance.
- F.Cu, B.Cu and In3.Cu carry tracks. In1 and In4 carry ground. In2 distributes battery power and a second battery pour shares In3. All six layers use 35 um copper.
- Each pair uses six staggered phase vias. The phase C high-side gate route passes between the FET and the mounting hole. The longest resistor-to-gate pad spacing is still phase C low side at 4.44 mm. Probe that phase early. Check phase B ground vias for heating under simultaneous load.
- The central drain copper is 2.352 mm wide. The [Doingter package drawing, page 6](https://datasheet.lcsc.com/datasheet/pdf/667f002449f40083d59823f27a49aa90.pdf?productCode=C49441966#page=6) gives a nominal 2.55 mm exposed drain. Confirm the land and stencil with the assembler. The [footprint source](../README.md#mosfet-footprint) provides one continuous drain land. Four center stencil openings of 0.76 x 0.96 mm cover about 64 percent of the central rectangle. Four 0.48 x 0.34 mm drain lead openings bring total paste coverage to 65.5 percent of the 5.45 square mm drain. The [SON assembly guide, section 4.4](https://www.ti.com/lit/an/slua271c/slua271c.pdf#page=11) informed this trial. Confirm the assembler retains the window pattern, fills the small plated holes and checks for voids.
- Compared with the dual design, all 171 net groups match after remapping 712 terminals. The 24 gate paths, 12 bootstrap paths and 12 phase taps were checked against the exported netlist. KiCad 10.0.8 reported zero ERC, DRC, parity and unconnected findings using existing project settings.
- Start with current limiting, motors disconnected and propellers removed. No hardware, thermal or EMI tests have been performed.

## Bench acceptance checks

| Test | What to capture | Reason to stop |
| --- | --- | --- |
| Supply startup, no motors | VDRV at C43, local VCC after R3/R27/R51/R75 and 3.3 V at each MCU through power-up and reset | Repeated startup, unexpected gate activity, a supply outside its operating range or loss of reset control |
| Low pack with controlled load | Start with 6.6 V measured at TP1/TP2. Capture VCC to COM, VB to VS and actual gate-to-source voltage during high duty and after rapid load changes. | Driver bias falling below 5 V, a bootstrap approaching 10 V or evidence of incomplete refresh |
| Commutation | Differential measurements of both gates, each relative to its own source, and phase voltage on all banks. Start at 24 kHz. | Simultaneous conduction, spurious turn-on, missed commutation or excessive negative VS |
| 4S braking and input surge | With the intended leads, bulk capacitor and a source or load that can absorb returned energy, increase voltage and load gradually. Capture VDS locally at each bridge and bus voltage at TP1/TP2. | Inadequate margin to 30 V VDS, excessive clamp heating or sustained overvoltage |
| Thermal soak | Record phase current, battery current, ambient, airflow, duration, FET and capacitor temperatures, regulator temperature and plane voltage drop under simultaneous load. | Continued temperature rise, loss of voltage margin, or any component approaching its limits |

At 4.5 V gate drive, 10 A and 25 C, Doingter gives 1.7 milliohms maximum per FET. Using that resistance for a conducting high and low pair gives 0.49 W at 12 A, 1.36 W at 20 A and 2.13 W at 25 A per channel. These extrapolations exclude hot resistance, switching, diode recovery, recirculation and winding ripple.

A separate cold DC estimate for battery and ground copper gives about 6.9 W at four simultaneous 20 A inputs or 10.7 W at four 25 A inputs. The model uses filled polygons, a 0.08 mm grid, ideal front pad injection, 35 um copper and assumed 20 um via plating. It averages all 81 phase combinations per rail and excludes phase paths, solder, FETs, wires and heating. Phase current and battery current differ. Qualify the intended motor, propeller, airflow and burst duration on a guarded stand.

A 470 uF capacitor alone absorbs about 9.8 mJ from 16.8 to 18 V, from 0.5 x C x (V2 squared minus V1 squared). That is a scale estimate for a disconnected or high impedance source. It cannot establish what a particular pack absorbs or bound voltage at a FET. An ordinary bench supply may be unable to sink braking current. Use appropriate instrumentation and a guarded dynamometer. Never attach an earth-referenced probe ground to a switching phase.

Record the firmware image, motor, load, harness, pack and current limits with each trace. Hardware measurements are pending.
