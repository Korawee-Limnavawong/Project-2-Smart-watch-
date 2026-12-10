# ESP32-S3 E-Paper Biometric Smartwatch

A one-button smartwatch with a 1.54" e-paper screen and a wrist heart-rate / SpO₂ sensor, on a custom
32 × 50 mm two-layer PCB. Built for the Electronic Lab course (Laboratory Project 2).

<p align="center">
  <img width="300" alt="render_top_v2" src="https://github.com/user-attachments/assets/036470cd-780a-4fd0-a4f2-fc6789d6ea0d" />

  <img src="KiCad_project2/render_bottom_v5.png" width="300" alt="PCB bottom render">
</p>

<p align="center"><img src="firmware/screen_preview.png" width="460" alt="Watch screens"><br>
<sub>Screen previews (rendered from the firmware's drawing code, v1 layout, example values)</sub></p>

## Features

- **Clock** with a 7-segment face, synced over Wi-Fi (NTP, UTC+7) in the background
- **Heart rate and SpO₂** from a MAX30102 on the underside of the board, so it reads from the wrist (8 s scan)
- **One button** for everything: click, triple-click, hold and long-hold each do something different
- **E-paper**: the image stays without power; minute ticks use fast partial refreshes, screen changes use full refreshes (no ghosting)
- **Deep sleep** with a moon "sleeping" screen, and wake on button press
- **RTC drift measurement**: each sync measures how far the ESP32-S3's internal clock drifted (s/day)
- **Hidden coin-flip game** (triple-click) using the ESP32-S3's hardware random number generator
- **SPICE simulation report** covering the analog side of the design (button debounce, power rail, I2C, SPI)

## Hardware

Bill of materials, same items and order as [`Smartwatch_Design_Files/BOM/BOM.xlsx`](Smartwatch_Design_Files/BOM/BOM.xlsx):

| # | Ref | Qty | Part | Value | Role in the watch | Price (THB) |
|---|---|---|---|---|---|--:|
| 1 | U1 | 1 | ESP32-S3 Super Mini development board | – | Main controller: dual-core 240 MHz, Wi-Fi; its on-board regulator makes 3.3 V | 192 |
| 2 | E-paper-display1 | 1 | diymore 1.54" 200 × 200 e-paper module | – | Display, SPI (SSD1681). GxEPD2 driver: `GxEPD2_154_GDEY0154D67` | 275 |
| 3 | MAX30102-MODULE1 | 1 | GY-30102 (MAX30102) pulse oximeter module | – | Heart rate / SpO₂, I2C; on the bottom layer, facing the wrist | 100 |
| 4 | C1, C2, C3 | 3 | Ceramic capacitor, 0805 | 100 nF | C1, C2: supply decoupling at the e-paper and the MAX30102. C3: button debounce | 6 |
| 5 | R1 | 1 | Resistor, 0805 | 10 kΩ | Button pull-up; with C3 gives τ = R1·C3 = 1 ms | 1 |
| 6 | SW1 | 1 | Push button | – | The only button, active LOW on GPIO 2 | 3 |
| 7 | – | 1 | Printed circuit board, rev 2 | 32 × 50 mm, 2-layer, 1.6 mm | Made by JLCPCB from the files in `KiCad_project2/fab/` | 121.36 |
| 8 | – | 1 | LiPo battery 402030 | 3.7 V, 250 mAh | Soldered to the Super Mini's battery pads | 72 |
| 9 | – | 1 | Slide switch | – | Power ON/OFF, in series with the battery | 5 |
| 10 | – | 2 | Brass rod | Ø2.0 mm, 6 per pack | Mounting, through the board's Ø2.2 mm holes | 189 |
| 11 | – | 1 | 3D-printed case | – | Printed by CraftLabs3D | 100 |
| 12 | – | 1 | Watch band | – | – | 80 |
| **Total** | | |  | | | **1,144.36** |

### Connection

| Signal | GPIO |
|---|---|
| E-paper SCK / MOSI / CS / DC / RES / BUSY | 12 / 11 / 10 / 9 / 8 / 7 |
| MAX30102 SDA / SCL | 5 / 6 (INT not connected; the firmware polls the FIFO) |
| Button SW1 | 2 (RTC GPIO, used for deep-sleep wake) |
<img width="747" height="323" alt="image" src="https://github.com/user-attachments/assets/06975bff-8e0f-4767-b448-0c7ee16a24c7" />

### PCB design

- 32 × 50 mm, 2 layers, 1.6 mm FR-4. Top layer is a 3V3 pour and bottom layer a GND pour
- Four M2 mounting holes lined up with the display module
- ERC 0 errors, DRC 0 errors, schematic/PCB parity clean
- Made in **KiCad 10**: the project is in [`KiCad_project2/`](KiCad_project2/), and JLCPCB-ready Gerbers and drill files are in
  [`KiCad_project2/fab/`](KiCad_project2/fab/)
- Schematic, layout, BOM and design notes (PDF): [`KiCad_project2/deliverables/`](KiCad_project2/deliverables/)</p>
Top Layer</p>
<img width="300" alt="render_top_v5" src="https://github.com/user-attachments/assets/18c15a2f-d2bd-4cd3-87dd-448bad854df9" /></p>
Bottom Layer</p>
<img width="300" alt="render_bottom_v5" src="https://github.com/user-attachments/assets/f00a32eb-eab7-4176-9b8e-b5ca96084232" /></p>


## Firmware

Arduino sketches are in [`firmware/`](firmware/); see [`firmware/README.md`](firmware/README.md) for the full guide.

| Sketch | Purpose |
|---|---|
| `Stage1_HardwareCheck` | Flash this first: tests the e-paper (incl. BUSY line), scans I2C for the sensor (`0x57`), counts button presses |
| `Smartwatch_v2` | The watch (FW 2.1) |

### Quick start

1. **Arduino IDE**: install the *esp32 by Espressif* board package and choose **ESP32S3 Dev Module** with
   **USB CDC On Boot: Enabled**.
2. **Libraries** (Library Manager): `GxEPD2`, `Adafruit GFX Library`, `SparkFun MAX3010x Pulse and Proximity Sensor Library`.
   Known-good versions are zipped in [`libraries/`](libraries/).
3. **Wi-Fi**: copy `firmware/Smartwatch_v2/secrets.example.h` to `secrets.h` in the same folder and fill in your
   network. The ESP32 only does **2.4 GHz**, so set a phone hotspot to 2.4 GHz. `secrets.h` is in `.gitignore`.
4. Flash `Smartwatch_v2`. If the upload hangs at "Connecting...": hold **BOOT**, tap **RST**, release BOOT, upload, then tap RST.

### Controls

| Button (GPIO 2) | Action |
|---|---|
| Click (< 0.8 s) | Next screen: CLOCK → VITALS → SYSTEM |
| 3 quick clicks | Coin-flip easter egg (click = flip, hold = exit) |
| Hold 0.8–4 s | CLOCK / VITALS: 8 s wrist scan · SYSTEM: sync time now |
| Hold ≥ 4 s | STANDBY badge → release → moon screen → deep sleep (press to wake) |

## SPICE simulation

[`spice_sim/`](spice_sim/) checks the analog behaviour of the design in ngspice (the engine bundled with KiCad 10)
against the design targets. The full write-up, with models, hand calculations, plots and limitations, is
[`spice_sim/SPICE_Simulation_Report.pdf`](spice_sim/SPICE_Simulation_Report.pdf).

| Simulation | Result |
|---|---|
| Button debounce (SW1, R1, C3) | One clean edge per press and per release (12 edges without C3); release detected 1.13 ms after the last bounce |
| 3.3 V rail (battery → regulator → C1/C2) | In spec at normal battery voltage. A Wi-Fi burst with the cell below ~3.43 V drops 3V3 under 3.0 V |
| I2C to the MAX30102 | 72 ns rise time against a 300 ns limit at 400 kHz |
| E-paper SPI clock (76 mm track) | No double clocking; ±0.8 V overshoot at default drive, removed by a weaker GPIO drive setting |

<p align="center">
  <img src="spice_sim/figures/btn_release.svg" width="560" alt="Button release with and without C3">
</p>

To re-run (Windows, KiCad 10 installed, Python with numpy):

```bash
cd spice_sim
python run_all.py   # runs every netlist, writes figures/ and results.json (~5 s)
python report.py    # rebuilds the HTML/PDF report (uses Microsoft Edge to print the PDF)
```

The netlists (`*.cir`, `power_rail.lib`) are plain SPICE and also open in LTspice.

## Repository layout

```
├── firmware/                  Arduino sketches (Stage 1 hardware check, Smartwatch v2)
├── libraries/                 Known-good library versions (zip)
├── KiCad_project2/            KiCad 10 project (schematic, PCB, custom symbols/footprints)
│   ├── fab/                   Gerbers + drill files for JLCPCB
│   └── deliverables/          Schematic, PCB layout, BOM, design notes
├── Smartwatch_Design_Files/   Submission bundle (BOM, DRC, ERC, Gerber, drill, docs)
├── spice_sim/                 SPICE netlists, simulation runner, figures, report
└── addon/                     Original project brief and assignment notes
```

## Lessons learned

### Designing the custom PCB

This was the first board we designed ourselves: the breadboard prototype had to shrink to 32 × 50 mm and fit behind
the display, with the sensor touching the skin.

- **Measure the real modules before drawing footprints.** We measured the display module's mounting holes with
  calipers (Ø2 mm holes, 1.4 / 1.1 / 1.3 mm from the edges) and placed the board holes from those numbers. We also
  checked every module's pin order against the part in hand, because online listings and library symbols don't always match.
- **Placement follows the body.** The MAX30102 sits on the bottom layer so it presses against the wrist. Every SMD part is on
  that side too, so only one side needs hand SMD soldering, and the 0805 hand-solder footprints leave room for an iron.
- **Let the manufacturer's rules set the numbers.** Power tracks are 20 mil and signal tracks 16 mil (20 mil failed clearance on
  7 of 9 nets), checked against JLCPCB's published limits. Full 3V3 and GND pours give low supply impedance and short return paths.
