## Introduction

> *Do not solder the display on to the front side of the PCB until all the components on the rear side of the PCB have been soldered. The display covers over component through-holes that can't be soldered after the display is in place.*

- The slice tuning encoders are attached directly to the front panel, with openings in the main PCB to allow the encoders to pass through.
- The front side of the PCB holds the display, encoders and push buttons.
- The reverse side of the PCB holds the Teensy 4.1 micro controller, I/O Expanders, header connectors, resistors and capacitors.

## 1. Prepare the Display

#### 1a. Remove the SD Card Holder from the Display
To fit all the necessary through-hole components onto the TeensyMaestro PCB, we had to fully utilize the available board space. One key adjustment involves removing the SD card holder that's built into the display module. There were several reasons for this:
- The SD card holder is not connected to the TeensyMaestro circuit, so it serves no functional purpose. 
- The metal casing of the SD card holder can short against the leads of through-hole components on the back of the PCB. 
- If left in place, it can cause the display to tilt or sit unevenly, making it difficult to mount the front panel flush.

**Steps to Remove the SD Card Holder:**
1. **Apply Flux** - Dab a small amount of flux on the joints to improve heat transfer and help the solder flow into the braid.
2. **Add Solder to the Joints** - Reflow the existing joints by adding a small amount of fresh solder to each one.
3. **Use Solder Wick** - Use solder wick to absorb the molten solder from each joint.
4. **Remove the Metal Cover** - While heating the corner joints with a soldering iron, gently pry up the metal cover of the SD card holder using tweezers. Don't apply excessive force or the solder pads will lift off the FR4 PCB material.
5. **Detach the Plastic Connector** - With the cover off, continue heating the pins while using tweezers to lift the plastic connector. 
6. **Clean the Area** - Use isopropyl alcohol and Q-tips to clean off any remaining flux or residue from the PCB.

#### 1b. Solder 4 Pin Header to Display
This 4-pin header is not used by the circuit, but must be added to provide mechanical support for the display on the PCB.

1. Count and mark a 4-pin section of a header strip.
2. Cut cleanly between the 4th and 5th pins.
3. Smooth edges with a file or sanding block if sharp or uneven.
4. Solder the 4 pin header to the left side of the display.
5. The pin headers on each side should now be the same height.

In this picture, the SD Card holder has been removed and the 4 pin header soldered to the left side of the display PCB:

![Remove SD Card holder from Display](https://github.com/user-attachments/assets/a33f42e5-dcbf-4924-8313-a30c69bc0561)

## 2. Solder Male Headers to the Teensy 4.1

#### 2a. Prepare Two 24-Pin Headers for the Long Sides
1. Count and mark two 24-pin sections on a header strip.
2. Cut cleanly between the 24th and 25th pins.
3. Smooth edges with a file or sanding block if sharp or uneven.
4. Repeat for the second 24-pin header.

#### 2b. Create a 5-Pin Header for GND, PROG, and ON/OFF Pins
1. Count and cut a 5-pin section.
2. Check alignment: These 5 pins go on the short side of the Teensy, opposite the USB connector (above the SD card slot area).
3. Clean up the cut edge if needed.

#### 2c. Create a 1-Pin Header for VUSB
1. Cut a single pin from the strip.
2. Use pliers to gently remove any excess plastic or bent pins.

#### 2d. Solder Male Headers to the Teensy 4.1

![Teensy 4.1 with pins](https://github.com/user-attachments/assets/1d8c77a5-99d6-493c-9914-972343cdd690)

## 3. Prepare Female Headers for the Teensy 4.1

#### 3a. Cut Two 24-Pin Female Headers
1. Count 25 pins on a header strip.
2. Cut on the 25th pin using side cutters. This preserves 24 usable sockets in the segment before the cut.
3. Trim plastic burrs from the cut end using a file or sandpaper if needed.
4. Repeat to create a second 24-pin female header.
5. Dry fit both on the long edges of the Teensy to verify alignment.

#### 3b. Cut a 5-Pin Header for GND, PROG, ON/OFF
1. Count 6 pins and cut on the 6th pin—this gives you a 5-socket segment.
2. Inspect and clean the edges to ensure all 5 sockets are usable.
3. This header will align with the 5-pin row near the SD card slot, opposite the USB port.

#### 3c. Cut a 1-Pin Header for VUSB
1. Cut on the 2nd pin to create a single-socket header.
2. Be gentle—cutting near the ends can sometimes crack or distort the housing.
3. Clean it up and confirm the pin is straight and usable.

## 4. Solder Female Headers to the PCB
1. Insert all female headers into your PCB in the correct locations.
2. Plug the Teensy into the headers (without soldering yet) to align everything flat and square.
3. Solder the headers to the PCB while the Teensy holds them in place. This helps prevent misalignment.
4. Once all headers are secure, remove the Teensy and finish your solder joints if needed.

![Teensy 4.1 Female Headers on PCB](https://github.com/user-attachments/assets/0c70309a-ac64-4115-8323-22d0dc1042d3)

## 5. PCB Rear Side - Sockets
1. Solder 2 x 18-pin IC sockets to the PCB. Check that the socket alignment matches the PCB footprint. The arrow on the picture below shows the indentation on the socket that should match the indentation mark on the component footprint on the PCB.

![mcp23008_positions](https://github.com/user-attachments/assets/280885d5-eb35-4baf-8604-2b6ca924dd77)

![socket_18_pin](https://github.com/user-attachments/assets/efc6a705-a482-4453-8d89-a9889db23719)

2. Solder 1 x 28-pin IC socket to the PCB. Check that the socket alignment matches the PCB footprint. The arrow on the picture below shows the indentation on the socket that should match the indentation mark on the component footprint on the PCB. Depending on the length of the socket leads, trim the leads to reduce the chance of the leads touching the back of the display. 

![mcp23017_indent_position](https://github.com/user-attachments/assets/ff212b79-17fb-4519-82a9-6128392f7056)

3. Solder the opto-isolator to the PCB. Check the alignment to ensure the opto-isolator is oriented correctly. The picture below shows the dot on the opto-isolator that should match the position of the dot on the PCB.

![opto_isolator_position](https://github.com/user-attachments/assets/1f2f5096-4208-4206-8dd6-b01e88a8be18)

## 6. Solder Capacitors

1. Solder capacitors to the PCB. All the capacitors are the same value and they are not polarized, so orientation doesn't matter. This diagram shows the position of all the capacitors outlined in red:
![tm_capacitor_positions](https://github.com/user-attachments/assets/ec20ea1a-52b2-40b4-b836-af5f636478b4)

## 7. Solder Resistors

1. Solder the 1K horizontal resistors (R1, R2, R3, R4) to the PCB:
![resistor-1k-positions](https://github.com/user-attachments/assets/479238d9-6849-4435-91b8-e5cbdfa0a232)

2. Solder the 1K vertical resistor (R6) to the PCB:
![resistor-1k-vert-positions](https://github.com/user-attachments/assets/a2f2e0a7-4dac-41ca-8f22-5cc998951779)

3. Solder the 4.7K resistors (R7, R8) to the PCB:
![resistor-4k7-positions](https://github.com/user-attachments/assets/62dab001-e371-4a60-b2af-3d72b72baa3c)

4. Solder the 100 Ohm resistor (R5) to the PCB:
![resistor-100R-position](https://github.com/user-attachments/assets/0d35ff44-8518-44c7-b533-3ef45ccb8802)

## 8. Solder Header Connectors

1. Solder 2-pin header connectors to the PCB. Match the connector orientation with the footprint on the PCB.
![XH_2-pin_connectors](https://github.com/user-attachments/assets/0ecdf37d-9fdd-45e4-b4a9-2b91677a1d53)

2. Solder 3-pin header connector to the PCB. Match the connector orientation with the footprint on the PCB.
![XH_3-pin_connectors](https://github.com/user-attachments/assets/c762fdda-74ee-4639-9a21-2a74af15b464)

3. Solder 4-pin header connector to the PCB. Match the connector orientation with the footprint on the PCB.

> *The 4 holes for the I2C expansion header are right next to the 4 pins for the display. Be careful to use the correct holes for the I2C connector.*

![XH_4-pin_connector](https://github.com/user-attachments/assets/8adfed6b-c252-49a3-a090-f928e1edf2f2)

4. Solder 5-pin header connector to the PCB. Match the connector orientation with the footprint on the PCB.
![XH_5-pin_connector" (https://github.com/user-attachments/assets/8c357acb-1005-4250-9199-fa086f2060d2)

5. Solder remaining header connectors to the PCB. Match the connector orientation with the footprint on the PCB.


## 9. Check PCB

1. Carefully check all solder connections. The display will cover some components and you will not have another chance to correct some solder joints.

## 10. PCB Front Side
1. Solder the encoders to the PCB.
2. Solder push button switches to the PCB.

## 11. Display
- *Check all rear side components have been mounted before this step.*
- Solder display to PCB. Be careful that the header pins are all evenly seated on the PCB. 

> The 4 left side pins are only required for mechanical support of the display on the PCB. If you prefer, only solder one of the four pins. If the display needs to be desoldered, there are 3 less pins to desolder.

## 12. Standoffs
- The standoffs are recommended to prevent the front panel from bowing when the small encoders are tightened against the PCB. 
- The front panel needs to be kept approx. 8mm from the main board. This height can be obtained by combining a 6mm standoff, a nut and a washer.
- Before placing the standoff, screw a nut onto the thread followed by a washer. Then insert the combined standoff, nut and washer through the mounting holes from the front of the PCB and screw another nut on the rear of the PCB to hold it in place.
- Repeat for all 6 mounting holes.
- The top of the standoffs will not be attached to the front panel, but this will provide mechanical support to prevent the panel from bowing.

![PCB_standoffs](https://github.com/user-attachments/assets/9fb6b518-4c0b-4d8e-a44f-74501e0b3ddd)

Standoff measurements:

![Standoff size](https://github.com/user-attachments/assets/40e426b2-fc01-4455-9f03-967dec39fa94)

The front of the PCB should look like this:
![TeensyMaestro PCB Front](https://github.com/user-attachments/assets/60991b69-2f20-4858-8401-b8145721f2e0)


## 13. ICs
- Insert 2 x MCP23008 I/O Expanders into 18-pin sockets. Check that the chip alignment matches the PCB footprint and socket alignment.

![mcp23008_position](https://github.com/user-attachments/assets/0bf34816-b83f-432a-bd36-5271b2db108b)

- Insert 1 x MCP23017 I/O Expander into 28-pin socket. Check that the chip alignment matches the PCB footprint and socket alignment.
- Insert Teensy 4.1 into socket.

![TeensyMaestro PCB Rear with ICs](https://github.com/user-attachments/assets/b7792ddb-e34e-4729-8c98-4f3e49418dbe)

## 14. PCB Bring-Up Steps
- Visually inspect PCB for obvious defects like shorts, bad solder joints, broken traces, or mis-placed components.
- Use a multi-meter to measure conductivity between 5v, 3.3v and GND test points to make sure there are no shorts.
- Apply power to the PCB via the Teensy 4.1 USB connector.
- Use a multi-meter to measure 5v and 3.3v voltages on PCB.
- If firmware is not already loaded on the Teensy 4.1 then install the latest firmware that supports the v2 hardware.
- Restart the device.
- Check LCD displays the startup screen and subsequent screens.

