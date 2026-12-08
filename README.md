# NodeMCU Sensor Node PCB

A two-layer NodeMCU ESP8266 sensor-node carrier board designed from scratch in KiCad 10 as a PCB-design lab exercise. The design includes a filtered analog input, an I2C peripheral header, external 5 V power input, and a 3.3 V power indicator.

![3D view of the sensor-node carrier board](docs/images/board-3d.png)

## Design overview

| Feature | Specification |
| --- | --- |
| Board outline | 80 x 60 mm |
| Stackup | 2 copper layers, 1.6 mm total thickness |
| Copper | 0.035 mm on each side |
| Module | NodeMCU v1.0 / ESP-12E, 30 pins |
| Lab footprint | 22.86 mm header-row spacing, 2.54 mm pin pitch |
| Signal / power tracks | 0.25 mm / 0.60 mm |
| Minimum clearance | 0.20 mm |
| Copper-to-edge clearance | 0.30 mm |
| Via size / drill | 0.80 mm / 0.40 mm |
| Ground plane | B.Cu, with thermal reliefs |
| Antenna keep-out | 25 x 15 mm, on F.Cu and B.Cu; excludes tracks, vias, and zone fills |

This is a **KiCad-only educational design**, not a fabricated or hardware-tested board. The custom NodeMCU footprint uses the lab's specified row spacing and approximate module graphics. Verify the real module and component dimensions before manufacturing. The NodeMCU module has no attached 3D model, so the renders show its carrier pads and outline rather than the module itself.

## Schematic

The complete editable schematic is [physicalsetup.kicad_sch](physicalsetup.kicad_sch).

[Open the full-resolution schematic preview](docs/images/physicalsetup.svg)

![Complete circuit schematic](docs/images/physicalsetup.svg)

### Circuit blocks

- **Power input:** J1 supplies 5 V to the NodeMCU VIN pin. C1 (100 uF) and C2 (100 nF) decouple the module's 3.3 V rail.
- **Analog sensor input:** J2 feeds A0 through R1 (10 kohm). C3 (1 uF) filters the ADC node to ground; the ideal RC corner frequency is approximately 15.9 Hz.
- **I2C header:** J3 exposes GND, 3.3 V, SCL, and SDA. R2 and R3 provide 4.7 kohm pull-ups to 3.3 V.
- **Power indicator:** R4 (330 ohm) limits the current through D1, the 3.3 V indicator LED.

### Connector pinout

| Connector | Pin 1 | Pin 2 | Pin 3 | Pin 4 |
| --- | --- | --- | --- | --- |
| J1 - power | 5 V / VIN | GND | - | - |
| J2 - analog sensor | 3.3 V | Sensor signal | GND | - |
| J3 - I2C peripheral | GND | 3.3 V | SCL | SDA |

In the bundled NodeMCU symbol, **D1/GPIO5 (SCL) is pin 29** and **D2/GPIO4 (SDA) is pin 28**. A0 is pin 1 and VIN is pin 15. Follow this symbol-to-footprint mapping when inspecting the project.

## PCB layout

![Final two-layer PCB routing and ground plane](docs/images/pcb-layout.png)

The antenna faces the left edge of the board. Decoupling capacitors sit near the module, the analog filter is grouped near A0, and the three external connectors sit along the right edge. Signal routing is on F.Cu; selected power connections use B.Cu alongside the ground plane.

<details>
<summary>Additional 3D view</summary>

![Top view of the assembled carrier components](docs/images/board-top-3d.png)

</details>

## Validation

The saved project was checked with KiCad 10.0.5 on 8 December 2026:

| Check | Result |
| --- | --- |
| Electrical Rules Check | 0 errors, 0 warnings |
| PCB Design Rules Check, after zone refill | 0 violations |
| Unconnected PCB pads | 0 |
| PCB / schematic parity | 0 issues |

Reports: [ERC](output/checks/final-erc.rpt) and [DRC](output/checks/final-drc.rpt). Reports list the configured ignored checks; a clean result applies to the enabled checks and does not establish real-world electrical performance.

## Open in KiCad

1. Clone or download the entire repository.
2. Install KiCad 10 with its standard symbol and footprint libraries.
3. Open **physicalsetup.kicad_pro** from KiCad's Project Manager.
4. Open the schematic or PCB from the project window.
5. Press **B** in the PCB Editor to refill zones, or **Alt+3** to open the 3D Viewer.

Keep `libraries/`, `sym-lib-table`, and `fp-lib-table` together with the project. The tables use `${KIPRJMOD}` paths, so the custom libraries remain portable.

## Files

| Path | Contents |
| --- | --- |
| `physicalsetup.kicad_pro` | Project settings and design rules |
| `physicalsetup.kicad_sch` | Editable schematic |
| `physicalsetup.kicad_pcb` | Routed PCB and filled ground zone |
| `libraries/ESP8266.kicad_sym` | Project NodeMCU symbol library |
| `libraries/NodeMCU_Lab.pretty/` | Custom 22.86 mm NodeMCU footprint |
| `docs/images/` | Selected screenshots and schematic preview |
| `docs/bom.csv` | Component list |
| `output/checks/` | Final ERC and DRC reports |

## Library attribution

The ESP8266 library and adapted NodeMCU footprint originate from [J. Dunmire and contributors' kicad-ESP8266 library](https://github.com/jdunmire/kicad-ESP8266), licensed under **CC BY-SA 4.0**. Modifications and retained source files are documented in [libraries/README.md](libraries/README.md) and [NodeMCU_Lab_README.md](libraries/NodeMCU_Lab_README.md). See the included [library license](libraries/ESP8266-LICENSE.md).