- **An autorouter is a starting point, not the finish.** Freerouting finished the board with a single via, but some tracks came
  back at the wrong width and had to be fixed by hand.
- **Re-run checks after every change.** ERC, DRC and schematic/PCB parity all ended at 0 errors, and the Gerbers were
  re-exported after the last edit. Stale fabrication files are an easy, expensive mistake.

### Breadboard bring-up

- **Never wire a button straight to VCC.** Our first button was also wired to 3V3, so the pin was stuck HIGH and every press
  shorted 3V3 to GND. The correct wiring is GPIO → button → GND, with a pull-up resistor (R1, or the internal pull-up) doing the
  pulling. A resistor limits the current; a wire doesn't.
- **4-leg tactile switches have their legs connected in pairs.** Using diagonal legs guarantees the signal goes through the switch
  instead of through a pair that is always connected.
- **An I2C scan that finds a "device" at almost every address is a wiring fault.** Ours answered from 0x03 upwards because SDA
  was stuck LOW through unsoldered header pins. A good bus shows only the MAX30102 at `0x57` (part ID `0x15`).
- **Keep project paths ASCII-only.** A folder name in Thai broke the Arduino library includes ("GxEPD2_BW.h: No such file");
  moving the project to a plain ASCII path fixed it.

### Display and firmware

