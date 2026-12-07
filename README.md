# First PCB Design: Arduino Nano Thermocouple Carrier

My first printed circuit board, designed in KiCad in February 2024 for a hybrid rocket engine team. It is a two-layer carrier board that seats an Arduino Nano next to three Adafruit MCP9600 thermocouple amplifier breakouts on a shared I2C bus, so three thermocouples can be read from one microcontroller.

This repo is also the future home of a larger PCB project I'm starting over Christmas 2026 (see [Roadmap](#roadmap)).

![3D render of the board](pcb.png)

<!-- TODO photo: assembled board -->
<!-- TODO photo: bare board, front and back -->

## What the board does

- **A1, Arduino Nano v3.x** (`Module:Arduino_Nano` footprint) is the controller and the board's 5 V source.
- **U1, U2, U3, Adafruit MCP9600 breakouts** (custom symbol and footprint in this repo) each take one thermocouple and report temperature over I2C.
- All three breakouts share one I2C bus: breakout `SCL` goes to Nano `A4`, breakout `SDA` goes to Nano `A5`, plus common `+5V` and `GND`.
- The remaining Nano pins and breakout pins 5 to 9 are marked no-connect in the schematic.
- The board is labeled "Hybrid Engine Team".

## Board facts (from `rocket.kicad_pcb`)

| Item | Value |
| --- | --- |
| Layers | 2 copper (F.Cu, B.Cu) |
| Thickness | 1.6 mm FR4 |
| Outline | about 68.4 x 88.9 mm, rounded corners |
| Mounting holes | 3, cut on Edge.Cuts |
| Routing | 68 track segments (0.2 mm and 0.25 mm), 1 via |
| Copper pours | GND zones on front and back |
| Components | Through-hole only: 1x Arduino Nano, 3x MCP9600 breakout |

## Bill of materials

No BOM file is in the repo yet. From the schematic:

| Ref | Part | Footprint | Qty |
| --- | --- | --- | --- |
| A1 | Arduino Nano v3.x | `Module:Arduino_Nano` | 1 |
| U1, U2, U3 | Adafruit MCP9600 I2C thermocouple amplifier breakout | `Adafruit_MCP9600:Adafruit-MCP9600` (custom) | 3 |

Thermocouples, headers, and the bare PCB are not listed in the design files.

## Schematic reference

The custom footprint is based on Adafruit's published MCP9600 breakout schematic, included here:

![Adafruit MCP9600 breakout schematic](adafruit_products_MCP9600_Sch.png)

## Files

| File | What it is |
| --- | --- |
| `rocket.kicad_pro` | KiCad project, open this one |
| `rocket.kicad_sch` | Schematic |
| `rocket.kicad_pcb` | PCB layout |
| `New_Library.kicad_sym` | Custom symbol library (Adafruit-MCP9600) |
| `Adafruit-MCP9600.kicad_mod` | Custom footprint for the MCP9600 breakout |
| `pcb.png` | 3D render of the board |
| `adafruit_products_MCP9600_Sch.png` | Adafruit's MCP9600 breakout schematic, used as reference |
| `fp-lib-table`, `sym-lib-table` | Project library tables |
| `_autosave-*`, `*.lck`, `fp-info-cache`, `*.bak` | KiCad autosave, lock, and cache files (safe to ignore) |

## Tools

- KiCad 7 (file format versions 20221018 and 20230121)

## How to open it

1. Install KiCad 7 or newer.
2. Clone the repo and open `rocket.kicad_pro`.
3. If KiCad can't find the MCP9600 footprint: `fp-lib-table` points to an `Adafruit_MCP9600.pretty` folder that isn't committed. Create that folder and move `Adafruit-MCP9600.kicad_mod` into it, or re-point the library in Preferences > Manage Footprint Libraries. The footprints are also embedded in `rocket.kicad_pcb`, so the layout opens either way.

## How to manufacture

No Gerber files are committed yet. To make them:

1. Open `rocket.kicad_pcb` in the PCB Editor.
2. Run Inspect > Design Rules Checker and fix any errors.
3. File > Fabrication Outputs > Gerbers, then Generate Drill Files.
4. Zip the outputs and upload them to a board house (JLCPCB, PCBWay, OSH Park, and so on). Settings: 2 layers, 1.6 mm.

<!-- TODO: commit the generated Gerbers to gerbers/ and note the fab house and order settings used -->

## Things to double-check before the next spin

These come from reading the design files and are worth verifying against hardware:

- **I2C lines may be swapped.** On an Arduino Nano, `A4` is SDA and `A5` is SCL. Here the breakout `SCL` pad is wired to `A4` and the `SDA` pad to `A5`.
- **I2C addresses.** All three MCP9600 breakouts share one bus with no address pins wired, so each breakout needs a different address set on the module itself.
- **Footprint pin pitch.** The custom footprint's pad spacing is not a uniform 2.54 mm; check it against a real breakout's header.
- **"Hybrid Engine Team" text** is on the F.Paste layer, so it will go to the stencil rather than the silkscreen.

## Lessons learned

<!-- TODO: what worked, what I'd do differently, what broke on the first build -->

## Roadmap

- [ ] Add photos of the built board
- [ ] Commit Gerbers and a BOM
- [ ] Fix the items in "Things to double-check"
- [ ] **Christmas 2026: start a bigger PCB project in this repo** <!-- TODO: project name and one-line goal -->

## Suggested structure

As more boards land here, a layout like this would keep things tidy (not applied yet):

```
hardware/
  first-pcb-thermocouple/   KiCad project, symbols, footprints
  <next-project>/
docs/
  images/                   renders, photos, schematic PDFs
bom/                        BOM CSVs per board
gerbers/                    fab outputs per board and revision
```

## Author

Hussein Elshowaya ([@Elsh22](https://github.com/Elsh22))
