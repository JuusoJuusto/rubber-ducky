---
title: "BadUSB"
github: "https://github.com/JuusoJuusto/rubber-ducky"
description: "A compact, USB flash drive–style device featuring an ESP32-S3 microcontroller with integrated Wi-Fi and Bluetooth connectivity, alongside an onboard microSD card reader for data storage. The device connects directly to a computer via USB and supports USB HID functionality, allowing it to emulate human input devices such as a keyboard or mouse and interact with the connected PC. I am building it to get more experience with pcb's."
created_at: "2026-12-25"
total_time: "6h 54m"
---
---
title: "BadUSB"
github: "https://github.com/JuusoJuusto/rubber-ducky"
description: "A compact, USB flash drive–style device featuring an ESP32-S3 microcontroller with integrated Wi-Fi and Bluetooth connectivity, alongside an onboard microSD card reader for data storage. The device connects directly to a computer via USB and supports USB HID functionality, allowing it to emulate human input devices such as a keyboard or mouse and interact with the connected PC. I am building it to get more experience with pcb's."
created_at: "2026-12-25"
total_time: "2h 18m"
---

# December 26, 2026: Found and researched parts
<!-- fabricate:entry 7817 -->

## **Parts Research & Selection**

## **Key Components**
- Microcontroller - ESP32-S3-MINI-1-N8: : Chose the ESP32-S3 Mini as the brain of the project.
- Storage - TF Card Reader: Added a push-style microSD (TF) card slot for onboard storage.
- Status Indicator - WS2812B-2020-V6: Included an addressable RGB LED configured to blink red for status feedback, paired with a 330 Ω series resistor
- Connector - USB-A Male Port: Added a USB-A male connector for direct plug-in connection, supported by a USBLC6-2SC6 ESD protection diode and 22 Ω series data resistors.
![](https://fabricate.hackclub-assets.com/a5cbc78ab366a3df35d2dbb215292ef011ba49340c2748d2976eac03539aef4f/image-png/image.png)

**Total time spent: 2h 18m**

# December 26, 2026 (entry 2): Routed the PCB
<!-- fabricate:entry 7818 -->

### Schematic Capture (EasyEDA)

**Time spent:** *2,2*

Completed the full schematic for **Cheese Tech co.**, wiring up all parts from the BOM.

#### What's Wired Up
* **MCU & Reset/Boot:** `ESP32-S3-MINI-1-N8` (`U1`) with `BOOT` (`R3`, `C7`) and `RESET` (`R4`, `C5`) buttons.
* **USB & Protection:** `USB-212-BCW` (`USB1`) routed through `USBLC6-2SC6` (`D1`) and `22 Ω` series resistors (`R1`, `R2`) to `GPIO19` and `GPIO20`.
* **Power:** `AP2112K-3.3TRG1` (`U2`) stepping `5V` down to `3.3V`, with bulk and decoupling caps (`C1`, `C3`, `C4`).
* **Storage:** `TF PUSH` microSD slot (`CARD1`) with `100 nF` decoupling (`C6`) and `10 kΩ` pull-ups (`R5`, `R7`, `R8`, `R9`).
* **Status LED:** `WS2812B-2020-V6` (`LED2`) on `LED-DIN` with `330 Ω` series resistor (`R6`) and `100 nF` bypass cap (`C2`).

#### Next Steps
* Fix any ERC warnings and push changes to the PCB editor.
* Start component placement and routing.

![](https://fabricate.hackclub-assets.com/a267c22b5edd18553a5b41a03db2196ac3dd70bef011f8adc83910c200f7aac4/image-png/image.png)

**Total time spent: 2h 12m**

# December 26, 2026 (entry 3): PCB Layout & Routing
<!-- fabricate:entry 7915 -->

Finished placing the components, routing the traces, and adding custom silkscreen art to the board in EasyEDA.

#### What I Did
* **Component Placement:** Packed everything into a compact USB-stick form factor with the **USB-A male connector** at the bottom edge, **RESET** and **BOOT** buttons side by side in the middle, and the **ESP32-S3-MINI-1** at the top with the PCB antenna facing outward.
* **2-Layer Routing:** Routed signals across both the top (red) and bottom (blue) layers using vias to keep the board compact.
* **Custom Silkscreen:** Added the **Cheese Tech co.** branding, clear `RESET` and `BOOT` button labels, and a custom yellow **rubber ducky** graphic on the top silkscreen.

#### Next Steps
* Run a final DRC (Design Rule Check)
* Export Gerbers, BOM, and CPL files for manufacturing.

![](https://fabricate.hackclub-assets.com/d8c6d06652591d14f64e76cd175ef00265e7eef838631313df3596be4aac100e/image-png/image.png)

![](https://fabricate.hackclub-assets.com/617ea6ee39773992ae5e2b4fcb7f0e55d03738ca3b3b53ad9bbeaa6c02f322b3/image-png/image.png)

**Total time spent: 2h 24m**
