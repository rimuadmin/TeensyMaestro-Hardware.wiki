## PCB Bring-Up Steps
1. Visually inspect PCB for obvious defects like shorts, bad solder joints, broken traces, or mis-placed components.
2. Check for ICs that have pins misaligned with sockets.
3. Use a multi-meter to measure conductivity between 5v, 3.3v and GND test points. There should be very high resistance between these test points. If you find any of them connected, do not power on the board. Check for shorts and correct the soldering.
4. Apply power to the PCB via the Teensy 4.1 USB connector.
5. Use a multi-meter to measure 5v and 3.3v voltages at the PCB test points.
6. If firmware is not already loaded on the Teensy 4.1 then install the latest firmware that supports the v2 hardware.
7. Restart the device.
8. Check LCD displays the startup screen and subsequent screens.