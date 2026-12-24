# openFC

openFC is a six-layer flight controller for a 2-3S quad, designed for Rust/Embassy and a custom Betaflight configuration. Rev 0.1 uses both outer layers and In3.Cu for routing. It has an RP2354A with 2 MB of integrated flash, an ICM-42688-P IMU, a 5 V buck converter and USB-C. Hardware and firmware still need bench validation.

All 72 parts mount on the front. The back carries copper and silkscreen. This prototype uses the [openBEC](https://github.com/leshow/open_BEC) power stage and the RP2350 and ICM-42688-P reference designs.

| Front, component side | Back, wiring labels |
| :---: | :---: |
| [![Front with USB-C at the top and battery polarity on the right](docs/openFC-rev-0.1.png)](docs/openFC-rev-0.1.png) | [![Back with GND and BAT on the left, RX and VTX groups below](docs/openFC-rev-0.1-back.png)](docs/openFC-rev-0.1-back.png) |

With USB-C at the top and the buttons facing you, the upper right-edge power pad is **− (TP2, GND)** and the lower one is **+ (TP1, BAT)**. The same pads are on the left when viewed from the back. Check polarity before connecting a pack.

## Front assembly review

With USB-C at the top, the **three bottom-right VTX pads** are 5V (TP11, battery-powered BEC), G (TP12) and CTRL (TP13, GP28). The four pads to their left are for the receiver. The two 5 V feeds must stay separate. The back silkscreen boxes identify the RX and VTX groups. The front has individual pad labels. Solder the wires on the front.

For USB boot with USB connected, hold B (BOOTSEL), tap R (reset), then release B.

| Check | Two-sided 6_layer | Front-only 6_layer_single_sided |
| --- | ---: | ---: |
| Front / rear placements | 44 / 26 | 72 / 0 |
| Vias, all 0.30 mm drill | 118 | 135 |
| Routed segments | 668 | 584 |
| Total trace length, excluding vias and zones | 726.80 mm | 692.54 mm |
| C50 to U4 input | 2.38 mm | 2.40 mm |
| C51 to U4 bypass | 1.92 mm | 1.37 mm |
| C52 to U4 output | 1.92 mm | 2.01 mm |
| C37 to U21 pin 44 | 0.74 mm | 1.16 mm |
| C38 to U21 pin 20 | 2.99 mm | 2.75 mm |
| C57 to U21 pin 23 | 1.81 mm | 2.25 mm |
| C30 to U21 pin 23 | 1.97 mm | 3.10 mm |

Distances are pad center to pad center. C50, C51 and C52 connect directly to U4 on the front. C53 is 1.32 mm from the IMU VDDIO pin. C54 and C55 are 1.34 and 1.37 mm from VDD. The IMU uses a separate 3.3 V regulator.

The [RP2354A regulator layout](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf#page=413) has a layer 2 cutout beneath LX, paired ground vias for C26/C27 and a separate ground return for C29. C57 and C30 connect to pin 23 on the front. The crystal and both load capacitors also connect on the front.

The USB data pair stays on the front between J1 and U21. The D1 protection branch on D- uses two vias. D1 has a ground via in pad 2. [ST's layout guidance](https://www.st.com/resource/en/datasheet/usblc6-2.pdf#page=6) calls for short ESD paths. ESD immunity is untested.

The front-only board passes KiCad ERC, DRC, connectivity and schematic parity after zone refill and reopen. Both assembly plugins report 72 front placements. Check Q1, D2, U2, U3, U4 and D1 orientations in the actual assembly preview.

## Mechanical layout

The board is 29.5 x 29.5 mm. Four 3.0 mm non-plated holes accept M2 grommets on the 25.5 x 25.5 mm [openBLS_ESC](https://github.com/leshow/openBLS_ESC) mounting pattern. The nearest edge is 0.50 mm from each hole. Check the grommets, wire clearance and USB plug access with the intended stack. The mounting centers match the ESC, but the edge pads have different positions and pitch. Wire them individually.

USB-C marks the front of the airframe. The rear silk shows the IMU axes, battery polarity and SWD pinout. The green status LED (D2) is on the front between the RP2354A and the 5 V buck converter, above the IMU. In1.Cu, In2.Cu and In4.Cu are ground planes. In3.Cu carries signals with a ground pour around them. In1.Cu has a local cutout under the RP2354A switch node and inductor. In2.Cu provides a continuous ground reference there.

See [electrical checks before flight](#electrical-checks-before-flight) for power and sensor tests.

## Assembly exports

Use the Gerbers, BOM and placement file from the same branch and export. The [initial quote](quotes/6_layer/) predates the RP2354A and inner signal routing. Use it for price comparison only. Check for six copper layers and the front battery markings in the Gerber viewer. USB impedance has not been verified against the production stackup.

Use the same KiCad project for both assemblers. After a schematic edit, update the PCB from the schematic (F8), refill zones and save. Run the plugin for the assembler you plan to use. The IPC-D-356 netlists describe the expected pad and via connections for bare-board electrical testing. Keep them for reference unless the fabricator requests one.

| Assembler | Plugin and output | What to check |
| --- | --- | --- |
| JLCPCB | Fabrication Toolkit writes to [production/](production/). Enable automatic translation, zone refill and DNP exclusion. | Upload [openFC.zip](production/openFC.zip), [bom.csv](production/bom.csv) and [positions.csv](production/positions.csv). Check 30 distinct LCSC codes. The designator list includes bare board features. |
| PCBWay | From [production_pcbway/](production_pcbway/), upload `openFC-PCBWay-gerber.zip`, `openFC-PCBWay-bom.csv` and `openFC-PCBWay-positions.csv`. | Check the manufacturer and MPN columns. The plugin uses KiCad rotations directly. Ignore the `FT Rotation Offset` column in the BOM. |

The PCBWay plugin writes new exports to `pcbway_production/<timestamp>/`. After checking a new export, move its four files together into `production_pcbway/` and replace the `openFC.kicad_pcb_` filename prefix with `openFC-PCBWay-`. In the Gerber viewer, treat `openFC-User_Comments.gbr` as reference only. Its four 6 mm circles show mounting clearances. The actual mounting holes are 3 mm NPTH.

Both fitted BOMs and CPLs should have **72 placements per board, 72 top and 0 bottom**. Fit U21 as RP2354A (C41378174). An RP2350A would have no boot flash on this board. J24 and TP1-TP13 are bare board features.

### JLCPCB part matching

The 72 placements use 30 distinct LCSC codes. Count C82453 once across the two footprint names. [Standard assembly charges for both Basic and Extended feeders](https://jlcpcb.com/help/article/pcb-assembly-price). Check stock and the final quote after upload.

If a part is unavailable, these are optional cart substitutions. Use the same part for every reference in a row.

| References | BOM | Alternative | Specification |
| --- | --- | --- | --- |
| R22, R24, R26, R40, R42 | C2935237 | C11702 | 1 kOhm, 0402, 1% |
| R23 | C2935238 | C25105 | 33 ohm, 0402, 1% |
| D2 | C125094 (green) | [C94869 (red)](https://jlcpcb.com/partdetail/LTST-C190KRKT/C94869) | Lite-On LTST-C190KRKT, 0603 |

For the red LED, keep R40 at 1 kOhm and verify the cathode lands on pad 1 in the placement preview.

Use C307331 (100 nF, 50 V, X7R, 0402) for all 16 positions, including C3 and C4 in the BEC. Fit R3, R43, R44 and R46 with C25741 (100 kOhm, 1%, 0402).

Fit C40, C41, C42 and C55 with C2997286 (Murata GRM155Z71A225KE01D, 2.2 uF, 10 V, X7R, 10%, 0402). Keep C54 at 100 nF and C53 at 10 nF. These match [TDK’s bypass capacitor table](https://product.tdk.com/system/files/dam/doc/product/sensor/mortion-inertial/imu/data_sheet/ds-000347-icm-42688-p-v1.6.pdf#page=22).

Check that C82453 is fitted at exactly six locations per board (C26, C27, C29, C43, C57 and C58). The toolkit splits these across two footprint names. If the cart combines the rows, check each reference appears once.

### Placement checks

The JLCPCB toolkit adds each symbol's hidden `FT Rotation Offset` to its automatic correction. The angles below are in degrees. Check them after exporting, especially after plugin or part changes. Q1 uses the C20512 library orientation. Confirm every offset in the actual assembly preview before approval.

| Part | Side | FT offset | JLCPCB CPL | PCBWay CPL | Expected marking with USB-C at the top |
| --- | --- | ---: | ---: | ---: | --- |
| U21 | Front | -90 | 0 | 0 | Pin 1 upper left |
| U1 | Front | 90 | 270 | 0 | Pin 1 upper left |
| L21 | Front | 180 | 180 | 0 | Dot at lower left, toward R28 on +1V1 |
| Q1 | Front | 180 | 180 | 0 | Gate (pin 1) upper left, source lower left, single drain lead on the right toward L1 |
| D2 | Front | 0 | 180 | 180 | Cathode (pad 1) on the right toward L1 |
| U2 | Front | -90 | 0 | 90 | Pin 1 lower left |
| D1 | Front | 90 | 90 | 180 | Pin 1 lower right |
| U3 | Front | 0 | 0 | 180 | Pin 1 lower right |
| U4 | Front | 90 | 90 | 180 | Pin 1 lower right |

View each side directly, with M1-M4 on the left on the front and on the right on the back. Check U5 pin 1 at lower left and X21 pin 1 at upper left. Verify J1's contact row, both locating posts and all four shell tabs line up with the pads, holes and slots. J1 has no position offset. Ask for a corrected assembly drawing if the preview disagrees with the numbered pads.

## Ordering from JLCPCB

Use the files from `6_layer_single_sided` for front-only assembly. The plated drill file should contain **135 holes at 0.30 mm** and no smaller drill.

### Order selections

| Setting | Selection |
| --- | --- |
| Board | FR-4, 6 layers, 1.6 mm, 1 design, 29.5 x 29.5 mm per board |
| Copper and stackup | 1 oz outer and 0.5 oz inner copper. Select **No requirement** for [Layer Stackup](https://jlcpcb.com/impedance) and leave impedance control off. |
| Mask, legend and finish | Green solder mask, white silkscreen and ENIG recommended for this prototype. Remove the order number if offered. |
| Minimum via hole / diameter | **0.30 / 0.50 mm** minimum. All 135 vias have a 0.30 mm drill and either a 0.50 or 0.60 mm copper diameter. |
| Via Covering | **Epoxy-Filled & Capped**. The board has vias in solder pads. |
| Castellated Holes | **Yes**, six half-holes on **two** edges. Leave full edge plating and gold fingers off. |
| PCB review | Enable **Confirm Production File**. |
| PCB Assembly | **Standard**, **Top Side only**. Include J1 and its four plated shell slots in the assembly review. |
| Assembly panel | Use **Panel by JLCPCB** with edge rails, tooling holes and fiducials. Request routed separation with mouse bites clear of USB-C and the castellations. Check the total assembled board count after panelization. |
| Assembly review | Enable **Confirm Parts Placement** and review all 72 top placements. |

JLCPCB lists a 70 x 70 mm minimum for Standard assembly and requires rails and fiducials. The single board is smaller. Have JLCPCB confirm the panel layout before production. See [PCB capabilities](https://jlcpcb.com/capabilities/Capabilities?type=1), [assembly capabilities](https://jlcpcb.com/capabilities/pcb-assembly-capabilities) and [panelization for assembly](https://jlcpcb.com/help/article/panelizing-your-pcb-for-assembly).

### Copy into PCB fabrication remarks

Attach the [via fill map](openFC-via-fill.svg) as a reference image with the remarks. Keep it outside the Gerber ZIP. Recheck the map and counts against the drill export if the layout changes.

```text
Epoxy-fill, planarize and copper-cap all 135 vias (0.30 mm drill) per board, including 9 under U21 pad 61. Leave other holes and slots open. Plate all six 1.50 mm castellations (TP1-TP6).
```

### Copy into PCB assembly remarks

**JLCPCB installs J1 (default)**

```text
Top assembly only. Fit RP2354A at U21. Orient L21 dot toward R28. Q1 single lead and D2 cathode face right with USB-C up. Keep panel tabs clear of castellations and USB-C.
```

**Hand-soldering J1 yourself**

Uncheck J1 (C165948) on the component matching page and use this remark instead.

```text
Top assembly only. Fit RP2354A at U21. Omit J1 and its paste. Orient L21 dot toward R28. Q1 single lead and D2 cathode face right with USB-C up. Keep panel tabs clear of castellations and USB-C.
```

### Before approving production

1. Confirm the fill map covers all 126 routing vias and the nine thermal vias under U21. Check that the capped vias in solder pads are flat. See [via covering](https://jlcpcb.com/help/article/pcb-via-covering) and [castellated holes](https://jlcpcb.com/help/article/what-is-castellated-holes).
2. Each board should have twelve open 0.35 mm plated holes beside the castellations, four plated 0.60 mm J1 slots, three open 0.65 mm J24 holes and six castellations. The two 0.65 mm J1 locating holes and four 3.0 mm mounting holes must stay non-plated.
3. Review stock, substitutions and the front placement using the [placement checks](#placement-checks). Confirm L21 is the marked Abracon AOTA-B201610S3R3-101-T and J1 faces out over the edge. With USB-C at the top, R42 should sit vertically below R43 with a straight 0.20 mm trace between them. Check the order's confirmation deadlines.

## Power and interfaces

The onboard LMR51430 stage uses the 100 kOhm and 13.7 kOhm feedback divider for approximately 4.98 V. [Source BEC](https://github.com/leshow/open_BEC/tree/de728fe1d4771594abf23029f5e286a594583926) and [TI layout example](https://www.ti.com/lit/ds/symlink/lmr51430.pdf).

The [TPS2116](https://www.ti.com/lit/ds/symlink/tps2116.pdf#page=10) prioritizes the BEC on VIN1 when its voltage is above the R35/R36 threshold. USB VBUS on VIN2 powers SYS_IN when the BEC is absent. Its output feeds two regulators. U3 (TLV75533P) powers the digital 3.3 V rail, with C58 on its input and C43 on its output. U4 (MIC5319-3.3YD5-TR) powers the ICM-42688-P VDD, VDDIO and chip-select pull-up on a dedicated 3.3 V rail. Both the MCU and gyro receive power when only USB is connected. C53 decouples gyro pin 5 and C54/C55 decouple pin 8. [MIC5319 datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/500mA-uCap-Ultra-Low-Dropout-Regulator-with-High-PSRR-DS20005876B.pdf).

On the RP2354A core supply, C27 is the regulator output capacitor. C57 adds 4.7 uF alongside C30 (100 nF) at DVDD pin 23.

Connect TP1 (+) to 2S or 3S pack positive and TP2 (−) to the common ESC and battery ground. Connect motor signals M1 through M4 to RC1 through RC4 on the ESC.

With USB-C at the top and the buttons facing you, the lower pads read `5V G TX1 RX1` for the receiver and `5V G CTRL` for the VTX. Both `G` pads are ground. The two 5 V pads have different power sources. Do not bridge them.

Use a 5 V receiver with 3.3 V UART signals. Wire TX1 (GP4, UART1 TX) to receiver RX and RX1 (GP5, UART1 RX) to receiver TX. The receiver 5V pad (TP7) uses the TPS2116 output (SYS_IN), so either USB or the battery can power the receiver.

The VTX 5V pad (TP11) uses the battery-powered BEC output. The VTX CTRL pad (TP13) connects to GP28 (UART0 TX) for single-wire control on compatible analog transmitters. GP28 is an ADC-capable pin connected directly to TP13. Leave CTRL disconnected if the VTX pulls it up to 5 V or drives it while the MCU is unpowered. Use level translation or isolation in those cases. Connect the analog camera directly to the external VTX. Confirm the video devices' supply ratings before connecting the 5 V rail.

### Battery voltage measurement

R44 (100 kOhm) and R45 (10 kOhm) divide raw VBAT. C56 (100 nF) filters this node before Q1. With 3.3 V off, Q1 isolates the divider and R46 (100 kOhm) pulls GP26 (ADC0) toward ground. The [RP2354A ADC pins](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf#page=402) can otherwise feed the unpowered I/O rail. This follows the [Pico 2 circuit](https://pip-assets.raspberrypi.com/categories/1005-raspberry-pi-pico-2/documents/RP-008299-DS-3-pico-2-datasheet.pdf#page=21) with values adapted for 2S and 3S.

With 3.3 V present, [Q1 (DMG1012T-7, C20512)](https://www.diodes.com/part/view/DMG1012T) connects GP26 to the divider. R45 and R46 are then effectively in parallel. Use **12.0** as the starting multiplier in firmware. The previous 4.30 multiplier will underreport battery voltage.

| Full pack | Expected GP26 | Nominal Q1 gate-to-source voltage |
| --- | ---: | ---: |
| 2S, 8.40 V | 0.700 V | 2.60 V |
| 3S, 12.60 V | 1.050 V | 2.25 V |

Disable the digital input and pulls on GP26. Allow at least 5 ms for the filter to settle after the 3.3 V rail stabilizes. For a raw 12-bit ADC reading use `pack_volts = raw / 4095.0 * adc_reference_volts * 12.0` with a nominal 3.3 V reference. Calibrate against a meter on both packs before relying on low-voltage warnings. Verify battery-only startup, USB handover and shutdown on hardware.

## Electrical checks before flight

**5 V load check.** The existing 4.7 uH L1 has margin at the expected load. With a full 3S pack (12.6 V), 4.98 V output and 1.1 MHz switching, a 1 A load gives an estimated 1.29 A peak through L1. Count the FC, receiver and any equipment powered from the VTX pad. The ESC supplies the motors.

Before flight, check the 5 V rail and the temperature of U1 and L1 with the intended peripherals at the lowest loaded 2S voltage and on a full 3S pack. The board has no validated 3 A rating. The VBAT and USB sense dividers provide no surge clamping.

**Fault protection.** During an overload or short, L1 can saturate before U1 limits current. [L1's datasheet](https://atta.szlcsc.com/upload/public/pdf/source/20231019/B5E0F432965A5C2228E278E158E2A8B1.pdf#page=15) lists 4.7 A typical saturation current and 3.4 A typical thermal current. [TI, sections 7.5 and 9.2.2.4](https://www.ti.com/lit/ds/symlink/lmr51430.pdf#page=18) specifies a saturation current above the peak current limit (4.76 A typical, 6.68 A maximum). Fault tolerance remains unverified.

- C40, C41 and C42 share C55's 2.2 uF, 10 V X7R part. C40 is directly on USB VBUS, C41 is on the BEC output and C42 is on SYS_IN. [TI's TPS2116 guidance](https://www.ti.com/lit/ds/symlink/tps2116.pdf#page=16) allows more input bypass and recommends at least 0.1 uF on the output for linear soft start. C42, C50 and C58 total 16.9 uF nominal on SYS_IN. Check USB inrush and rail droop during handover with the intended receiver. R35/R36 set the nominal priority threshold to 4.30 V (about 3.90 to 4.72 V using the reference limits and 1% resistors, excluding hysteresis and leakage).
- Verify effective capacitance under bias, temperature and tolerance. The [TLV755P](https://www.ti.com/lit/ds/symlink/tlv755p.pdf#page=3) needs over 0.47 uF effective at both pins. The [Murata DC bias curve](https://datasheet.octopart.com/GRM155R60J475ME47D-Murata-datasheet-138740667.pdf#page=2) suggests about 1.0 uF at 5 V for C58 and 1.6 uF at 3.3 V for C43 at room temperature. These are typical estimates. The [MIC5319](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/500mA-uCap-Ultra-Low-Dropout-Regulator-with-High-PSRR-DS20005876B.pdf#page=11) calls for at least 1 uF input and 2.2 uF output. [Murata's typical DC bias curve for C77075](https://iw.y-ic.com/datasheet/c5/GRM21BR61C106KE15L.pdf#page=2) indicates about 5.3 uF at 5 V for C50 and 7 uF at 3.3 V for C52 and C39. These estimates exclude lot variation, temperature and aging. C51 is the 100 nF reference bypass.
- [TDK's electrical specifications](https://product.tdk.com/system/files/dam/doc/product/sensor/mortion-inertial/imu/data_sheet/ds-000347-icm-42688-p-v1.6.pdf#page=14) list a monotonic 10%-90% supply rise in 0.01 to 3 ms and 10 mV peak-to-peak supply noise. Keep MCU outputs to the IMU high impedance until its rail is up and allow at least 1 ms after power-up before register access. Compare stationary gyro logs with USB, battery and motors running without propellers. Check GP28 stays high impedance while the VTX is unpowered.
- X21, R22 and C23/C24 match the [Raspberry Pi crystal circuit](https://pip-assets.raspberrypi.com/categories/1214-rp2350/documents/RP-008280-DS-2-hardware-design-with-rp2350.pdf#page=14). Two 15 pF capacitors give 7.5 pF in series, leaving about 2.5 pF of stray capacitance for the 10 pF load. Verify cold starts, USB boot and operation under load. Check the 1.1 V rail during MCU load changes.

## Boot and firmware

U21 contains 2 MiB of boot flash. Set the firmware flash region to 2048 KiB at
`0x10000000`. R26 connects the BOOTSEL switch to QSPI_SS. Hold BOOTSEL while
connecting USB or pulsing RUN to enter USB boot mode. QSPI_IOVDD remains
connected to 3.3 V. The five external clock and data pins are unused.
C22 remains on the local 3.3 V supply.

## Betaflight

The schematic follows the upstream `PICO2_2350A` motor order (M1 through M4 on GP10 through GP13) and status LED (active low on GP25). The upstream target omits the gyro. The following definitions describe the SPI wiring as a starting point for a local target. Receiver UART, VBAT sensing, VTX control and gyro alignment still need firmware configuration and testing. [Upstream target](https://github.com/betaflight/config/blob/master/configs/RASP/PICO2_2350A/config.h).

```c
#define USE_GYRO
#define USE_ACC
#define USE_GYRO_SPI_ICM42688P
#define USE_ACC_SPI_ICM42688P
#define GYRO_1_SPI_INSTANCE SPI0
#define SPI0_SDI_PIN        PA16
#define GYRO_1_CS_PIN       PA17
#define SPI0_SCK_PIN        PA18
#define SPI0_SDO_PIN        PA19
#define GYRO_1_EXTI_PIN     PA8
```

Start with the gyro's internal clock and leave GP9 high impedance. U5 pin 9 defaults to INT2. Before driving a clock through R42, select CLKIN with `PIN9_FUNCTION = 0b10` in [INTF_CONFIG5](https://product.tdk.com/system/files/dam/doc/product/sensor/mortion-inertial/imu/data_sheet/ds-000347-icm-42688-p-v1.6.pdf#page=94). Follow the sensor's RTC mode and timestamp requirements when using an external clock.

Viewed from the top, the gyro +X axis points toward USB-C (forward), +Y toward the motor pads, and +Z out of the top face. Verify roll, pitch and yaw on the bench after configuring firmware alignment.

## 3D models

Open the board in KiCad and press `Alt+3` to see the assembled board. Keep [3dmodels](3dmodels) beside the project. KiCad resolves the following STEP files through `${KIPRJMOD}`.

- U21 uses the same QFN-60 body as the RP2350A. The render uses [Raspberry Pi's RP2350A model](3dmodels/rpi_rp2350a.step) from the [RP2350A Minimal KiCad R4 design](https://pip.raspberrypi.com/categories/1214-rp2350). See the [Raspberry Pi license](LICENSE-Raspberry-Pi.txt).
- J1 uses the [HRO TYPE-C-31-M-12 model](3dmodels/HRO_TYPE-C-31-M-12.step) from [Nabu Casa's Yellow 3D library](https://github.com/NabuCasa/yellow-3dshapes/blob/main/USB_C_Receptacle_HRO_TYPE-C-31-M-12.step), originally from [ai03's Type-C library](https://github.com/ai03-2725/Type-C.pretty). The local USB-C footprint stores the rotation and offset for this model.
- Q1 uses the included [SOT-523 STEP model](3dmodels/SOT-523.step) for [C20512](https://modules.easyeda.com/qAxj6KHrDKw4blvCG8QJPs7Y/3dc99d09648d4392979bbf6561129f61) from the [JLCEDA](https://lceda.cn/) / [EasyEDA Official Library](https://easyeda.com/). Leave the 3D model rotation at 0 degrees. The 180 degree adjustment applies only to the JLCPCB placement export.

## Parts and design sources

U21 uses a [local RP2350A footprint](openFC.pretty/QFN-60-1EP_7x7mm_P0.4mm_EP3.4x3.4mm_BoardVias.kicad_mod) derived from KiCad's `QFN-60-1EP_7x7mm_P0.4mm_EP3.4x3.4mm_ThermalVias`. The land pattern, mask and paste apertures are unchanged. Nine 0.30 mm GND vias on the PCB connect the two faces of pad 61 in place of the footprint's drilled pads. Move the **U21 and thermal vias** group together. The footprint alone does not include the vias.

The three `_NoSilk` footprints in `openFC.pretty` are copies of KiCad's 0402 capacitor, 0402 resistor and 1.5 mm square test pad with the decorative outlines removed. Their pad geometry is unchanged. The originals are from the [KiCad libraries](https://www.kicad.org/libraries/license/) under CC BY-SA 4.0 with the KiCad exception. After a footprint refresh, check the exported legend for 1.0 mm text height, 0.15 mm minimum strokes and 0.15 mm clearance to exposed pads.

Fitted symbols carry Manufacturer, MPN, and LCSC fields for BOM export. The RP2354A is C41378174, the ICM-42688-P is C1850418, and its MIC5319 regulator is C145388. [Raspberry Pi reference files](https://pip.raspberrypi.com/categories/1214-rp2350) and [TDK sensor documentation](https://www.invensense.tdk.com/en-us/products/6-axis/icm-42688-p).

The IMU sheet and sensor symbol adapt Masato Kubotera's SUSTAINA-OP breakout under CC BY-NC-SA 4.0. The adaptation integrates the sensor over four-wire SPI and adds a local regulator, chip-select pull-up and optional clock connection. [Original EAGLE design](https://github.com/SUSTAINA-OP/ICM-42688-P-Module) and [license](LICENSE-IMU-breakout.txt).
