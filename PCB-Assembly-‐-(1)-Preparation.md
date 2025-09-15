## Introduction

> *Do not solder the display on to the front side of the PCB until all the components on the rear side of the PCB have been soldered. The display covers over component through-holes that can't be soldered after the display is in place.*

- The slice tuning encoders are attached directly to the front panel, with openings in the main PCB to allow the encoders to pass through.
- The front side of the PCB holds the display, encoders and push buttons.
- The reverse side of the PCB holds the Teensy 4.1 micro controller, I/O Expanders, header connectors, resistors and capacitors.

## 1. Prepare the Display

#### a. TFT Display Module
On the rear of the display module we see:
- 4 holes for pins on the left side marked sd_cs, sd_mosi, sd-miso and sd_sck. These are for wiring the SD Card and are not used by the TeensyMaestro circuit. 
- An SD Card holder, not used by the TeensyMaestro circuit.
- A 14-pin header on the right side that is used by the circuit.

![tft_display_rear](https://github.com/user-attachments/assets/8e3d8c80-8ec4-406c-aa4a-ec000c8ec8e1)

#### b. Remove the SD Card Holder from the Display
To fit all the necessary through-hole components onto the TeensyMaestro PCB, we had to fully utilize the available board space. One key adjustment involves removing the SD card holder that's built into the display module. There were several reasons for this:
- The SD card holder is not connected to the TeensyMaestro circuit, so it serves no functional purpose. 
- The metal casing of the SD card holder can short against the leads of through-hole components on the back of the PCB. 
- If left in place, it can cause the display to tilt or sit unevenly, making it difficult to mount the front panel flush.

#### c. Remove the Metal Cover of the SD Card Holder
- **Apply Flux** - Dab a small amount of flux on the joints to improve heat transfer and help the solder flow into the braid.
- **Add Solder to the Joints** - Reflow the existing joints by adding a small amount of fresh solder to each one.
- **Use Solder Wick** - Use solder wick to absorb the molten solder from each joint.
- **Remove the Metal Cover** - While heating the corner joints with a soldering iron, gently pry up the metal cover of the SD card holder using tweezers. Don't apply excessive force or the solder pads will lift off the FR4 PCB material.

![tft_display_rear_parts_desolder_1](https://github.com/user-attachments/assets/3b72d9eb-48de-4f68-8630-48081c2f4b5c)

#### c. Remove the SD Card Plastic Connector
- **Detach the Plastic Connector** - With the cover off, continue heating the pins while using tweezers to lift the plastic connector. 

![tft_display_rear_parts_desolder_2](https://github.com/user-attachments/assets/e5037083-bd06-44b8-8a79-8a066b1ac667)

6. **Clean the Area** - Use isopropyl alcohol and Q-tips to clean off any remaining flux or residue from the PCB.

#### d. Solder 4 Pin Header to Display
This 4-pin header is not used by the circuit, but must be added to provide mechanical support for the display on the PCB.

1. Count and mark a 4-pin section of a header strip.
2. Cut cleanly between the 4th and 5th pins.
3. Smooth edges with a file or sanding block if sharp or uneven.
4. Solder the 4 pin header to the left side of the display.
5. The pin headers on each side should now be the same height.

In this picture, the SD Card holder has been removed and the 4 pin header soldered to the left side of the display PCB:

![Remove SD Card holder from Display](https://github.com/user-attachments/assets/a33f42e5-dcbf-4924-8313-a30c69bc0561)

## 2. Solder Male Headers to the Teensy 4.1

#### a. Prepare Two 24-Pin Headers for the Long Sides
1. Count and mark two 24-pin sections on a header strip.
2. Cut cleanly between the 24th and 25th pins.
3. Smooth edges with a file or sanding block if sharp or uneven.
4. Repeat for the second 24-pin header.

#### b. Create a 5-Pin Header for GND, PROG, and ON/OFF Pins
1. Count and cut a 5-pin section.
2. Check alignment: These 5 pins go on the short side of the Teensy, opposite the USB connector (above the SD card slot area).
3. Clean up the cut edge if needed.

#### c. Create a 1-Pin Header for VUSB
1. Cut a single pin from the strip.
2. Use pliers to gently remove any excess plastic or bent pins.

#### d. Solder Male Headers to the Teensy 4.1

![Teensy 4.1 with pins](https://github.com/user-attachments/assets/1d8c77a5-99d6-493c-9914-972343cdd690)

## 3. Prepare Female Headers for the Teensy 4.1

#### a. Cut Two 24-Pin Female Headers
1. Count 25 pins on a header strip.
2. Cut on the 25th pin using side cutters. This preserves 24 usable sockets in the segment before the cut.
3. Trim plastic burrs from the cut end using a file or sandpaper if needed.
4. Repeat to create a second 24-pin female header.
5. Dry fit both on the long edges of the Teensy to verify alignment.

#### b. Cut a 5-Pin Header for GND, PROG, ON/OFF
1. Count 6 pins and cut on the 6th pin—this gives you a 5-socket segment.
2. Inspect and clean the edges to ensure all 5 sockets are usable.
3. This header will align with the 5-pin row near the SD card slot, opposite the USB port.

#### c. Cut a 1-Pin Header for VUSB
1. Cut on the 2nd pin to create a single-socket header.
2. Be gentle—cutting near the ends can sometimes crack or distort the housing.
3. Clean it up and confirm the pin is straight and usable.