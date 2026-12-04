---
title: Bill of Materials
---

# Bill of Materials

**Duotao Gao · EGR 304 · Team 103 GripRx · User Interface Board**

**Email:** duotaoga@asu.edu

[Team website](https://egr304-2026-f-103.github.io/) | [Individual home](../index.md)

## Overview

This bill of materials covers the final Rev B GripRx UI board, including the PIC18F57Q43 Curiosity Nano, 5 V supply, user controls, MCP6004 audio circuit, speaker, connectors, and debugging hardware. The LCD and its dedicated hardware were removed from Rev B. The historical purchase requests document the earlier procurement plan.

## Historical Procurement Budget

| Measure | Amount or treatment |
| --- | --- |
| Original Digi-Key request, including planned spares | USD 37.59 |
| Original estimate for purchased parts for one UI subsystem, excluding spares | USD 14.81 |
| Peralta materials | Excluded from the course's USD 60 per-member allowance |
| Development kits, free parts, and out-of-pocket purchases | Excluded under the original procurement plan |
| Tax and shipping | No quotation recorded |

The original Digi-Key request left USD 22.41 of the USD 60 per-member allowance before any applicable charges. The original one-subsystem estimate excludes Peralta and supplied inventory. The team's MF-05 target is USD 150 for the full prototype and is evaluated using the combined team BOM.

## Historical Digi-Key Purchase Request

| Refs | Part | Manufacturer / MPN | Order qty | Unit USD | Total USD |
| --- | --- | --- | ---: | ---: | ---: |
| J4 | 16 × 2 character LCD module | Newhaven Display / NHD-0216K1Z-FSW-FBW-L | 2 | 8.11 | 16.22 |
| C14 | Electrolytic capacitor, 220 µF, 16 V | Rubycon / 16YXJ220MCR6.3X11 | 4 | 0.45 | 1.80 |
| C2 | Nonpolar ceramic capacitor, 0.33 µF, 50 V | TDK / FA28X7R1H334KRU00 | 4 | 0.37 | 1.48 |
| C9 | Nonpolar ceramic capacitor, 1 µF, 50 V | TDK / FG28X5R1H105KRT00 | 4 | 0.31 | 1.24 |
| R13 | Resistor, 200 kΩ, ¼ W | YAGEO / MFR-25FBF52-200K | 4 | 0.11 | 0.44 |
| D3 | Reverse-polarity protection Schottky diode | Taiwan Semiconductor / 1N5822 | 4 | 0.71 | 2.84 |
| J1 | Shrouded ribbon header, 2 × 4 | Würth Elektronik / 61200821621 | 3 | 1.03 | 3.09 |
| J5 | Two-position speaker screw terminal | On Shore Technology / OSTTE020161 | 3 | 0.67 | 2.01 |
| External speaker via J5 | Speaker, 8 Ω, 2 W | Same Sky / CMS-3652-28L200 | 3 | 2.17 | 6.51 |
| U1 heatsink | TO-220 heatsink | Advanced Thermal Solutions / ATS-PCBT1085 | 2 | 0.68 | 1.36 |
| JP1, JP2 shunts | Two-pin jumper shunt | Sullins / SPC02SYAN | 6 | 0.10 | 0.60 |

**Historical Digi-Key subtotal: USD 37.59.**

## Historical Peralta Stock Request

Quantities below are from the original stock request. Source row numbers refer to the [course-designated stock planning sheet](https://www.dropbox.com/scl/fi/2vn7lf6sw42n8gvxrnfy8/Spring-2023-Order-Planning.xlsx?rlkey=sb7mjh9vm48ac2a8zcb9fryed&dl=0).

| Refs | Requested material | Requested qty | Source row |
| --- | --- | ---: | ---: |
| F1 | 1.5 A, 5 × 20 mm cartridge fuse | 4 | 87 |
| J3 | PJ-102AH through-hole barrel jack | 3 | 64 |
| RV1, RV2 | 10 kΩ potentiometer | 4 | 54 |
| U3 socket | 14-pin DIP socket, 7.62 mm row spacing | 3 | 78 |
| J4 PCB socket | 40-position, 2.54 mm female header strip | 2 | 76 |
| F1 holder | 5 × 20 mm PCB fuse holder | 3 | 63 |
| Shared male header stock | 40-position, 2.54 mm breakaway male header strip | 3 | 75 |

## Final Assembly Component List

Quantities are for one Rev B UI subsystem. The list includes the PCB parts and the external hardware used with the board.

| Refs | Part / description | Qty per subsystem | MPN or specification | Source |
| --- | --- | ---: | --- | --- |
| C2 | Nonpolar ceramic capacitor, 0.33 µF, 50 V | 1 | FA28X7R1H334KRU00 | Digi-Key |
| C3 | Nonpolar capacitor, 0.1 µF, 50 V | 1 | Generic | Available stock |
| C5, C8, C16, C17, C18, C19 | Nonpolar capacitor, 0.1 µF, 16 V | 6 | Generic | Available stock |
| C9 | Nonpolar ceramic capacitor, 1 µF, 50 V | 1 | FG28X5R1H105KRT00 | Digi-Key |
| C14 | Electrolytic capacitor, 220 µF, 16 V | 1 | 16YXJ220MCR6.3X11 | Digi-Key |
| D1 | Green power-indicator LED | 1 | Generic | Available stock |
| D2 | Red debug LED | 1 | Generic | Available stock |
| D3 | Reverse-polarity protection Schottky diode | 1 | 1N5822 | Digi-Key |
| F1 | Cartridge fuse, 1.5 A, 5 × 20 mm | 1 | Course-list specification | Peralta |
| F1 holder | PCB fuse holder, 5 × 20 mm | 1 | Course-list specification | Peralta |
| J1 | Shrouded ribbon header, 2 × 4 | 1 | 61200821621 | Digi-Key |
| J1 cable | Eight-conductor ribbon cable with 2 × 4 IDC ends | 1 | Shared team cable | Team hardware |
| J3 | Through-hole DC barrel jack | 1 | PJ-102AH | Peralta |
| J5 | Two-position speaker screw terminal | 1 | OSTTE020161 | Digi-Key |
| J6 | Spare GPIO header, 1 × 10, 2.54 mm pitch | 1 | Cut from a breakaway male strip | Peralta |
| JP1 | Two-pin header, +5 V to VTG | 1 | Cut from a breakaway male strip | Peralta |
| JP2 | Two-pin header, VOFF to GND | 1 | Cut from a breakaway male strip | Peralta |
| JP1, JP2 shunts | Two-pin jumper shunt | 2 | SPC02SYAN | Digi-Key |
| R1, R11 | Resistor, 1 kΩ, ¼ W | 2 | Generic | Available stock |
| R5 | Resistor, 100 kΩ, ¼ W | 1 | Generic | Available stock |
| R7, R8, R9, R10 | Resistor, 10 kΩ, ¼ W | 4 | Generic | Available stock |
| R12, R16 | Resistor, 330 Ω, ¼ W | 2 | Generic | Available stock |
| R13 | Resistor, 200 kΩ, ¼ W | 1 | MFR-25FBF52-200K | Digi-Key |
| R14, R15 | Resistor, 10 kΩ | 2 | Generic | Available stock |
| RV2 | Volume potentiometer, 10 kΩ | 1 | Course-list specification | Peralta |
| SW1 | Momentary pushbutton, START/STOP | 1 | Generic | Available stock |
| SW2 | Momentary pushbutton, UP | 1 | Generic | Available stock |
| SW3 | Momentary pushbutton, DOWN | 1 | Generic | Available stock |
| SW4 | Momentary pushbutton, DEBUG | 1 | Generic | Available stock |
| TP1, TP2, TP3, TP4, TP5, TP6 | Test point | 6 | Cut from a breakaway male strip | Peralta |
| U1 | 5 V linear voltage regulator | 1 | L7805ABV-DG | Available stock |
| U1 heatsink | TO-220 heatsink | 1 | ATS-PCBT1085 | Digi-Key |
| U2 | PIC18F57Q43 Curiosity Nano board | 1 | DM164150 | Class-issued |
| U2 mating headers | Female headers for the Curiosity Nano | 2 | Matching headers | Available stock |
| U3 | Quad operational amplifier, PDIP-14 | 1 | MCP6004-I/P | Available stock |
| U3 socket | 14-pin DIP socket, 7.62 mm row spacing | 1 | Course-list specification | Peralta |
| External speaker via J5 | Speaker, 8 Ω, 2 W | 1 | CMS-3652-28L200 | Digi-Key |
| External power adapter | 9 V, 3 A wall adapter | 1 | B09ZTKTLGW | Class-issued |

## Quantity and Package Notes

- J6, JP1, JP2, and the test points can be cut from shared breakaway header stock.
- C14 uses a radial package with a 6.3 mm body diameter and 2.5 mm lead pitch. C2 uses a 5 mm lead pitch.
- C9 is a nonpolar ceramic capacitor. RV2 is the audio-volume control.
- The historical request covered prototype work and spare quantities, including the LCD and its headers from the earlier design.

## Manufacturer Documents and Purchasing Links

| Refs | MPN | Manufacturer document | Product or source |
| --- | --- | --- | --- |
| C2 | FA28X7R1H334KRU00 | [PDF](C2_TDK_FA.pdf) | [Product page](https://www.digikey.com/en/products/detail/tdk/FA28X7R1H334KRU00/7384656) |
| C9 | FG28X5R1H105KRT00 | [PDF](C9_TDK_FG.pdf) | [Product page](https://www.digikey.com/en/products/detail/tdk/FG28X5R1H105KRT00/7384818) |
| C14 | 16YXJ220MCR6.3X11 | [PDF](C14_Rubycon_YXJ.pdf) | [Product page](https://www.digikey.com/en/products/detail/rubycon/16YXJ220MCR6-3X11/5429971) |
| D3 | 1N5822 | [PDF](D3_1N5822.pdf) | [Product page](https://www.digikey.com/en/products/detail/taiwan-semiconductor-corporation/1N5822/7366597) |
| J1 | 61200821621 | [PDF](J1_61200821621.pdf) | [Product page](https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/61200821621/4846916) |
| J5 | OSTTE020161 | [PDF](Terminal_OSTTE020161.pdf) | [Product page](https://www.digikey.com/en/products/detail/on-shore-technology-inc/OSTTE020161/614584) |
| R13 | MFR-25FBF52-200K | [PDF](R13_Yageo_MFR.pdf) | [Product page](https://www.digikey.com/en/products/detail/yageo/MFR-25FBF52-200K/13547) |
| U1 | L7805ABV-DG | [PDF](U1_ST_L78.pdf) | [Product page](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805ABV-DG/497-15681-5-ND/3945936) |
| U2 | DM164150 | [PDF](U2_DM164150_UserGuide.pdf) | [Product page](https://www.digikey.com/en/products/detail/microchip-technology/DM164150/11586705) |
| U3 | MCP6004-I/P | [PDF](U3_MCP6004.pdf) | [Product page](https://www.digikey.com/en/products/detail/microchip-technology/MCP6004-I-P/523060) |
| External speaker via J5 | CMS-3652-28L200 | [PDF](Speaker_CMS-3652-28L200.pdf) | [Product page](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/CMS-3652-28L200/29778294) |
| U1 heatsink | ATS-PCBT1085 | [PDF](U1_Heatsink_ATS_Catalog.pdf) | [Product page](https://www.digikey.com/en/products/detail/advanced-thermal-solutions-inc/ATS-PCBT1085/5030505) |
| JP1, JP2 shunts | SPC02SYAN | [PDF](JP_Shunt_SPC02SYAN.pdf) | [Product page](https://www.digikey.com/en/products/detail/sullins-connector-solutions/SPC02SYAN/76375) |

## Alternate Candidates from the Original Design

| Use | Candidate | Review needed |
| --- | --- | --- |
| LCD | NHD-0216K1Z-FL-YBW | Voltage, pinout, dimensions, and course approval |
| U1 | LM2940CT-5.0 | Output-capacitor and stability requirements |
| U3 | MCP6024-I/P | Operating range, output performance, and pinout |
| Speaker | CMS-4065-28L200 | Dimensions, impedance, and sound output |
| External adapter | GST18A09-P1J | Plug dimensions, polarity, and course approval |

## Files

- [BOM spreadsheet](Duotao_Gao_BOM_Updated.xlsx)
- Historical Digi-Key request · [XLSX](Duotao_Gao_DigiKey_Purchase_Request.xlsx) · [PDF](Duotao_Gao_DigiKey_Purchase_Request.pdf)
- Historical Peralta request · [XLSX](Duotao_Gao_Peralta_Purchase_Request.xlsx) · [PDF](Duotao_Gao_Peralta_Purchase_Request.pdf)
- [Historical Digi-Key bulk-upload CSV](DigiKey_Bulk_Upload.csv)



I used ChatGPT (OpenAI) to help organize the BOM, identify component footprints, research manufacturer part numbers and prices, calculate quantities and costs, prepare purchase requests, and format this webpage. I provided schematic screenshots, the exported component list, course materials, and information about available components. The BOM was revised using the course-designated Peralta planning sheet and team feedback.

My main requests included:

1. Guidance on footprint assignment and BOM export in KiCad.
2. Identification of electrolytic capacitors and suitable component packages.
3. Determination of which components needed to be purchased.
4. Research on part numbers, datasheets, vendor links, and prices.
5. Calculation of purchase quantities and costs within the applicable $60 budget.
6. Review of the Peralta planning sheet and available materials.
7. Revision of the BOM and purchase requests based on inventory updates and team feedback.
8. Preparation of the spreadsheet and Markdown webpage.





