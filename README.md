<h1 align="center">Lunarbie</h1>
 
<p align="center">
  <img src="https://img.shields.io/badge/hackclub-Half_Life-pink?logo=hackclub" alt="Hackclub">
  <img src="https://img.shields.io/badge/MCU-XIAO_ESP32--C3-blue?style=flat" alt="MCU">
  <img src="https://img.shields.io/badge/status-in_build-beige?style=flat" alt="Status">
  <img src="https://img.shields.io/badge/version-1.2-lightgray?style=flat" alt="Status">
</p>
<p align="center"><img src="Images/Lunarbie_PCB_bare.PNG" alt="Lunarbie bare PCB" width="600"></p>
<p align="center"><i>The nighttime companion of Starbie – a tiny, moon-shaped keychain pet for your everyday carry.</i></p>

> [!NOTE]
> Lunarbie is a variation of [Starbie](https://github.com/SharKingStudios/Starbie/tree/main), the starter project of Hack Club's Half Life program, and heavily inspired by it.
 
## Table of contents
 
- [What is this](#what-is-this)
- [Features](#features)
- [Specifications](#specifications)
- [Project status](#project-status)
- [Design](#design)
- [Firmware](#firmware)
- [Bill of materials](#bill-of-materials)
- [Build guide](#build-guide)
- [Build log](#build-log)
- [Roadmap](#roadmap)
- [Project journal](#project-journal)
- [Motivation](#motivation)
- [Credits](#credits)
- [License](#license)
## What is this
 
Lunarbie is a tiny, keychain-sized board that acts like a Pokémon-style pet. It was made for the [Half Life](https://halflife.hackclub.com) program by Hack Club.
 
The Board features a Microcontroller, display, motion sensor, and environmental sensor in a compact PCB design. It is USB powered and easy to build. Its also moon shaped !
## Features
 
- **Reacts to you:** the motion and environmental sensors let it respond passively to how it is carried and where it is.
- **Shows emotions:** the built-in display shows the pet's expressions and moods.
- **Two buttons** to navigate the display and its features.
- **needs care** keep it happy by doing various things.
- **Finds friends:** it can detect another Lunarbie (or Starbie) when you hold them next to each other, similar to Apple's AirDrop. (WIP)

- Features can be set in the settings according to your preferences.
## Specifications
 
| Parameter | Value |
|-----------|-------|
| Microcontroller | Seeed XIAO ESP32-C3 |
| Display | 0.96" OLED |
| Motion sensor | MPU6050 |
| Environmental sensor | DHT11 (temperature, humidity) |
| Inputs | 2 × MX switches |
| Power | USB (via the XIAO) |
| PCB | 2 layers, GND pour, decorative silkscreen |
| Size | (LxWxH) 10x10x2 cm (including the high standing DHT11) |
 
## Project status
 
| Date | Update |
|------|--------|
| Oct _ | Design finished. More additions (CAD files, new features) may follow. |
| Nov 19 | Parts ordered and final clean-ups for the first PCB order done. |
| Dec _ | Most of the parts arrived and build process at ~70% |
| Dec _ | First test firmware on the board with working results. |
| … | *Build started – see [Build log](#build-log).* |
 
## Design
 
<table>
  <tr>
    <th>Schematic</th>
  </tr>
  <tr>
    <td align="center"><img src="Images/Schematic.PNG" alt="Lunarbie schematic" width="760"></td>
  </tr>
  <tr>
    <td>The XIAO ESP32-C3 powers the board and provides power and data through its onboard USB port. It is connected to an MPU6050 motion sensor, a DHT11 environmental sensor, an OLED display for the pet's expressions, and two buttons for navigation.</td>
  </tr>
</table>
<table>
  <tr>
    <th colspan="2">PCB</th>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="Images/Routing.PNG" alt="Lunarbie PCB routing" width="380"><br><sub>Routing</sub></td>
    <td align="center" width="50%"><img src="Images/Routing_closeup.PNG" alt="Lunarbie PCB routing close-up" width="380"><br><sub>detailed</sub></td>
  </tr>
  <tr>
    <td colspan="2">A simple 2-layer PCB with an extra silkscreen layer for decoration. It has a GND pour and traces on both the front and back.</td>
  </tr>
</table>
<table>
  <tr>
    <th>3D render</th>
  </tr>
  <tr>
    <td align="center"><img src="Images/Render.PNG" alt="Lunarbie 3D render" width="600"></td>
  </tr>
  <tr>
    <td>The assembly is beginner-friendly: the board has few parts, some come pre-assembled as breakout boards, and everything is easy to solder by hand.</td>
  </tr>
</table>

## Firmware
 
The firmware is written in the Arduino IDE and lives in a single `.ino` file. It is mainly based on the Starbie firmware, with some additional features.
 
1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Add the ESP32 boards: **File → Preferences → Additional boards manager URLs** →
   `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`,
   then install **esp32** in the Boards Manager.
3. Select the board **XIAO_ESP32C3** and the right port.
4. Install the libraries listed at the top of the `.ino` file (Library Manager).
5. Chose your used COM connection under **Tools → Port → serial port** .
6. test-compile the `.ino` file by clicking **verify**.
7. Open the `.ino` file and click **Upload**.
## Bill of materials
 
The full BOM is in [BOM.csv](BOM.csv).

 ### Funded parts list
| Part | Qty | Unit price | Total | Shop | Link |
|------|----:|-----------:|------:|------|------|
| XIAO ESP32-C3 | 1 | $11.33 | $11.33 | AliExpress | [Link](https://www.aliexpress.com/item/1005007084388623.html) |
| 0.96" OLED | 1 | $2.57 | $2.57 | AliExpress | [Link](https://www.aliexpress.com/item/1005009170035050.html) |
| MPU6050 | 1 | $3.61 | $3.61 | AliExpress | [Link](https://www.aliexpress.com/item/32869974009.html) |
| DHT11 | 1 | $1.50 | $1.50 | AliExpress | [Link](https://www.aliexpress.com/item/1005008818897051.html) |
| MX switches (pack) | 1 | $4.27 | $4.27 | AliExpress | [Link](https://www.aliexpress.com/item/1005006161274872.html) |
| Keycaps | 2 | $1.80 | $3.60 | AliExpress | [Link](https://www.aliexpress.com/item/1005007482124353.html) |
| 10 kΩ resistor (pack) | 1 | $2.05 | $2.05 | AliExpress | [Link](https://www.aliexpress.com/item/1005004698981340.html) |
| **Total (parts)** | | | **$28.93** | | Shipping: free |
| PCB manufacturing (5 pcs) | 5 | – | $4.00 | JLCPCB | [Quote](https://cart.jlcpcb.com/de/quote?stencilLayer=2&stencilWidth=100&stencilLength=100&stencilCounts=5&plateType=1&spm=Jlcpcb.Homepage.1010) |
| PCB shipping | | | $8.78 | JLCPCB | |
 
> [!NOTE]
> PCB manufacturing is listed separately because it went over the program budget.
 
## Build guide (WIP!)
 
> [!TIP]
> **Tools you need:** soldering iron, solder (with flux core), something for desoldering, helping hands or other holder, side cutters, tweezers, a USB cable, and optionally a multimeter for checking connections.
 
<!-- Template: replace each image path with your own photo, and adjust the text to what you actually did. Delete a step if it doesn't apply. -->

 > [!WARNING]
> **MPU6050 footprint issue:** the footprint has a serious compatibility problem that is currently being fixed. Either work around it yourself or wait for the update. **Status: unresolved**

<table>
  <tr>
    <th colspan="2">Step 1 – Check the PCB and parts</th>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="Images/build/01-pcb-front.jpg" alt="Bare PCB front" width="380"><br><sub>Front</sub></td>
    <td align="center" width="50%"><img src="Images/build/01-parts.jpg" alt="All parts laid out" width="380"><br><sub>All parts</sub></td>
  </tr>
  <tr>
    <td colspan="2">Lay out all parts and compare them with the BOM. Check the PCB for scratches or bridges between pads.</td>
  </tr>
</table>
<table>
  <tr>
    <th colspan="2">Step 2 – Resistor</th>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="Images/build/02-resistor-placed.jpg" alt="Resistor placed" width="380"><br><sub>Placed</sub></td>
    <td align="center" width="50%"><img src="Images/build/02-resistor-soldered.jpg" alt="Resistor soldered" width="380"><br><sub>Soldered</sub></td>
  </tr>
  <tr>
    <td colspan="2">Start with the lowest part. Solder the 10 kΩ resistor and trim the legs.</td>
  </tr>
</table>
<table>
  <tr>
    <th colspan="2">Step 3 – Sensors (MPU6050 and DHT11)</th>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="Images/build/03-mpu6050.jpg" alt="MPU6050 soldered" width="380"><br><sub>MPU6050</sub></td>
    <td align="center" width="50%"><img src="Images/build/03-dht11.jpg" alt="DHT11 soldered" width="380"><br><sub>DHT11</sub></td>
  </tr>
  <tr>
    <td colspan="2">Solder one pin first, check that the module sits straight, then solder the rest.</td>
  </tr>
</table>
<table>
  <tr>
    <th colspan="2">Step 4 – Display</th>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="Images/build/04-oled-placed.jpg" alt="OLED placed" width="380"><br><sub>Placed</sub></td>
    <td align="center" width="50%"><img src="Images/build/04-oled-soldered.jpg" alt="OLED soldered" width="380"><br><sub>Soldered</sub></td>
  </tr>
  <tr>
    <td colspan="2">Check the pin order (VCC, GND, SCL, SDA) against the silkscreen before soldering.</td>
  </tr>
</table>
<table>
  <tr>
    <th colspan="2">Step 5 – Switches and keycaps</th>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="Images/build/05-switches.jpg" alt="Switches soldered" width="380"><br><sub>Switches</sub></td>
    <td align="center" width="50%"><img src="Images/build/05-keycaps.jpg" alt="Keycaps mounted" width="380"><br><sub>Keycaps</sub></td>
  </tr>
  <tr>
    <td colspan="2">Press the switches in flush, solder them, then push on the keycaps.</td>
  </tr>
</table>
<table>
  <tr>
    <th colspan="2">Step 6 – XIAO ESP32-C3</th>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="Images/build/06-xiao-placed.jpg" alt="XIAO placed" width="380"><br><sub>Placed</sub></td>
    <td align="center" width="50%"><img src="Images/build/06-xiao-soldered.jpg" alt="XIAO soldered" width="380"><br><sub>Soldered</sub></td>
  </tr>
  <tr>
    <td colspan="2">Align the XIAO with its outline, tack one corner, check alignment, then solder all pads.</td>
  </tr>
</table>
<table>
  <tr>
    <th colspan="2">Step 7 – Flash and test</th>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="Images/build/07-first-boot.jpg" alt="First boot" width="380"><br><sub>First boot</sub></td>
    <td align="center" width="50%"><img src="Images/build/07-finished.jpg" alt="Finished Lunarbie" width="380"><br><sub>Finished</sub></td>
  </tr>
  <tr>
    <td colspan="2">Flash the firmware (see <a href="#firmware">Firmware</a>), then test the display, both buttons, tilting and the temperature reading.</td>
  </tr>
</table>
### Troubleshooting
 
| Problem | Check |
|---------|-------|
| Display stays black | Pin order, solder joints on SDA/SCL, I²C address in the firmware |
| Board not detected by the PC | USB cable supports data; hold BOOT while plugging in |
| No sensor readings | Solder joints and the 10 kΩ pull-up on the DHT11 data line |
 
## Build log
 
| Date | Progress | Photo |
|------|----------|-------|
| … | PCBs arrived | <img src="Images/build/log-pcbs-arrived.jpg" width="160"> |
| … | First parts soldered | <img src="Images/build/log-first-solder.jpg" width="160"> |
| … | … | |
 
## Roadmap
 
- [x] Schematic and PCB design
- [x] Parts ordered
- [x] PCB ordered and received
- [ ] First board assembled
	
	→ ~70% done
- [ ] Firmware flashed and tested
  
	→ test version done
- [ ] Friend detection (Lunarbie ↔ Starbie)
- [ ] CAD files for a case or keychain mount
- [ ] Readme tutorial for public use.
## Project journal
 
Via the [Half life](https://halflife.hackclub.com) by Hackclub programm, several Journal entries have been made either in timelaps form or as written entry to track the project. 
 
## Motivation
 
The main motivation is of course the [Half Life](https://halflife.hackclub.com) program by hackclub. It was designed in week one of the project where the task was to create a custom PCB. Other than that, I really wanted to design a PCB for a long time now and it definitely won’t be my last one. It was really fun to design it and challenge me with a fun and beginnerfriendly project that could maybe even be continued.
 
## Credits
 
- [Starbie](https://github.com/SharKingStudios/Starbie/tree/main) by SharKingStudios – the original project and firmware base.
- [Hack Club Half Life](https://halflife.hackclub.com)
## License
 
This project has no license at the moment.
