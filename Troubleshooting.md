### Activity LED on the Ethernet RJ45 Mag Jack does not blink

**Symptoms:** The TeensyMaestro works correctly but the LEDs on the Teensy4.1 MagJack connector do not light up. 

**Resolution:** This is caused when the 6-pin ribbon cable is connected to the Teensy 4.1 with the wrong orientation. Reverse the connection and the LED will blink when there is network activity.

This picture shows the correct orientation of the ribbon cable connector:
![teensy4 1_ethernet](https://github.com/user-attachments/assets/a2f50fae-d1fd-457a-b281-0994a5eb8146)

The Teensy 4.1 MagJack activity LED:

![teensy4 1_magjack](https://github.com/user-attachments/assets/be8a533e-4070-4c44-8a68-513f85e11473)

