# openFC

Four-layer flight controller for a 2-3S quad using Rust and Embassy. The current KiCad files contain the fixed 5 V buck schematic, its ten placed components, and the stack mounting pattern. The remaining blocks have placement labels on the Drawings layer. Copper routing and flight-controller wiring are pending.

## Mechanical layout

The starter outline is 29.5 x 29.5 mm with four 2.0 mm holes on 25.5 mm centers, taken from openBLS_ESC. Check the actual stack fasteners, grommets, and USB plug clearance before ordering.

Place the IMU near the center and mark its orientation relative to the airframe. Keep it away from mounting stress, the buck inductor, and the switch node. Group the MCU with its flash, crystal, core supply, and decoupling. Put USB and SWD where they remain accessible with the ESC underneath. Reserve layer 2 for a continuous ground plane. Keep the fast signals on the adjacent top layer where practical.

## Power and interfaces

The onboard LMR51430 stage uses the 100 kOhm and 13.7 kOhm feedback divider for approximately 4.98 V. Give the input capacitor a short path to VIN and GND, minimize switch-node area, and sense the output at the output capacitor. [Source BEC](https://github.com/leshow/open_BEC/tree/de728fe1d4771594abf23029f5e286a594583926) and [TI layout example](https://www.ti.com/lit/ds/symlink/lmr51430.pdf).

The next schematic blocks are the 3.3 V supply, USB power isolation, RP2350A support circuitry, and the IMU on SPI with a data-ready signal. Map the four DShot300 signals to RC1 through RC4 on the ESC. Reserve a receiver UART. For v1, the analog camera connects directly to the external VTX. Confirm the video devices' supply ratings before connecting the 5 V rail.

## Parts

Fitted symbols carry Manufacturer, MPN, and LCSC fields for BOM export. The planned MCU is Raspberry Pi RP2350A, LCSC C42411118. The planned IMU is TDK InvenSense ICM-42688-P, LCSC C1850418. [MCU listing](https://www.lcsc.com/product-detail/C42411118.html) and [IMU listing](https://www.lcsc.com/product-detail/C1850418.html).

Use the manufacturer's minimal design for the MCU and the four-wire SPI application circuit and mounting guidance for the IMU. Match the tested firmware pin assignments and sensor axis transform when completing these blocks. [Raspberry Pi reference files](https://pip.raspberrypi.com/categories/1214-rp2350) and [TDK reference files](https://www.invensense.tdk.com/en-us/products/6-axis/icm-42688-p).
