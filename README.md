# Potluck Rev A

Potluck Rev A is the first custom PCB for the Acceleration Based Pothole Detection project. It combines a BNO086 motion sensor, an ESP32-C3-MINI-1 module, and USB-C on one board. The first fabrication run is awaiting assembly and bench testing.

## Design files

- [KiCad project](Potluck_RevA.kicad_pro), [schematic](Potluck_RevA.kicad_sch), and [PCB layout](Potluck_RevA.kicad_pcb)
- [Gerber and drill archive](production/Potluck_RevA.zip)
- [KiCad bill of materials](production/bom.csv), [component positions](production/positions.csv), and [IPC-D-356 netlist](production/netlist.ipc)

Open `Potluck_RevA.kicad_pro` in KiCad 10. The schematic and board embed the placed symbols and footprints. The switch and USB-C footprint libraries are included. To restore the ESP32 in the 3D viewer, get the ESP32-C3-MINI-1 STEP model from [Espressif](https://www.espressif.com/en/products/modules/esp32-c3-series) and put it at `3dmodels/ESP32-C3-MINI-1.step` beside the KiCad project.

[Project write-up and board images](https://solstirling.com/project.html?project=potluck)
