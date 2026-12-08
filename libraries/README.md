# ESP8266 library for this experiment

Source: https://github.com/jdunmire/kicad-ESP8266 (master, downloaded 2026-12-07).
License: see ESP8266-LICENSE.md.

ESP8266.lib is the original symbol library. ESP8266.kicad_sym was converted
with KiCad 10's `kicad-cli sym upgrade` and corrected during the lab:
pin 11 is a power output and pins 16/25 are passive terminals on the same 3.3 V rail.
Choose `NodeMCU_1.0_(ESP-12E)` (the name with underscores).

The original downloaded footprint, ESP8266.pretty/NodeMCU1.0(12-E).kicad_mod,
has 27.94 mm row spacing and is retained as source material, not assigned to U1.
The project uses NodeMCU_Lab.pretty/NodeMCU_ESP12E_Lab_W22.86mm.kicad_mod
for the KiCad-only lab. See NodeMCU_Lab_README.md for the adaptation details.

Wiring review needed before use: this symbol maps D1/GPIO5 to pin 29 and
D2/GPIO4 to pin 28, unlike the pin numbers in the supplied lab guide.
Follow signal names after checking symbol-to-footprint mapping.
The original legacy library uses multiple power-output pins for 3.3 V; the
modern library and project schematic include the correction described above.
