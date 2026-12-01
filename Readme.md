# LED-BoX: 8x8x8 Audio-Reactive LED Cube

![Full 3D Render](images/CAD1.png)
![Full 3D Render](images/CAD2.png)

LED-BoX is an 8x8x8 LED cube (512 LEDs) run by an ESP32-WROOM-32. It can listen to the sound in a room through an INMP441 microphone and turn it into patterns on the cube. The plan is to also let it take music over Bluetooth and react to that instead.
I built the circuit around shift registers so the ESP32 only needs a few pins to control all 512 LEDs. Everything below explains how the hardware is put together and how to build the cube yourself.

##  Collaboration & Attribution

I built this with my friend **Mr. Chronos** (https://github.com/Chronos-03/LED-box). We worked side by side on our own projects, that's why our files look so similar.

---

## How the schematic is organised
I made the schematic in KiCad and split it into 9 sheets so it doesn't turn into one giant mess.
 - Sheets 1 to 8 are the LED layers, Layer 0 to Layer 7. Each sheet has 64 LEDs in an 8x8 grid.
 - Sheet 9 is the main board: the ESP32, the shift registers, the layer transistors, the microphone and the power input.

The wiring follows the usual LED cube idea:
 - On each layer, all 64 anodes are joined together. These nets are named L0_A to L7_A.
 - The cathodes run straight up through all 8 layers. Each (X, Y) position gets its own column, named COL_00 to COL_77. That gives 64 columns.

So to light one LED, you switch on its layer and pull its column low.

![Hierarchical Schematics](images/Root.png)
![LED Schematics](images/LED%20sheet.png)
![MCU Schematics](images/MainSheet.png)

## Driving 512 LEDs with one SPI bus
The cube needs 64 column lines plus 8 layer lines, which is 72 outputs. The ESP32 doesn't have that many pins, so I chained nine 74HC595 shift registers (U1 to U9) together. Together they work as one 72-bit register that the ESP32 fills over SPI.
The data goes into U1 on pin 14 (SER, fed from SPI_MOSI). Each chip then passes its overflow from pin 9 (QH) to pin 14 (SER) of the next one. These links are named DOUT_1 to DOUT_8. Then:
   - U1 to U8 control the 64 columns. Each output goes through a 220Ω resistor (R1 to R64) to the LED cathode, and the LED lights when that output goes low.
   - U9 controls the 8 layers.
One full layer can pull close to 1A when everything is on, and a 74HC595 pin can't supply that. So U9 doesn't drive the layers directly. Each U9 output goes through a 1kΩ resistor (R65 to R72) to the base of a TIP127 PNP transistor (Q1 to Q8). The TIP127 sits on the +5V side: its emitter (pin 3) is on +5V and its collector (pin 2) goes to the layer. When U9 pulls the base (pin 1) low, the transistor conducts and that layer gets power. A 10kΩ pull-up (R73 to R80) on each base keeps the transistor properly off between scans, so the layers don't ghost.

little details:
- Every 74HC595 has a 100nF capacitor (C1 to C9) right next to its power pins.
- SPI_OE has a 10kΩ pull-up (R81), so all outputs stay off while the ESP32 is booting.

![Shift Registers and Layer Drivers](images/Controlling%20IC.png)
![Shift Registers and Layer Drivers](images/Row.png)

## Microphone
For sound input I used an INMP441 omnidirectional I2S MEMS microphone module (J1). I picked a digital one because it skips the analog mic amplifier stage and the noise that can come with it.
It runs from the ESP32's 3.3V pin to keep LED switching noise out of the audio. The L/R pin goes to GND so it reads as the left channel. It connects to the ESP32 over three lines: I2S_WS, I2S_SCK and I2S_SD.
The idea is for the ESP32 to run an FFT on the samples and split the sound into bass, mids and highs, and then use those to drive the animations.

![Microphone Schematic](images/mic.png)

## Power
The cube runs from a 5V 5A SMPS adapter connected to a 2-pin screw terminal (J2).
The cube uses 1:8 multiplexing: the LEDs are scanned one layer at a time, so only 64 LEDs are on at any moment, and the scan is fast enough that your eye sees all the layers lit. That keeps the real current somewhere around 1 to 1.3A, so the 5A adapter has more than three times the headroom it needs.
Two 1000µF 16V capacitors (C10 and C11) sit in parallel right at the input. They soak up the sudden current jumps when the cube flashes bright, so the 5V rail doesn't dip and reset the ESP32.

![Power Input Circuit](images/POWER.png)

## ESP32
I used an ESP32-DevKitC (38-pin, dual-core 240 MHz) as U10. It takes 5V from the main rail and gives out the 3.3V that the microphone uses.
- SPI (SPI_MOSI, SPI_CLK, SPI_LATCH, and the active-low SPI_OE) sends the 72-bit frame buffers to the shift registers.
- I2S (I2S_SD, I2S_SCK, I2S_WS) reads the microphone.
- Bluetooth is the built-in one, planned for the music mode.
I want to keep the display refresh on one core and the audio work on the other, so the cube doesn't flicker while the FFT is running. This isn't tested yet.

![ESP32 Schematic](images/esp.png)

## How to build it
1. **Make the 8 layers**. Solder 8 LED grids of 8x8 as in the schematic. Use 20 SWG brass or copper wire to join the LEDs and to hold the layers together.
2. **Build the controller**. Solder all the electronics on a dot PCB or perfboard.
3. **Place the first layer**. Print the holding plate. Set the first LED layer on it. It becomes the base that the cube is built up from, and it gets glued to the main body later. The plate has thin holes for the vertical wires, so pass them through as you stack the layers. ![Support Plate](images/support.png)
4. **Close it up**. Pass the wires through the holes in the main body and glue the holding plate in place. Solder the connections to the dot board. Finally, close the box from the bottom with glue. 
![Main Body](images/main.png)
![Main Body](images/main2.png)
![Body Cover](images/Bottom.png)

## Firmware
The firmware is written but not tested. I haven't finished the hardware yet, so nothing has been run on a real cube. Once it's built, I'll test it and fix whatever doesn't work.

---

## Bill of Materials (BOM)

| Part | Description / Role | Qty | Unit Price | Total | Vendor | Link |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| ESP32 | esp32 | 1 | $4.87 | $4.87 | robu.in |https://robu.in/product/esp32-38pin-development-board-wifibluetooth-ultra-low-power-consumption-dual-core/ |
| LEDs | leds | 26 | $0.25 | $6.50 | makerbazaar.in |https://makerbazar.in/products/5mm-round-top-clear-diffused-type?variant=46269726884080 |
| 74HC595 | ic | 9 | $0.21 | $1.89 | robu.in | https://robu.in/product/74hc595-8-bit-serial-to-parallel-shift-register-ic-74595-ic-dip-16-package/|
| TIP127 | transistor | 8 | $0.21 | $1.68 | robu.in | https://robu.in/product/tip127-darlington-pnp-transistor-pack-of-4/?gad_source=1&gad_campaignid=17427802703&gbraid=0AAAAADvLFWeEif2PxDd9X6KERBTEszHlc&gclid=CjwKCAjwxpvXBhASEiwAue4B4QTjU6Q__Jrcg8hxgxZnwVVxW4kYnSmKj9aE73KjG7yCbxZKcKw7bhoCLwQQAvD_BwE|
| INMP441 MEMS | mic | 1 | $1.52 | $1.52 | robu.in |https://robu.in/product/inmp441-mems-high-precision-omnidirectional-microphone-module-i2s/ |
| 5V 5A Adapter | 25W SMPS Power Supply | 1 | $4.55 | $4.55 | quartz | https://quartzcomponents.com/products/5v-5a-power-supply-charger-25w-smps-adapter|
| Dot / Vero Board | Prototyping & Soldering Board | 1 | $0.42 | $0.42 | makerbazaar |https://makerbazar.in/products/general-purpose-solderable-vero-board?variant=48251196834032 |
| 220Ω Resistor | Column Current Limiting Resistors | 64 | $0.01 | $0.64 | robu.in |https://robu.in/product/1-month-warranty-1209/ |
| 1kΩ Resistor | Transistor Base Resistors | 8 | $0.01 | $0.08 | robu.in |https://robu.in/product/1k-ohm-1w-metal-film-resistor-pack-of-40/ |
| Screw Terminal | 2-Pin 5.08mm Power Input | 1 | $0.11 | $0.11 | robu.in |https://robu.in/product/kf301-2-pin-5-08mm-pitch-plug-in-screw-terminal-block-connector-pack-of-5/ |
| 1000µF 16V Cap | Bulk Power Filtering Capacitors | 2 | $0.01 | $0.02 | robu.in |https://robu.in/product/hy1c102m100170cd288-hyncdz-1000uf-16v-65m%cf%89100khz-%c2%b120-1-35a100khz-plugind10xl17mm-aluminum-electrolytic-capacitors-leaded-rohs/ |
| 100nF Capacitor | IC Decoupling Ceramic Capacitors | 10 | $0.01 | $0.10 | robu.in |https://robu.in/product/100nf-50v-disc-capacitor/ |
| 10kΩ Resistor | SPI_OE Pull-Up Resistor | 1 | $0.01 | $0.01 | robu.in |https://robu.in/product/10k-ohm-0-25w-metal-film-resistor-pack-of-100/ |
| 3D Printed Case | Base Enclosure for Electronics | 1 | $10.00 | $10.00 | Printing Legion |https://printlegion.hackclub.com/ |
| **Tax & Shipping** | For the whole order | - | - | $0.00 | - | |
| **Total** | | | | **$32.39** | | |
