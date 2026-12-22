## Electronics – Overview and Fabrication

This repository contains the complete electronic design files for the Beatbox project, including schematics, PCB layouts, and manufacturing assets (Gerber files, drill files, and BOM where applicable).

---

### Source revision and status

These files match the folder `03_ECAD_files` of the ICM GitLab project `icm-institute/rnd/projects/burguiere_beatbox_website` at commit `ded4b8e3122fdc50eab23d60d66f0f1b48ab5376` on its `main` branch (18 December 2026, "BUGFIX: JLCPCB Part numbers fixed"), confirmed by the ICM fab lab on 21 December 2026 as the revision to manufacture for all eight boards. This README is the only file of this folder that differs from that commit.

- **Changes since release `biorxiv-v1`:**
  - **4 December 2026 (`3732b3d`):** on `BB_RPI_shield_V1`, RTC `I2C_SCL` moved from GPIO9 to GPIO11 and the user button from GPIO11 to GPIO9; layout, Gerber archive and IPC netlist regenerated.
  - **17–18 December 2026 (`ded4b8e`):** JLCPCB/LCSC part numbers corrected across six boards (`BB_RPI_shield_V1`, `BB_feeder_main_V1`, `BB_lighting_V1`, `BB_screen_main_V1`, `BB_IR_light_curtain_V2_38k`, `BB_nosepoke_V1`), wire-colour markings corrected, and production archives regenerated. Specifically: on `BB_RPI_shield_V1`, `U405` (FT234XD) gets `C132158`, `D303`/`D401` get `C233383`, and light pipe `LG401` (`515-1049`) is removed from `bom.csv` and `positions.csv` (to be ordered and fitted by the user); on `BB_feeder_main_V1`, terminal block `J501` footprint/placement is updated with `C2757925` (do not mix old and new production files); on `BB_lighting_V1`, bottom-side DB9 connectors `J401` (`C75752`) and `J402` (`C183530`) are added to `bom.csv` and `positions.csv`; on `BB_IR_light_curtain_V2_38k`, `J1` gets `C161598`; on `BB_nosepoke_V1`, test points `TP301–TP303` are added to `bom.csv`. `BB_feeder_IRBarrier_V1` and `BB_tunnel_V1` are unchanged.
- Boards from this revision have not been manufactured or tested yet (status on 22 December 2026).
- `BB_RPI_shield_V1/BB_RPI_shield_V1.pdf` was not exported again: its MCU page still shows the previous pin assignment (`I2C_SCL` on GPIO9). For this board, the KiCad files and the table below are the reference. The RP2040 (U203) pin assignment did not change between `3732b3d` and `ded4b8e`.
- `STEPs/` models were exported before the December updates.

#### BB_RPI_shield_V1 – changes in this revision

| Signal | Before (release `biorxiv-v1`) | Now |
| --- | --- | --- |
| RTC `I2C_SCL` (DS3231S U601 pin 16, pull-up R601) | GPIO9 (RP2040 pin 12) | GPIO11 (RP2040 pin 14) |
| User button SW202 (through R203, with C214) | GPIO11 (RP2040 pin 14) | GPIO9 (RP2040 pin 12) |
| RTC `I2C_SDA` (DS3231S U601 pin 15, pull-up R602) | GPIO10 (RP2040 pin 13) | GPIO10 (unchanged) |

The value of R210 (module ID divider on GPIO29) in the PCB file changed from 33k to 100k, which is the value the schematic and `production/bom.csv` already had. No footprint moved, and `production/bom.csv`, `production/positions.csv` and `production/designators.csv` are unchanged.

#### BB_RPI_shield_V1 – RP2040 (U203) pin assignment

Read from the pad nets of U203 in `BB_RPI_shield_V1.kicad_pcb`; `production/netlist.ipc` has the same nets.

