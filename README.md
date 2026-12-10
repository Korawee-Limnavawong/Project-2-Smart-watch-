# ESP32-S3 E-Paper Biometric Smartwatch

A one-button smartwatch with a 1.54" e-paper screen and a wrist heart-rate / SpO₂ sensor, on a custom
32 × 50 mm two-layer PCB. Built for the Electronic Lab course (Laboratory Project 2).

<p align="center">
  <img src="KiCad_project2/render_top_v5.png" width="300" alt="PCB top render">
  &nbsp;&nbsp;
  <img src="KiCad_project2/render_bottom_v5.png" width="300" alt="PCB bottom render">
</p>

<p align="center"><img src="firmware/screen_preview.png" width="460" alt="Watch screens"><br>
<sub>Screen previews (rendered from the firmware's drawing code, v1 layout, example values)</sub></p>

## Features

- **Clock** with a 7-segment face and a Pip-Boy style footer, synced over Wi-Fi (NTP, UTC+7) in the background
- **Heart rate and SpO₂** from a MAX30102 on the underside of the board, so it reads from the wrist (8 s scan)
- **One button** for everything: click, triple-click, hold and long-hold each do something different
- **E-paper**: the image stays without power; minute ticks use fast partial refreshes, screen changes use full refreshes (no ghosting)
- **Deep sleep** with a moon "sleeping" screen, and wake on button press
- **RTC drift measurement**: each sync measures how far the ESP32-S3's internal clock drifted (s/day)
- **Hidden coin-flip game** (triple-click) using the ESP32-S3's hardware random number generator
- **SPICE simulation report** covering the analog side of the design (button debounce, power rail, I2C, SPI)

## Hardware

| Part | Notes |
|---|---|
| ESP32-S3 Super Mini | Dual-core 240 MHz, Wi-Fi; its on-board regulator makes 3.3 V |
| diymore 1.54" e-paper, 200 × 200 | SSD1681 controller, SPI. GxEPD2 driver: `GxEPD2_154_GDEY0154D67` |
| GY-30102 (MAX30102) | Pulse oximeter, I2C; mounted on the bottom layer, facing the wrist |
| SW1 push button | Active LOW, with an R1 = 10 kΩ pull-up and C3 = 100 nF hardware debounce (τ = 1 ms) |
| C1, C2 | 100 nF decoupling at the e-paper and the MAX30102 |
| 3.7 V LiPo + slide switch | On the Super Mini's battery pads |

### Pinout (fixed in copper)

| Signal | GPIO |
|---|---|
| E-paper SCK / MOSI / CS / DC / RES / BUSY | 12 / 11 / 10 / 9 / 8 / 7 |
| MAX30102 SDA / SCL | 5 / 6 (INT not connected; the firmware polls the FIFO) |
| Button SW1 | 2 (RTC GPIO, used for deep-sleep wake) |

### PCB (rev 2)

- 32 × 50 mm, 2 layers, 1.6 mm FR-4. Top layer is a 3V3 pour and bottom layer a GND pour
- Four M2 mounting holes lined up with the display module
- ERC 0 errors, DRC 0 errors, schematic/PCB parity clean
- Made in **KiCad 10**: the project is in [`KiCad_project2/`](KiCad_project2/), and JLCPCB-ready Gerbers and drill files are in
  [`KiCad_project2/fab/`](KiCad_project2/fab/)
- Schematic, layout, BOM and design notes (PDF): [`KiCad_project2/deliverables/`](KiCad_project2/deliverables/)

<p align="center"><img src="spice_sim/figures/kicad_schematic.svg" width="720" alt="Schematic"></p>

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

> Keep the project path ASCII-only. A path with non-ASCII characters (e.g. a localized `Documents` folder) can
> break library includes ("GxEPD2_BW.h: No such file").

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

- **Never wire a button straight to VCC.** On the breadboard it held the pin HIGH, and pressing the button shorted 3V3 to
  GND. Wire GPIO → button → GND, with a pull-up resistor (or the internal pull-up) doing the pulling.
- **4-leg tactile switches:** use diagonal legs, so you are sure to go through the switch.
- **Pick the exact e-paper driver.** `GxEPD2_154_D67` looked faded and blurry on this panel; `GxEPD2_154_GDEY0154D67` is sharp.
- **I2C "devices" everywhere in a scan** (0x03, 0x04, ...) means SDA is stuck LOW, usually from an unsoldered header.
- **E-paper is bistable:** it keeps its image with the power off and only draws current while refreshing.
- **No 32 kHz crystal** on the Super Mini, so the internal RTC drifts noticeably. The firmware measures it at each sync.

## Disclaimer

Wrist SpO₂ and heart rate from reflective PPG are estimates for a lab demo, **not medical readings**.

## Acknowledgements

[GxEPD2](https://github.com/ZinggJM/GxEPD2) · [Adafruit GFX](https://github.com/adafruit/Adafruit-GFX-Library) ·
[SparkFun MAX3010x](https://github.com/sparkfun/SparkFun_MAX3010x_Sensor_Library) · [ngspice](https://ngspice.sourceforge.io/) · [KiCad](https://www.kicad.org/)
