# ESP32-C3 SuperMini HW-466AB KiCad Library
Custom KiCad symbol and through-hole footprint library for the **ESP32-C3 SuperMini HW-466AB development board**.

## Board Information
The ESP32-C3 Super Mini Development Board (HW-466AB) is an ultra-compact WiFi + Bluetooth 5 (LE) development board based on the **ESP32-C3 RISC-V MCU**. Designed for IoT, automation, wearable tech, and compact embedded systems, it provides powerful wireless connectivity in a tiny footprint. With low-power operation, abundant GPIOs, USB programming, and support for ESP-IDF / Arduino, it is ideal for makers, engineers, and IoT product developers.

![Elecrow ESP32-C3 SuperMini](ESP32-C3SuperMini-HW-466AB.jpg)

## Pin map
| Pad | Left row, top to bottom | Pad | Right row, top to bottom |
|---:|---|---:|---|
| 1 | GPIO5 | 9 | 5V |
| 2 | GPIO6 | 10 | GND |
| 3 | GPIO7 | 11 | 3.3V |
| 4 | GPIO8 | 12 | GPIO4 |
| 5 | GPIO9 | 13 | GPIO3 |
| 6 | GPIO10 | 14 | GPIO2 |
| 7 | GPIO20 | 15 | GPIO1 |
| 8 | GPIO21 | 16 | GPIO0 |

## Installation

1. Keep the `ESP32-C3-SuperMini_HW-466AB.kicad_sym` file, the `ESP32-C3-SuperMini_HW-466AB.pretty` footprint folder, and the `ESP32-C3-SuperMini_HW-466AB.3dshapes` model folder together.
2. In KiCad, open **Preferences → Configure Paths**. Add `HW466AB_KICAD_LIB` and set it to the absolute path of the folder containing this README. KiCad uses this variable to locate the STEP model.
3. In **Symbol Editor**, open **Preferences → Manage Symbol Libraries**. Select **Global Libraries**, or **Project Specific Libraries** if you only want the symbol available in your current project. Click the folder icon and select `ESP32-C3-SuperMini_HW-466AB.kicad_sym`.
4. In **Footprint Editor**, open **Preferences → Manage Footprint Libraries** and add the `ESP32-C3-SuperMini_HW-466AB.pretty` folder. Use the library nickname `ESP32-C3-SuperMini_HW-466AB` so the symbol's preassigned footprint resolves.
5. In **Schematic Editor**, press **A** and search for `ESP32-C3-SuperMini_HW-466AB` to place the symbol. Use **Tools → Update PCB from Schematic** to bring its footprint into the PCB Editor.