| GPIO | Net | Connected to |
| --- | --- | --- |
| GPIO0 | `/MCU/UART_RX` | FT234XD U405 `RXD` |
| GPIO1 | `/MCU/UART_TX` | FT234XD U405 `TXD` |
| GPIO2 | `/MCU/UART_RTS` | FT234XD U405 `RTS` |
| GPIO3 | `/MCU/UART_CTS` | FT234XD U405 `CTS` |
| GPIO4 | `/MCU/MEMORY.MISO` | microSD J501 `DAT0` |
| GPIO5 | `/MCU/MEMORY.CS` | microSD J501 `DAT3/CD` |
| GPIO6 | `/MCU/MEMORY.SCLK` | microSD J501 `CLK` |
| GPIO7 | `/MCU/MEMORY.MOSI` | microSD J501 `CMD` |
| GPIO8 | `/CAN bus/CAN.MISO` | MCP25625 U301 |
| GPIO9 | `Net-(U203-GPIO9)` | user button SW202 through R203 |
| GPIO10 | `/MCU/I2C_SDA` | RTC DS3231S U601 `SDA` |
| GPIO11 | `/MCU/I2C_SCL` | RTC DS3231S U601 `SCL` |
| GPIO12 | `/MCU/MEMORY.CD` | microSD J501 `CD` (card detect) |
| GPIO13 | not connected | |
| GPIO14 | `/CAN bus/CAN.SCK` | MCP25625 U301 |
| GPIO15 | `/CAN bus/CAN.MOSI` | MCP25625 U301 |
| GPIO16 | `/CAN bus/CAN.STANDBY` | MCP25625 U301 |
| GPIO17 | `/CAN bus/CAN.TX0_RST` | MCP25625 U301 |
| GPIO18 | `/CAN bus/CAN.RESET` | MCP25625 U301 |
| GPIO19 | `/CAN bus/CAN.CS` | MCP25625 U301 |
| GPIO20 | not connected | |
| GPIO21 | not connected | |
| GPIO22 | `/CAN bus/CAN.INTERRUPT` | MCP25625 U301 |
| GPIO23 | `/CAN bus/CAN.RX0_BF` | MCP25625 U301 |
| GPIO24 | `Net-(U202-A)` | 74LVC1T45 U202 `A` (level shifter of the BNC connector J202) |
| GPIO25 | `Net-(U202-DIR)` | 74LVC1T45 U202 `DIR` |
| GPIO26 | `/MCU/USB_detect` | FT234XD U405 `3V3OUT`, `VCCIO` and `RESET` |
| GPIO27 | `Net-(D203-A)` | LED D203 (150060GS75000) |
| GPIO28 | `Net-(D204-A)` | LED D204 (150060YS75000) |
| GPIO29 | `Net-(U203-GPIO29_ADC3)` | module ID divider R209 (to +3.3V, not populated) / R210 (to GND) |

SW201 is the reset button (`NRST`) and SW203 the BOOTSEL button.

---

### Files structure

All modules in this project use simple PCBs built around the RP2040 microcontroller, selected for its user-friendly USB programming (drag-and-drop code file), support for both C/C++ and Python, and a wealth of open-source libraries. Communication between modules is handled by the CAN bus protocol, using the MCP25625-E/SS controller for reliable, high-speed, and robust connectivity. Each PCB shares the same core circuit design, making it easy to customize or expand by adding only the components needed for each specific function.

This project contains several folders, containing one PCB design each:


###### BB_RPI_shield_V1 (x1)
This PCB serves as the main module, enabling communication with a computer via USB. It distributes power (5V and 12V) to other PCBs, includes a microSD card slot for storage, and features a real-time clock (RTC). It also manages CAN communication with all other modules in the system.

###### BB_feeder_main_V1 (x1)
This simple PCB controls the feeder module, managing pellet distribution for mice. It uses an A4988 driver to control a 14HM11-0404S stepper motor, ensuring precise pellet delivery.

###### BB_lighting_V1 (x1)
This PCB is dedicated to the ceiling lighting module, driving 5000K white LEDs, 615nm red LEDs, and 940nm infrared LEDs via a PCA9955B driver, allowing for customizable lighting in experimental setups.

###### BB_screen_main_V1 (x2)
Each box includes two of these PCBs, each powering a 2.8" TFT LCD with touchscreen (ILI9341, Adafruit) via an 8-bit parallel bus. The PCB also supports backlight control for optimal visibility.

