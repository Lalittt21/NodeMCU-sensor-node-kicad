# NodeMCU footprint for the KiCad-only lab

Footprint: `NodeMCU_Lab:NodeMCU_ESP12E_Lab_W22.86mm`

Prepared 2026-12-07 for the user's KiCad-only exercise, using the lab guide's
22.86 mm row spacing. This is an educational layout, not a measured production
footprint. The body outline and antenna graphics are approximate.

Adapted from J. Dunmire and contributors' `NodeMCU1.0(12-E).kicad_mod`:
https://github.com/jdunmire/kicad-ESP8266
License: CC BY-SA 4.0; see ESP8266-LICENSE.md. This adaptation uses the same license.

Changes: row spacing narrowed from 27.94 to 22.86 mm; side graphics moved inward;
pad numbering and 2.54 mm pitch preserved; pads enlarged to 1.8 mm with 1.0 mm
holes; pad 1 made rectangular; pad silkscreen layer removed; labels for pins 2
and 3 corrected to RSV; courtyard and fabrication outline added; field placement
adjusted. No 3D model included. Add the antenna rule area in the PCB layout step.

Pin mapping follows the symbol used in this project: A0=1, VIN=15, D1/SCL=29,
D2/SDA=28, 3.3 V=11/16/25, GND=10/14/17/24.
