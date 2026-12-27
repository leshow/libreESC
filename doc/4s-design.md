# BB21 ESC, 2S to 4S schematic review

The design window is 6.0 to 16.8 V at the ESC pads, with standard LiPo cells. The PCB still carries the 3S power circuit. **Do not fabricate the 4S design or connect a 4S pack to the existing board.** No current rating has been established.

## Supply paths

![Buck-boost supply and input clamp](driver-supply.png)

- TP1 feeds the motor bridges, battery ceramics, U11 and U10 directly. TP2 is the common return. Fit a low-ESR 470 uF 35 V electrolytic at these pads with short paired battery leads. This part is external.
- U10 generates VDRV for all 12 PMEG4010BEA bootstrap anodes, the four 10 ohm driver feed resistors, and U1 IN and EN. The AP7375 supplies only the 3.3 V logic. None of the motor current passes through U10.
- [OpenESC 20x20](https://github.com/OpenDrone-hw/OpenESC-20x20/blob/790e3ad02ca86814ed8864a36b2fbec5a318327e/hardware/4in1-mini.kicad_sch) uses an intermediate 10 V buck rail for its logic regulator and [drivers](https://github.com/OpenDrone-hw/OpenESC-20x20/blob/790e3ad02ca86814ed8864a36b2fbec5a318327e/hardware/ESC.kicad_sch). This board uses a buck-boost so the driver supply can rise above a depleted 2S pack.

## Converter checks

See the [TPS55160-Q1 datasheet](https://www.ti.com/lit/ds/symlink/tps55160-q1.pdf), especially Figure 9-1, sections 6, 7.5 through 7.8, 8.4.4, 9 and package drawing PWP0020W.

- U10 uses normal PWM. VINP, VINL and IGN connect to VCC. PS, IGN_PWRL, SS_EN and PG_DLY are grounded. PG is unused. VOUT_SENSE connects to the output. Join VREG_Q to VREG at C51. Keep the FB return quiet and the two switch nodes short. Use the TI land pattern with pin 21 grounded and thermal vias to the plane. The project footprint uses the 0.125 mm stencil example. Confirm paste and via treatment with the assembler.
- R121 and R122 give 0.8 x (1 + 82/10) = 7.36 V. With independent 1% resistors and the 0.784 to 0.816 V feedback limits, the calculated DC range is 7.085 to 7.643 V before ripple and transients.
- At 6 V, even 0.76 x 7.643 V is below the input. TI specifies 600 mA available in this region and 800 mA above VOUT + 1 V, subject to its DCR limit. The earlier 8.424 V option falls into the 300 mA region at 6 V.
- [XGL5030-472MEC](https://www.coilcraft.com/getmedia/e64ac115-95f2-45c7-b798-1b3769b91583/xgl5030.pdf) is shielded, 4.7 uH +/-20%, 24.5 milliohm maximum DCR at 25 C and 4.8 A typical at 20% inductance drop. Its recommended 1.18 x 4.70 mm pads on 3.31 mm centers match the KiCad XAL5030 lands. Confirm body, height, hot DCR, saturation curve and sourcing before layout. The 2 MHz ideal ripple estimates are 0.12 A peak to peak boosting 6 V and 0.44 A bucking 16.8 V. At 100 mA out and an assumed 80% efficiency, 6 V input current is about 153 mA.
- A screening load of 100 mA allows 50 mA for logic, 15.6 mA for all 12 MOSFET pairs charging at 24 kHz using the 10 V maximum charges (19 + 35 nC), and about 34 mA for driver bias, pull-downs and other losses. Recheck the budget for higher PWM rates. This is a steady-state estimate.
- **Startup still needs measurement.** TI specifies 5.3 V startup at 25 C with 22 uF and less than 400 mA. Section 7.14 lists 1.5 ms typical for the 10 to 90% rise, while section 8.4.4 mentions a 0.5 ms ramp. The fitted distributed load differs. Integrating typical bias curves for C44-C46, C1 and the four driver capacitors over 10 to 90% gives about 233 uC. Allowing 71 uC for bootstrap capacitors, 96 uC for the 3.3 V bypasses and 60 mA running load gives about 327 mA average over 1.5 ms. The same charge over 0.5 ms would require about 860 mA. These estimates do not bound peak current. Capture cold starts, hot restarts, supply sag and high-duty bootstrap refresh on 2S before accepting this supply. If the rail cycles, investigate staged loading.

## Capacitors and protection

Typical room-temperature DC bias values from the Samsung part curves are screening estimates. Include tolerance, temperature, aging and layout parasitics when selecting final parts.

| Positions | Selection | Check |
| --- | --- | --- |
| C2 and 12 bridge capacitors | [10 uF 50 V 1206](https://product.samsungsem.com/mlcc/CL31B106KBHNNN.do) | About 3.21 uF each at 16.8 V, compared with 2.58 uF for the [old 22 uF 25 V 0805](https://product.samsungsem.com/mlcc/CL21A226MAQNNN.do). Keep each bridge loop short. |
| C40-C43 | Same 1206 part | About 12.86 uF at full 4S against TI's 8.2 uF minimum. Put these and C50 at VINP. |
| C44-C46 | Same 1206 part | About 20.73 uF locally at 7.36 V. Confirm the 18 to 47 uF window including distributed capacitance across operating corners. |
| C47-C50 | 100 nF 50 V X7R | Two floating bootstrap capacitors for U10 and two rail bypasses. Check the 10 milliohm ESR limit for C47 and C48. |
| C51 | [4.7 uF 50 V X7R](https://product.samsungsem.com/mlcc/CL31B475KBHNNN.do) | About 4.55 uF at 5 V. Verify 3.9 to 5.6 uF and ESR at the actual VREG operating point. |
| C1, C3 | [10 uF 25 V](https://product.samsungsem.com/mlcc/CL10A106MA8NRN.do) | About 3.14 uF at VDRV and 6.6 uF at 3.3 V. |
| C8, C16, C24, C32 | [2.2 uF 25 V](https://product.samsungsem.com/mlcc/CL10A225KA8NNN.do) | Reduced to limit startup charge. About 0.69 uF at 7.36 V. Three simultaneous 35 nC gate charges would give about 0.15 V droop before recharge and parasitics. Verify at the driver pins. |

The [TVS1800](https://www.ti.com/lit/ds/symlink/tvs1800.pdf#page=6) at TP1/TP2 is a prototype candidate. It has 18 V standoff and a 24.7 V maximum clamp for the specified 35 A, 8/20 us, 125 C prebiased test. This leaves only 5.3 V to the MOSFET drain limit in that test. Check local overshoot, pulse energy, repetition and plug-in slew. The device can conduct on fast edges. A bus TVS cannot bound phase ringing or absorb sustained regenerative braking.

## Driver and motor checks

- The [FD6288Q](https://www.100y.com.tw/pdf_file/80-Fortior-FD6288Q.pdf#page=2) requires 5 to 20 V for VCC and VB relative to VS. At the minimum calculated VDRV, subtracting a 0.6 V diode allowance leaves about 6.49 V before charge loss and switching transients. Verify every floating supply, gate polarity and dead time. The [SiZ340DT](https://www.vishay.com/docs/62877/siz340dt.pdf) absolute limits are 30 V drain-source and +20/-16 V gate-source. Conduction losses can increase at the lower gate drive compared with full 3S direct drive.
- R97-R120 bias the 24 driver logic inputs low while the MCUs reset. With the [BB21](https://www.silabs.com/documents/public/data-sheets/efm8bb2-datasheet.pdf#page=27) 30 uA weak pull-up test value, 10.1 kOhm gives 0.303 V versus the 0.8 V driver low limit. Check high levels too. The driver's high threshold is 2.7 V, and BB21 guarantees only VDD - 0.7 V at its rated load. Actual input loading is much lighter. Verify startup, UART programming and brownout with motors disconnected.
- The 12 back-EMF lower legs change from 2.2 kOhm to 1.5 kOhm. With all phases equally high, the 10 kOhm and 1.5 kOhm divider gives 2.19 V at 16.8 V, up to 2.23 V with 1% tolerances. The [comparator range](https://www.silabs.com/documents/public/data-sheets/efm8bb2-datasheet.pdf#page=26) ends at VDD + 0.25 V. At 6 V the signal is about 0.78 V. Verify low-speed synchronization, negative excursions and unpowered pin limits with a spinning motor.
- At 45 mA, [U1](https://www.diodes.com/datasheet/download/AP7375.pdf#page=3) dissipates about 0.183 W at nominal VDRV versus 0.608 W from 16.8 V directly. At 60 C ambient and the manufacturer's 99.5 C/W reference board this estimates 78 C versus 120 C junction. Measure all four channels together.
- The schematic adds 41 placements, including 24 reset pull-downs, for 209 populated parts and 21 distinct LCSC codes. Stock and physical fit are unconfirmed. Route the new power system, check all footprint clearances and rerun parity, refill and DRC before generating manufacturing files. Start unloaded on a current-limited supply. Use differential probes for floating measurements and a guarded load fixture for current qualification.

## Review status

KiCad 10.0.8 reports zero ERC errors and warnings. The pin comparison checked 635 existing pins. Only 19 connections moved from battery to VDRV (12 anodes, four feed resistors, U1 IN and EN, and C1). The 24 logic wires gained local names and pull-downs. The controller, gate, phase and programming connections are preserved.

The compact motor-pad commit passed refill, reopened DRC and parity with the 3S schematic. Against this new schematic, the same board reports 179 parity differences (41 missing parts, 67 net differences and 71 value, footprint or field differences). Updating, placing and routing the PCB is a separate step. Do not use the old fabrication outputs.
