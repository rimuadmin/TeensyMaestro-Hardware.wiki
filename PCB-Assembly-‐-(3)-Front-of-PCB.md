## 1. Small Encoders
a. Solder the small encoders to the PCB.
![small_encoder_positions](https://github.com/user-attachments/assets/b03e6376-7bd0-416d-aa8b-3f8e54bfcc58)

## 2. Push Buttons
a. Solder the push button switches to the PCB.
![push_button_positions](https://github.com/user-attachments/assets/54170cc7-e9be-411b-8fcb-b05a6ec95a2e)

## 3. Display

> *Check all rear side components have been mounted before this step. You will not have another chance to add them.*

- Solder the display to PCB. Be careful that the header pins are all evenly seated on the PCB and the display is level. 

> The 4 left side pins are only required for mechanical support of the display on the PCB. If you prefer, only solder one of the four pins. If the display needs to be desoldered, there are 3 less pins to desolder.

## 4. Standoffs
- The standoffs are needed to prevent the front panel from bowing when the small encoders are tightened against the PCB. 
- The front panel needs to be kept approx. 8mm from the main board. This height can be achieved by combining a 6mm standoff, a nut and a washer.
- Before placing the standoff, screw a nut onto the thread followed by a washer. Then insert the combined standoff, nut and washer through the mounting holes from the front of the PCB and screw another nut on the rear of the PCB to hold it in place.
- Repeat for all 6 mounting holes.
- The top of the standoffs will not be attached to the front panel, but this will provide mechanical support to prevent the panel from bowing.

![PCB_standoffs](https://github.com/user-attachments/assets/9fb6b518-4c0b-4d8e-a44f-74501e0b3ddd)

Standoff measurements:

![Standoff size](https://github.com/user-attachments/assets/40e426b2-fc01-4455-9f03-967dec39fa94)

The front of the PCB should look like this:
![TeensyMaestro PCB Front](https://github.com/user-attachments/assets/60991b69-2f20-4858-8401-b8145721f2e0)

## 5. ICs
- Insert 2 x MCP23008 I/O Expanders (U4, U5) into 18-pin sockets. They are each oriented in different directions. Check that the chip alignment matches the PCB footprint and socket alignment.

Left side MCP23008 (U5):

![mcp23008_left_position](https://github.com/user-attachments/assets/e18c3ec3-82ee-42a4-949d-3a9989f256f3)

Right side MCP23008 (U4):

![mcp23008_position](https://github.com/user-attachments/assets/0bf34816-b83f-432a-bd36-5271b2db108b)

- Insert 1 x MCP23017 I/O Expander into 28-pin socket. Check that the chip alignment matches the PCB footprint and socket alignment.
- Insert Teensy 4.1 into socket.

![TeensyMaestro PCB Rear with ICs](https://github.com/user-attachments/assets/b7792ddb-e34e-4729-8c98-4f3e49418dbe)