###### BB_IR_light_curtain_V2_38k (x6)
This PCB is used in pairs for each screen and tunnel module, emitting 38-kHz pulsed infrared beams to reduce ambient light interference. It provides both individual beam interruption states (for tunnel use) and a global unified output (for screen use), enabling accurate detection of mouse interactions.

###### BB_tunnel_V1 (x1)
This PCB is part of the tunnel module, reading data from a pair of BB_IR_light_curtain_V2_38k PCBs to detect the direction and speed of mice movement. It includes a Qwiic connector for compatibility with Adafruit and Sparkfun I2C modules, and unused microcontroller I/O pins are accessible for future expansion.

###### BB_nosepoke_V1 (x1)
This PCB is integrated into the nosepoke module, using an infrared photointerrupter (GP1A57HRJ00F) to detect when mice perform nosepoke actions, enabling precise interaction tracking.

###### BB_feeder_IRBarrier_V1 (x1)
This PCB is part of the feeder module, using a GP1A57HRJ00F infrared photointerrupter to detect the presence of pellets inside the feeder, ensuring accurate pellet monitoring and dispensing.



#### File Structure Inside Each PCB Folder

Each PCB folder follows a consistent structure and contains several key design and production files:

##### Design Files
*.kicad_pro — Main KiCad project file. This file manages the overall project configuration and links between schematic and layout.

*.kicad_sch — Schematic file describing the electrical design of the circuit.

*.kicad_pcb — PCB layout file containing the physical design, including component placement and routing.

##### Production Folder

Each folder also includes a production/ directory used for manufacturing and assembly.

Contents typically include:

- Gerber files (usually provided as a .zip) — Used by PCB manufacturers to fabricate the board.
- BOM (Bill of Materials, bom.csv) — Lists all components required for assembly.
- Pick-and-place files (positions.csv, designators.csv) — Provide component designators and coordinates for automated assembly.

These files are essential for transitioning from design to fabrication and assembly.

---

### Confirmed JLCPCB fabrication and assembly settings

Confirmed by the ICM fab lab on 21 December 2026 for commit `ded4b8e`:

- **PCB parameters:** keep all JLCPCB defaults, **except Surface Finish**, which should be set to **LeadFree HASL**.
- **Board thickness:** **1.6 mm** for all eight boards (including `BB_RPI_shield_V1`).
- **Assembly sides:**
  - **`BB_lighting_V1` and `BB_screen_main_V1` require assembly on both sides (Top + Bottom).** JLCPCB can assemble both sides directly. Alternatively, if you prefer to hand-solder the bottom connectors, order **Top Side only** and purchase the bottom connectors separately: `D09P24A4PA00LF` and `D09S24A4PA00LF` (`J401`/`J402` on `BB_lighting_V1`), and `M20-7822046` (`BOM401`/`BOM402` on `BB_screen_main_V1`), or equivalents.
  - Note that `BB_feeder_IRBarrier_V1` (`U101`) and `BB_nosepoke_V1` (`U501`) also place a through-hole photo-interrupter (`GP1A57HRJ00F`) on the bottom side in `positions.csv`; verify how JLCPCB quotes them or solder them manually.
- **Passives without an LCSC code:** free choice from JLCPCB's library as long as the package matches (**0603** for standard passives; **1210** for `C405`/`C406` on `BB_RPI_shield_V1`; **1206** for `C504` on `BB_feeder_main_V1`). JLCPCB generally proposes matching references automatically. Bare PCB test points (`TP*`) do not need to be populated.
- **User-fitted light pipe:** the Dialight **`515-1049`** light pipe (`LG401` on `BB_RPI_shield_V1`) is not included in the PCB assembly BOM and must be ordered and fitted by the user.

