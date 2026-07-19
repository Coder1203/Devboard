# Devboard

A small RP2040 devboard I made before trying to build an e-ink reader.

## Why I Built This

I wanted to create an e-ink reader, but turns out it's pretty hard, so I'll start with a devboard. I just built a Macropad few days ago so I thought how hard can it be. Oh boy, I was wrong.

I was following the blueprint guide, and was overwhelmed, so it took me a lot of time to understand everything. Whenever I didn't know something I googled it. I just wanted a good foundation so that I can build the E-ink reader next on my own.

After following the guide for quite a bit of time and understanding most of it, I decided to add something of my own as well. A button (Yes so creative :sob:).

This took way too long than I anticipated probably because I had to read and search a lot of stuff, but at the end of the day, I learnt a lot.

## What It Has

- RP2040 microcontroller
- USB-C connector
- External flash
- 3.3V regulator
- 12MHz crystal
- Reset/boot buttons and one extra button
- 2.54mm headers

## PCB

![PCB](Images/pcb.png)

## 3D Model

![3D model](Images/3d-model.png)

## Schematic

![Schematic 1](<Images/Screenshot 2026-07-19 at 5.55.57 PM.png>)

![Schematic 1](<Images/Screenshot 2026-06-27 at 4.55.15 PM.png>)

![Schematic 2](<Images/Screenshot 2026-06-27 at 4.56.13 PM.png>)

![Schematic 3](<Images/Screenshot 2026-06-27 at 4.56.56 PM.png>)

![Schematic 4](<Images/Screenshot 2026-06-27 at 4.57.14 PM.png>)

![Schematic 5](<Images/Screenshot 2026-06-27 at 4.57.22 PM.png>)

![Schematic 6](<Images/Screenshot 2026-06-27 at 4.57.32 PM.png>)

## BOM

Full CSV: [BOM.csv](BOM.csv)

| Quantity | Comment | Designator | Footprint | Link |
| --- | --- | --- | --- | --- |
| 2 | 1uF | C1, C10 | C_0402_1005Metric | [C29266](https://www.lcsc.com/product-detail/C29266.html) |
| 11 | 0.1uF | C2-9, C11, C12, C17 | C_0402_1005Metric | [C1525](https://www.lcsc.com/product-detail/C1525.html) |
| 2 | 10uF | C13, C14 | C_0603_1608Metric | [C19702](https://www.lcsc.com/product-detail/C19702.html) |
| 2 | 33pF | C15, C16 | C_0402_1005Metric | [C107047](https://www.lcsc.com/product-detail/C107047.html) |
| 1 | USB_C_Receptacle_USB2.0_14P | J1 | USB_C_Receptacle_HRO_TYPE-C-31-M-12 | [C165948](https://www.lcsc.com/product-detail/C165948.html) |
| 2 | Conn_01x20 | J2, J3 | PinHeader_1x20_P2.54mm_Vertical | [C42431804](https://www.lcsc.com/product-detail/C42431804.html) |
| 1 | Conn_01x03 | J4 | PinHeader_1x03_P2.54mm_Vertical | [C32713269](https://www.lcsc.com/product-detail/C32713269.html) |
| 2 | 5.1K | R1, R2 | R_0402_1005Metric | [C25905](https://www.lcsc.com/product-detail/C25905.html) |
| 2 | 27 | R3, R4 | R_0402_1005Metric | [C25100](https://www.lcsc.com/product-detail/C25100.html) |
| 2 | 1K | R5, R7 | R_0402_1005Metric | [C11702](https://www.lcsc.com/product-detail/C11702.html) |
| 2 | 10K | R6, R8 | R_0402_1005Metric | [C60490](https://www.lcsc.com/product-detail/C60490.html) |
| 2 | SW_Push | SW1, SW2 | SW_Push_SPST_NO_Alps_SKRK | [C720477](https://www.lcsc.com/product-detail/C720477.html) |
| 1 | RP2040 | U1 | QFN-56-1EP_7x7mm_P0.4mm_EP3.2x3.2mm | [C2040](https://www.lcsc.com/product-detail/C2040.html) |
| 1 | W25Q128JVS | U3 | Winbond_USON-8-1EP_3x2mm_P0.5mm_EP0.2x1.6mm | [C2456208](https://www.lcsc.com/product-detail/C2456208.html) |
| 1 | MCP1700x-330xxTT | U4 | SOT-23 | [C39051](https://www.lcsc.com/product-detail/C39051.html) |
| 1 | 12MHz | Y1 | Crystal_SMD_3225-4Pin_3.2x2.5mm | [C9002](https://www.lcsc.com/product-detail/C9002.html) |

Estimated price: $50.84
