# TeensyMaestro Front Panel and PCB

![Assembled TeensyMaestro](https://github.com/user-attachments/assets/722b6c0d-8b86-4e4a-bb2e-720ae0d83399)

## What Is TeensyMaestro?
The TeensyMaestro is a custom-built hardware controller first designed by Len (KD0RC) to interface with FlexRadio transceivers - specifically models in the 6000 and 8000 series. It performs some, but not all, of the common functions that the SmartSDR app or the Flex Maestro perform. The name TeensyMaestro comes from its core component: the Teensy 4.1 microcontroller, which powers the device. Len's initial version was built using point-to-point wiring which presented a challenge for builders. Len (KD0RC) and Simon (NV0E) have created a PCB and matching front panel that simplifies the build process. 

## What Is This Project?
This repository describes the version 2 PCB and Front Panel hardware. The intent of this PCB is to simplify the build process, make it easier to produce a polished final product, and replace some components with less expensive alternatives. It has detailed instructions that describe how to order parts, build and assemble a TeensyMaestro using the version 2 hardware. 

Len's documentation for hardware version 1, along with firmware that supports all versions, is available here:

[TeensyMaestro for Flex 6000 Radios](https://github.com/KD0RC/Teensy-Maestro-for-Flex-6000-radios)

Len's GitHub page has a detailed user manual that explains how to use the TeensyMaestro.

## Design Features
- A main PCB that simplifies building the Teensy Maestro and minimizes wiring errors.
- A front panel that matches the main PCB that can be fabricated by a PCB manufacturer in aluminum or FR4, with a black finish. The front panel holes exactly align with the main PCB encoders, display and switches. This inexpensive option will allow a builder to achieve a refined, professional finish.
- Through-hole components to simplify assembly.
- PCB headers to connect to the rear panel connectors.
- I2C bus header for future extensibility.
- Optocoupler on key-out connector for electrical isolation from the radio.
- Reduced BOM cost due to part substitution.

## Main PCB
Front:
![TeensyMaestro PCB Front](https://github.com/user-attachments/assets/610bfe85-aaf8-4725-94ed-b9faa8a8bfaf)

Rear:
![PCB Rear](https://github.com/user-attachments/assets/284e7eed-440e-4d6f-85b3-aa1c6be4d7d7)