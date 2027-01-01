# Hall Effect 60% Keyboard

A 60% Hall effect keyboard with analog key sensing and per-key RGB lighting. **PCB layout in progress.**

[Interactive demo](https://alex-xu66.github.io/#keyboard) · [Schematic](schematics/HallEffect60.pdf) · [Parts list](HallEffect60-BOM.csv)

## Design credit and relationship to HE60

HallEffect60 is a **direct adaptation of [peppapighs’ original HE60 keyboard](https://github.com/peppapighs/HE60/tree/main)**. The HE60 designers deserve credit for the underlying circuit design. This project started from the HE60 KiCad files and still follows them closely.

- **Key sensing** — The schematic retains 68 DRV5055A3QDBZR Hall sensors and nine SN74LV4051APWR analog multiplexers. The multiplexers let the controller read groups of sensors through shared analog inputs.
- **Controller and lighting** — The design retains the AT32F405RCT7-7 microcontroller and 68 SK6812MINI-E RGB LEDs.
- **Board layout** — The [HE60 files in the first commit](https://github.com/alex-xu66/hall-effect-60-keyboard/tree/502513af79abdf225d074da1b992247482797aec/temp_extract/AlexeditHE60) include the starting PCB layout. That historical board has not been checked against the current schematic.

In December 2026, I renamed the KiCad project, organized the schematic into numbered sections and documented the bill of materials. The project rename and schematic annotations leave the electrical connections unchanged.

[HE60’s original GPL-3.0 license](LICENSE) is included with this adaptation.

## Project files

Open [HallEffect60.kicad_pro](HallEffect60.kicad_pro) in KiCad with the `lib` folder alongside it. The PCB layout is still in progress.

[View schematic (PDF)](schematics/HallEffect60.pdf) · [View schematic (SVG)](schematics/HallEffect60.svg)

## Bill of materials (BOM)

KiCad lists 469 components for one board, excluding parts marked do not populate or excluded from the BOM. The [CSV](HallEffect60-BOM.csv) includes every reference and full footprint name. Check the LCSC codes from the schematic before ordering.

| Qty | Part or value | Footprint | References | LCSC |
|---:|---|---|---|---|
| 9 | SN74LV4051APWR | `TSSOP-16_4.4x5mm_P0.65mm` | AM1-AM9 | C7793 |
| 154 | 100nF | `C_0402` | [See CSV](HallEffect60-BOM.csv) | C1525 |
| 68 | 4.7nF | `C_0402` | [See CSV](HallEffect60-BOM.csv) | C1538 |
| 1 | 47uF | `C_1206_3216Metric` | C207 | C92821 |
| 3 | 2.2uF | `C_0603_1608Metric` | C217, C222, C223 | C23630 |
| 1 | 1nF | `C_0402` | C219 | C1523 |
| 2 | 30pF | `C_0603_1608Metric` | C220, C221 | C1658 |
| 1 | 10uF | `C_0805_2012Metric` | C227 | C15850 |
| 1 | 1uF | `C_0603_1608Metric` | C232 | C15849 |
| 68 | SK6812MINI-E | `LED_SK6812MINI-E_3.2x2.8mm_P1.5mm_ReverseMount` | D1-D68 | C5149201 |
| 1 | BSMD0805-050-24V | `Fuse_0805_2012Metric` | F1 | C910822 |
| 68 | DRV5055A3QDBZR | `SOT-23-3` | HE1-HE68 | C266128 |
| 1 | JST_SH | `JST_SH_SM04B-SRSS-TB_1x04-1MP_P1.00mm_Horizontal` | J1 | C160404 |
| 1 | TYPE-C-31-M-12 | `USB_C_Receptacle_HRO_TYPE-C-31-M-12` | J3 | C165948 |
| 68 | 100R | `R_0402` | R1-R68 | C25076 |
| 1 | 470R | `R_0402` | R69 | C25117 |
| 4 | 10k | `R_0402` | R70, R72-R74 | C25744 |
| 1 | 200k | `R_0402` | R71 | C25764 |
| 2 | 12kR | `R_0402` | R75, R76 | C25752 |
| 2 | 5.1kR | `R_0402` | R77, R78 | C25905 |
| 1 | 0 | `R_0603_1608Metric` | R79 | C21189 |
| 2 | 0 | `R_0402` | R80, R81 | C17168 |
| 2 | TS-1187A-B-A-B | `SW_Push_1P1T_XKB_TS-1187A` | SW1, SW2 | C318884 |
| 1 | SN74AHCT1G125DBVR | `SOT-23-5` | U1 | C7484 |
| 1 | TPS2553DBVR | `SOT-23-6` | U2 | C55266 |
| 1 | TPS22918DBVR | `SOT-23-6` | U3 | C131941 |
| 1 | TLV75733PDRVR | `WSON-6-1EP_2x2mm_P0.65mm_EP1x1.6mm_ThermalVias` | U4 | C2868428 |
| 1 | AT32F405RCT7-7 | `LQFP-64_7x7mm_P0.4mm` | U5 | C19674180 |
| 1 | USBLC6-2SC6 | `SOT-23-6` | U6 | - |
| 1 | X322512MSB4SI | `Crystal_SMD_3225-4Pin_3.2x2.5mm` | Y1 | C9002 |

