# openFC

Four-layer flight controller for a 2-3S quad using Rust and Embassy. The schematic includes the 5 V buck, USB-C power mux, RP2350A with external flash, and ICM-42688-P. The BEC is routed. The MCU, USB circuitry and IMU still need PCB placement and routing.

## Mechanical layout

The starter outline is 29.5 x 29.5 mm with four 2.0 mm holes on 25.5 mm centers, taken from openBLS_ESC. Check the actual stack fasteners, grommets, and USB plug clearance before ordering.

Place the IMU near the center and mark its orientation relative to the airframe. Keep it away from mounting stress, the buck inductor, and the switch node. Group the MCU with its flash, crystal, core supply, and decoupling. Put USB and SWD where they remain accessible with the ESC underneath. Reserve layer 2 for a continuous ground plane. Keep the fast signals on the adjacent top layer where practical.

## Power and interfaces

The onboard LMR51430 stage uses the 100 kOhm and 13.7 kOhm feedback divider for approximately 4.98 V. Give the input capacitor a short path to VIN and GND, minimize switch-node area, and sense the output at the output capacitor. [Source BEC](https://github.com/leshow/open_BEC/tree/de728fe1d4771594abf23029f5e286a594583926) and [TI layout example](https://www.ti.com/lit/ds/symlink/lmr51430.pdf).

The TPS2116 selects the BEC or USB input. Its output feeds two regulators. U3 powers the digital 3.3 V rail. U4 (MIC5319-3.3YD5-TR) powers the ICM-42688-P VDD, VDDIO and chip-select pull-up on a dedicated 3.3 V rail. Both the MCU and gyro receive power when only USB is connected. Place C53 at gyro pin 5 and C54/C55 at pin 8. [MIC5319 datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/500mA-uCap-Ultra-Low-Dropout-Regulator-with-High-PSRR-DS20005876B.pdf).

Connect motor signals M1 through M4 to RC1 through RC4 on the ESC. UART1 is reserved for a receiver, with TX on GP4 and RX on GP5. Receiver pads are pending. For v1, the analog camera connects directly to the external VTX. Confirm the video devices' supply ratings before connecting the 5 V rail.

## Betaflight

The schematic follows the upstream `PICO2_2350A` motor order (M1 through M4 on GP10 through GP13) and status LED (active low on GP25). The upstream target omits the gyro. Add the following definitions to a local copy of its target configuration to describe the openFC wiring. [Upstream target](https://github.com/betaflight/config/blob/master/configs/RASP/PICO2_2350A/config.h).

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

Use the gyro's internal clock for initial bring-up. GP9 connects through R42 to the optional CLKIN input. Set gyro alignment after PCB placement and verify roll, pitch and yaw on the bench.

## Parts and design sources

Fitted symbols carry Manufacturer, MPN, and LCSC fields for BOM export. The RP2350A is C42411118, the ICM-42688-P is C1850418, and its MIC5319 regulator is C145388. [Raspberry Pi reference files](https://pip.raspberrypi.com/categories/1214-rp2350) and [TDK sensor documentation](https://www.invensense.tdk.com/en-us/products/6-axis/icm-42688-p).

The IMU sheet and sensor symbol adapt Masato Kubotera's SUSTAINA-OP breakout under CC BY-NC-SA 4.0. The adaptation integrates the sensor over four-wire SPI and adds a local regulator, chip-select pull-up and optional clock connection. [Original EAGLE design](https://github.com/SUSTAINA-OP/ICM-42688-P-Module) and [license](LICENSE-IMU-breakout.txt).
