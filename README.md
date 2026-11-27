# 906 TX/RX IF Switch

A KiCad project for a transmit/receive IF switching board intended for use in a 906 microwave amateur radio transverter system.

## Overview

This board provides switching and routing of IF signals between the transceiver and microwave transverter chain. The design is intended for amateur radio experimentation in the microwave amateur radio bands and forms part of a transverter system.

## Features

- RF transmit/receive switching
- PCB designed in KiCad
- Suitable for integration into amateur radio transverter projects

## Repository Contents

| File/Folder | Description |
|-------------|-------------|
| `*.kicad_pro` | KiCad project file |
| `*.kicad_sch` | Schematic |
| `*.kicad_pcb` | PCB layout |
| `footprints/` | Custom footprints (if used) |
| `symbols/` | Custom symbols (if used) |
| `3dmodels/` | Custom 3D models (if used) |
| `gerbers/` | Manufacturing outputs (optional) |

## Fabrication

Manufacturing outputs can be generated directly from KiCad using:

- Plot Gerbers
- Generate drill files
- Export assembly and pick-and-place data as required

## License

This project is released under the CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S).

## Authors

PCB by Michael Lanagan (VK4MWL)
Circuit design from Stefan VK4CSD and Ash VK4ASH

## Revision History

### v1.0
- Initial release

## Notes

This project is provided for amateur radio and educational use. Verify all PCB layouts, footprints, and RF performance before fabrication.
