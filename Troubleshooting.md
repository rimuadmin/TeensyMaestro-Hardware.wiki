## 1. Activity LED on the Ethernet RJ45 Mag Jack does not blink

### :jigsaw: Symptoms:
The TeensyMaestro works correctly but the LEDs on the Teensy4.1 MagJack connector do not light up. 

### :hammer_and_wrench: Resolution:
This is caused when the 6-pin ribbon cable is connected to the Teensy 4.1 with the wrong orientation. Reverse the connection and the LED will blink when there is network activity.

This picture shows the correct orientation of the ribbon cable connector:
![teensy4 1_ethernet](https://github.com/user-attachments/assets/a2f50fae-d1fd-457a-b281-0994a5eb8146)

The Teensy 4.1 MagJack activity LED:

![teensy4 1_magjack](https://github.com/user-attachments/assets/be8a533e-4070-4c44-8a68-513f85e11473)

## 2. Intermittent Responses from Slice Tuner Optical Encoders

### :jigsaw: Symptoms:
After powering up the Teensy Maestro, neither slice tuning encoder works immediately. Once working they stutter when tuning.

### :books: Explanation:
Not all Optical Encoders purchased from Amazon with the same part number are identical. Internally they have very different circuit boards. While both use a 7805 5v linear voltage regulator, some encoders work reliably with a 5v supply and others do not. 

### :hammer_and_wrench: Resolution:
Summary: Take apart the encoder, compare the images below with the PCB and if it matches, de-solder the voltage regulator and replace with a 10 ohm resistor. That will allow the encoder to work with 5v (but no higher voltage).

Here are the steps:
1. Cut the two leads indicated with red arrows.
2. Apply some fresh solder and soldering iron to the heatsink tab.
3. After a few seconds the solder will flow under the 7805 and it can be lifted off with tweezers.
4. De-solder the cut lead stubs and clean up.

![img-2486-jpg](https://github.com/user-attachments/assets/9a58900f-a4b8-41b2-8e60-29741b5d77f8)

5. There are 0805 resistor pads (R5) conveniently located to bypass the 7805.
6. In this example a leaded 10 Ohm resistor was used to provide in-rush protection.

![img-2487-jpg](https://github.com/user-attachments/assets/0506c10e-1899-49ae-8a22-a5cad3252009)

After reassembly, modify the voltage rating on the label to say 5v. The encoders will no longer support voltages higher than 5v.

### :pray: Acknowledgements
This remedy was provided by Jonathan (G4LVV) who had experienced this issue and figured out a solution.
