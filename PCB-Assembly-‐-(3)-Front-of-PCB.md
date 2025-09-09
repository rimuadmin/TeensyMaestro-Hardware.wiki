## 1. PCB Front Side
1. Solder the encoders to the PCB.
2. Solder push button switches to the PCB.

## 2. Display
- *Check all rear side components have been mounted before this step.*
- Solder display to PCB. Be careful that the header pins are all evenly seated on the PCB. 

> The 4 left side pins are only required for mechanical support of the display on the PCB. If you prefer, only solder one of the four pins. If the display needs to be desoldered, there are 3 less pins to desolder.

## 3. Standoffs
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

## 4. ICs
- Insert 2 x MCP23008 I/O Expanders into 18-pin sockets. Check that the chip alignment matches the PCB footprint and socket alignment.

![mcp23008_position](https://github.com/user-attachments/assets/0bf34816-b83f-432a-bd36-5271b2db108b)

- Insert 1 x MCP23017 I/O Expander into 28-pin socket. Check that the chip alignment matches the PCB footprint and socket alignment.
- Insert Teensy 4.1 into socket.

![TeensyMaestro PCB Rear with ICs](https://github.com/user-attachments/assets/b7792ddb-e34e-4729-8c98-4f3e49418dbe)

## 5. PCB Bring-Up Steps
- Visually inspect PCB for obvious defects like shorts, bad solder joints, broken traces, or mis-placed components.
- Use a multi-meter to measure conductivity between 5v, 3.3v and GND test points to make sure there are no shorts.
- Apply power to the PCB via the Teensy 4.1 USB connector.
- Use a multi-meter to measure 5v and 3.3v voltages on PCB.
- If firmware is not already loaded on the Teensy 4.1 then install the latest firmware that supports the v2 hardware.
- Restart the device.
- Check LCD displays the startup screen and subsequent screens.

