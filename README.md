# openFC

openFC is a four-layer flight controller for a 2-3S quad, designed for Rust/Embassy and a custom Betaflight configuration. Rev 0.1 is routed on both outer layers. It has an RP2350A, 16 MB of external flash, an ICM-42688-P IMU, a 5 V buck converter and USB-C. Hardware and firmware still need bench validation.

![KiCad render of openFC Rev 0.1 showing the USB-C port, RP2350A and edge pads](docs/openFC-rev-0.1.png)

## Mechanical layout

The board is 29.5 x 29.5 mm. Four 3.0 mm non-plated holes accept M2 grommets on the 25.5 x 25.5 mm [openBLS_ESC](https://github.com/leshow/openBLS_ESC) mounting pattern. The nearest edge is 0.50 mm from each hole. Check the grommets, underside component clearance and USB plug access with the intended stack. The mounting centers match the ESC, but the edge pads have different positions and pitch. Wire them individually.

USB-C marks the front of the airframe. The top silk shows the IMU axes. The status LED is on the underside beside the flash. Both inner layers carry ground. In1.Cu has a local cutout under the RP2350A switch node and inductor. In2.Cu provides a continuous ground reference there.

## Ordering from JLCPCB

These instructions cover one Rev 0.1 design with assembly on both sides. For bare boards, skip the assembly files, assembly options and assembly remarks.

### Files to upload

Regenerate the production files together after any design change. Before uploading, check that `openFC-PTH.drl` in [openFC.zip](production/openFC.zip) contains **128 holes at 0.30 mm** and no smaller drill. An export with 0.20 mm holes predates the U21 update.

Upload the ZIP for fabrication, [bom.csv](production/bom.csv) as the BOM and [positions.csv](production/positions.csv) as the CPL. The toolkit's `designators.csv` also lists unfitted parts and board features. Keep it and `netlist.ipc` for reference.

- Export fresh Gerbers from KiCad. ZIP the four copper layers, both solder masks, both silkscreens, both paste layers and Edge.Cuts with separate plated and non-plated Excellon drill files. Use a common origin for all files. Upload a single board when JLCPCB is making the panel.
- Upload the BOM and component placement list (CPL) separately. Include the LCSC part numbers in the BOM. Use millimeters and both sides for the CPL. Keep the Fabrication Toolkit's automatic translation enabled. Exclude DNP parts from **both** exports. The fitted lists should agree on 72 placements per board, 42 top and 30 bottom, with 34 distinct LCSC codes.
- R21 is intentionally unpopulated. Its pads still appear in the paste artwork. R30 is the fitted 0 ohm flash link. J24 and TP1-TP13 are bare board features.

### Order selections

| Setting | Selection |
| --- | --- |
| Board | FR-4, 4 layers, 1.6 mm, 1 design, 29.5 x 29.5 mm per board |
| Copper and stackup | Standard 4-layer stackup, 1 oz outer and 0.5 oz inner copper. No controlled impedance specified. |
| Mask, legend and finish | Green solder mask, white silkscreen and ENIG recommended for this prototype. Remove the order number if offered. |
| Minimum via hole / diameter | **0.30 / 0.50 mm** minimum. All 128 vias have a 0.30 mm drill and either a 0.50 or 0.60 mm copper diameter. |
| Via Covering | **Epoxy-Filled & Capped**. The board has vias in solder pads. |
| Castellated Holes | **Yes**, six half-holes on two edges. Leave full edge plating and gold fingers off. |
| PCB review | Enable **Confirm Production File**. |
| PCB Assembly | **Standard**, **Both Sides**. Include J1 and its four plated shell slots in the assembly review. |
| Assembly panel | Use **Panel by JLCPCB** with edge rails, tooling holes and fiducials. Request routed separation with mouse bites clear of USB-C and the castellations. Check the total assembled board count after panelization. |
| Assembly review | Enable **Confirm Parts Placement** and review both sides. |

JLCPCB lists a 70 x 70 mm minimum for Standard assembly and requires rails and fiducials. The single board is smaller. Have JLCPCB confirm the panel layout before production. See [PCB capabilities](https://jlcpcb.com/capabilities/Capabilities?type=1), [assembly capabilities](https://jlcpcb.com/capabilities/pcb-assembly-capabilities) and [panelization for assembly](https://jlcpcb.com/help/article/panelizing-your-pcb-for-assembly).

### Copy into PCB fabrication remarks

Attach the [via fill map](openFC-via-fill.svg) as a reference image with the remarks. Keep it outside the Gerber ZIP. Recheck the map and counts against the drill export if the layout changes.

```text
Epoxy-fill, planarize and copper-cap all 128 vias per board (0.30 mm drill), including the 3 x 3 array under U21 pad 61. Leave all other holes and slots open. Plate the six 1.50 mm castellations at TP1-TP6.
```

### Copy into PCB assembly remarks

```text
Keep panel tabs clear of TP1-TP6 and the J1 USB-C overhang. Omit R21 and its paste. Fit R30 (0 ohm). Align the marked end of L21 (AOTA-B201610S3R3-101-T) with the pin 1 dot (+1V1). Solder all four J1 shell tabs. Send both sides for placement review.
```

### Before approving production

1. Confirm the fill map covers all 119 routing vias and the nine thermal vias under U21. Check that the capped vias in solder pads are flat. See [via covering](https://jlcpcb.com/help/article/pcb-via-covering) and [castellated holes](https://jlcpcb.com/help/article/what-is-castellated-holes).
2. Each board should have twelve open 0.35 mm plated holes beside the castellations, four plated 0.60 mm J1 slots, three open 0.65 mm J24 holes and six castellations. The two 0.65 mm J1 locating holes and four 3.0 mm mounting holes must stay non-plated.
3. Check the top view with USB-C at the top. U1 pin 1 (GND) must be at the upper left beside its triangle. The 180 degree `FT Rotation Offset` on U1 cancels the toolkit's TSOT-23 correction, giving 0 degrees in this CPL. U21 pin 1 is at the upper left by the corner marker. The toolkit adds 90 degrees for the `QFN-` footprint prefix, so U21 should read 90 degrees in the CPL. L21's marked end faces left, toward R28. Match the component markings to the board in the placement preview.
4. Check stock, substitutions, polarity and rotations against the PCB. Inspect U21, U5, U23, U2-U4, D1, D2, X21 and the angled R42. Verify J1 faces out over the edge. Check the confirmation deadlines in the order.

## Power and interfaces

The onboard LMR51430 stage uses the 100 kOhm and 13.7 kOhm feedback divider for approximately 4.98 V. [Source BEC](https://github.com/leshow/open_BEC/tree/de728fe1d4771594abf23029f5e286a594583926) and [TI layout example](https://www.ti.com/lit/ds/symlink/lmr51430.pdf).

The TPS2116 selects the BEC or USB input. Its output feeds two regulators. U3 (TLV75533P) powers the digital 3.3 V rail, with C58 on its input and C43 on its output. U4 (MIC5319-3.3YD5-TR) powers the ICM-42688-P VDD, VDDIO and chip-select pull-up on a dedicated 3.3 V rail. Both the MCU and gyro receive power when only USB is connected. C53 decouples gyro pin 5 and C54/C55 decouple pin 8. [MIC5319 datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/500mA-uCap-Ultra-Low-Dropout-Regulator-with-High-PSRR-DS20005876B.pdf).

On the RP2350A core supply, C27 is the regulator output capacitor. C57 adds 4.7 uF alongside C30 (100 nF) at DVDD pin 23.

Connect BAT to raw pack positive and GND to ESC ground. Connect motor signals M1 through M4 to RC1 through RC4 on the ESC.

With USB-C at the top and the buttons facing you, the lower pads read `5V G TX1 RX1` for the receiver and `5V G CTRL` for the VTX. Both `G` pads are ground. The two 5 V pads have different power sources. Do not bridge them.

Use a 5 V receiver with 3.3 V UART signals. Wire TX1 (GP4) to receiver RX and RX1 (GP5) to receiver TX. The receiver 5V pad (TP7) uses the TPS2116 output (SYS_IN), so either USB or the battery can power the receiver.

The VTX 5V pad (TP11) uses the battery-powered BEC output. The VTX CTRL pad (TP13) connects to GP28 (UART0 TX) for single-wire control on compatible analog transmitters. Check that the control line is 3.3 V compatible before wiring it. TP13 connects directly to the MCU with no level shifter. Connect the analog camera directly to the external VTX. Confirm the video devices' supply ratings before connecting the 5 V rail.

GP26 (ADC0) measures raw VBAT through R44 (33 kOhm) and R45 (10 kOhm). C56 (100 nF) filters the divider midpoint. Multiply the measured ADC voltage by 4.30 for pack voltage. A fully charged 3S LiPo at 12.60 V gives 2.93 V at GP26. For an unscaled 12-bit reading, use `pack_volts = raw / 4095.0 * adc_reference_volts * 4.30`, with a nominal 3.3 V reference. Compare the reading with a meter during bring-up.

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

Use the gyro's internal clock for initial bring-up. GP9 connects through R42 to the optional CLKIN input. Viewed from the top, the gyro +X axis points toward USB-C (forward), +Y toward the motor pads, and +Z out of the top face. Verify roll, pitch and yaw on the bench after configuring firmware alignment.

## 3D models

Open the board in KiCad and press `Alt+3` to see the assembled board. Keep [3dmodels](3dmodels) beside the project. KiCad resolves these two STEP files through `${KIPRJMOD}`.

- U21 uses [Raspberry Pi's RP2350A model](3dmodels/rpi_rp2350a.step) from the [RP2350A Minimal KiCad R4 design](https://pip.raspberrypi.com/categories/1214-rp2350). See the [Raspberry Pi license](LICENSE-Raspberry-Pi.txt).
- J1 uses the [HRO TYPE-C-31-M-12 model](3dmodels/HRO_TYPE-C-31-M-12.step) from [Nabu Casa's Yellow 3D library](https://github.com/NabuCasa/yellow-3dshapes/blob/main/USB_C_Receptacle_HRO_TYPE-C-31-M-12.step), originally from [ai03's Type-C library](https://github.com/ai03-2725/Type-C.pretty). The local USB-C footprint stores the rotation and offset for this model.

## Parts and design sources

U21 uses a [local RP2350A footprint](openFC.pretty/QFN-60-1EP_7x7mm_P0.4mm_EP3.4x3.4mm_BoardVias.kicad_mod) derived from KiCad's `QFN-60-1EP_7x7mm_P0.4mm_EP3.4x3.4mm_ThermalVias`. The land pattern, mask and paste apertures are unchanged. Nine 0.30 mm GND vias on the PCB connect the two faces of pad 61 in place of the footprint's drilled pads. Move the **U21 and thermal vias** group together. The footprint alone does not include the vias.

The three `_NoSilk` footprints in `openFC.pretty` are copies of KiCad's 0402 capacitor, 0402 resistor and 1.5 mm square test pad with the decorative outlines removed. Their pad geometry is unchanged. The originals are from the [KiCad libraries](https://www.kicad.org/libraries/license/) under CC BY-SA 4.0 with the KiCad exception. After a footprint refresh, check the exported legend for 1.0 mm text height, 0.15 mm minimum strokes and 0.15 mm clearance to exposed pads.

Fitted symbols carry Manufacturer, MPN, and LCSC fields for BOM export. The RP2350A is C42411118, the ICM-42688-P is C1850418, and its MIC5319 regulator is C145388. [Raspberry Pi reference files](https://pip.raspberrypi.com/categories/1214-rp2350) and [TDK sensor documentation](https://www.invensense.tdk.com/en-us/products/6-axis/icm-42688-p).

The IMU sheet and sensor symbol adapt Masato Kubotera's SUSTAINA-OP breakout under CC BY-NC-SA 4.0. The adaptation integrates the sensor over four-wire SPI and adds a local regulator, chip-select pull-up and optional clock connection. [Original EAGLE design](https://github.com/SUSTAINA-OP/ICM-42688-P-Module) and [license](LICENSE-IMU-breakout.txt).