- **The exact display driver matters.** `GxEPD2_154_D67` drove the same-size panel, but the image looked faded and blurry;
  `GxEPD2_154_GDEY0154D67` matches this panel and is sharp. Panels that look identical can need different settings.
- **E-paper is bistable.** It keeps its image with the power off and only draws current while refreshing, which is great for
  battery life. It also means a sleeping watch kept showing a frozen, wrong time, which is why it now draws a moon screen before deep sleep.
- **Partial refreshes leave ghosts.** Partial refresh only changes the pixels that differ, so switching to a whole new layout left
  marks of the old one. Screen changes now use a full refresh, and minute ticks stay fast partial refreshes.
- **No crystal, no accurate clock.** The Super Mini has no 32 kHz crystal, so its internal RTC drifts. The firmware measures the
  drift (s/day) at each Wi-Fi sync instead of assuming it.

### Simulation

- **SPICE caught what hand calculations skipped.** The ESP32's internal pull-up sits in parallel with R1, so the real debounce time
  constant is 0.82 ms, not 1 ms. The weak point of the power path turned out to be regulator headroom at low battery, not decoupling.

## Disclaimer

Wrist SpO₂ and heart rate from reflective PPG are estimates for a lab demo, **not medical readings**.

## Acknowledgements

[GxEPD2](https://github.com/ZinggJM/GxEPD2) · [Adafruit GFX](https://github.com/adafruit/Adafruit-GFX-Library) ·
[SparkFun MAX3010x](https://github.com/sparkfun/SparkFun_MAX3010x_Sensor_Library) · [ngspice](https://ngspice.sourceforge.io/) · [KiCad](https://www.kicad.org/)