For a full step-by-step walkthrough with a board calculator, see the [PCB ordering guide](https://open-beatbox.github.io/docs/manual/hardware/ordering-pcbs.html).

### Ordering bare PCB

This option includes fabrication only (no assembly).

- Step 1 — Upload Gerber .zip file to JLCPCB and verify the board preview.
- Step 2 — Configure PCB Parameters: keep all defaults, confirm **1.6 mm** thickness, and set **Surface Finish** to **LeadFree HASL**.
- Step 3 — Final Checks: verify quantity and pricing, confirm manufacturing options.

### Ordering assembled PCB

This option includes fabrication and assembly and is recommended for this project.

- Step 1 — Upload files
Upload the Gerber .zip file and verify the board preview.

- Step 2 — Configure PCB parameters: keep all defaults, confirm **1.6 mm** thickness, and set **Surface Finish** to **LeadFree HASL**.

- Step 3 — Enable PCB Assembly and select the assembly side(s) (**Both Sides** for `BB_lighting_V1` and `BB_screen_main_V1`, or **Top Side** if hand-soldering the bottom connectors listed above).

- Step 4 — Upload `bom.csv` and `positions.csv`. Check that all components in the selection table are available. For 0603 passives without an LCSC part number, any matching 0603 part proposed by JLCPCB can be used.

- Step 5 — Verification
Check component availability, mappings (LCSC), rotations, polarity, and connectors.

- Step 6 — Final checks
Verify no missing components, review price and lead time.


### Manual soldering

Some parts must be ordered and fitted separately by the user:

- Light pipe **`515-1049`** (Dialight `515-1049F`, one per `BB_RPI_shield_V1` main board).
- Optional bottom-side connectors if you choose Top-Side-only assembly instead of Both-Sides assembly: **`D09P24A4PA00LF`**, **`D09S24A4PA00LF`** (`BB_lighting_V1` `J401`/`J402`), and **`M20-7822046`** (`BB_screen_main_V1` `BOM401`/`BOM402`), or equivalents.

For cost saving, some users may also order bare boards and components separately and solder them manually according to standard procedure.

---
### Additional Components to order

In addition to the assembled PCBs, you will need several additional components such as connectors, light pipe and cables:

- Light pipe Dialight **515-1049** (`515-1049F`, 1 per box for `BB_RPI_shield_V1`) — ordered and assembled by the user
- 12V power adapter GST60A12-P1J MEANWELL https://www.mouser.fr/en/ProductDetail/MEAN-WELL/GST60A12-P1J?qs=odmYgEirbwzBCeXKJrW1mg%3D%3D
- picoblade screen 15134-0300 MOLEX https://www.mouser.fr/en/ProductDetail/Molex/15134-0300?qs=lQAVKuKFhkLBenQanZjZ2Q%3D%3D
- picoblade tunnel 15134-0606 MOLEX https://www.mouser.fr/en/ProductDetail/Molex/15134-0606?qs=F%2F1Z9SgJL%252BXGHMSsv17LNQ%3D%3D
- DB9 cables EX-011-0.5MTR-BLK RS PRO https://fr.rs-online.com/web/p/cables-serie/2369118
- 2* screen 1770 ADAFRUIT https://www.mouser.fr/en/ProductDetail/Adafruit/1770?qs=GURawfaeGuAO3ABjFNxilQ%3D%3D
- motor 14HM11-0404S https://www.gotronic.fr/art-moteur-14hm11-0404s-23048.htm?srsltid=AU7gw4VPPmObfX02P8KX7kvqGmsoZfblRJtaHjb1iSWNCiLywOehEnlU
- mini camera (color camera mini-HD 700TVL 1/3” CMOS NTSC 3.6mm MTV Board Lens Mini CCTV Security Video FPV)
- usb-c cable for computer connection
- *(Only if ordering Top-Side-only assembly for `BB_lighting_V1` / `BB_screen_main_V1`)*: bottom connectors `D09P24A4PA00LF` (×1/box), `D09S24A4PA00LF` (×1/box), and `M20-7822046` (×4/box, 2 per screen board) or equivalents



---

### Important Notes

- Always double-check polarity and orientation before confirming assembly  
- If a component is unavailable, you may need to substitute it or assemble it manually  
- If non-generic components are unavailable, it is recommended to consult with an electronics engineer to identify suitable alternatives or adapt the design accordingly  
- The passive and active systems are independent and require different fabrication workflows  
- All necessary files are organized in the repository for direct use  
