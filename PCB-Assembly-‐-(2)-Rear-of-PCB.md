## 1. Solder Female Headers to the PCB
- Insert all female headers into your PCB in the correct locations.
- Plug the Teensy into the headers (without soldering yet) to align everything flat and square.
- Solder the headers to the PCB while the Teensy holds them in place. This helps prevent misalignment.
- Once all headers are secure, remove the Teensy and finish your solder joints if needed.

![Teensy 4.1 Female Headers on PCB](https://github.com/user-attachments/assets/0c70309a-ac64-4115-8323-22d0dc1042d3)

## 2. Sockets
- Solder 2 x 18-pin IC sockets to the PCB. Check that the socket alignment matches the PCB footprint. Each socket faces a different direction. 
![mcp23008_positions](https://github.com/user-attachments/assets/280885d5-eb35-4baf-8604-2b6ca924dd77)

- The arrow on the picture below shows the indentation on the socket that should match the indentation mark on the component footprint on the PCB.
![socket_18_pin](https://github.com/user-attachments/assets/efc6a705-a482-4453-8d89-a9889db23719)

- Solder 1 x 28-pin IC socket to the PCB. Check that the socket alignment matches the PCB footprint. The arrow on the picture below shows the indentation on the socket that should match the indentation mark on the component footprint on the PCB. Depending on the length of the socket leads, trim the leads to reduce the chance of the leads touching the back of the display. 

![mcp23017_indent_position](https://github.com/user-attachments/assets/ff212b79-17fb-4519-82a9-6128392f7056)

### 3. Opto-isolator
- Solder the opto-isolator to the PCB. Check the alignment to ensure the opto-isolator is oriented correctly. The picture below shows the dot on the opto-isolator that should match the position of the dot on the PCB.

![opto_isolator_position](https://github.com/user-attachments/assets/1f2f5096-4208-4206-8dd6-b01e88a8be18)

- PCB with sockets and optocoupler:
![pcb_sockets_opto](https://github.com/user-attachments/assets/7c6bd3e9-0010-497d-a0d0-2c693b7a4114)


## 4. Solder Capacitors

- Solder capacitors to the PCB. They are not polarized, so orientation doesn't matter
- Four capacitors (C9, 10, C25, C26) are 1nF.
- The remaining the capacitors are all 100nF. This diagram shows the position of all the capacitors outlined in red:

![tm_capacitor_positions](https://github.com/user-attachments/assets/ec20ea1a-52b2-40b4-b836-af5f636478b4)

- PCB after capacitors have been soldered:
![pcb_sockets_caps](https://github.com/user-attachments/assets/a2f4b205-6a1e-444b-a63d-c9cbac7a0c00)


## 5. Solder Resistors
- :warning: WARNING: DO NOT SOLDER SOLDER RESISTORS R1, R2, R3, R4 TO THE PCB. :warning: 
- THESE RESISTORS SHOULD NOT BE POPULATED.

![resistor-1k-positions](https://github.com/user-attachments/assets/479238d9-6849-4435-91b8-e5cbdfa0a232)

- Solder the 1K vertical resistor (R6) to the PCB:

![resistor-1k-vert-positions](https://github.com/user-attachments/assets/a2f2e0a7-4dac-41ca-8f22-5cc998951779)

- Solder the 4.7K resistors (R7, R8) to the PCB:

![resistor-4k7-positions](https://github.com/user-attachments/assets/62dab001-e371-4a60-b2af-3d72b72baa3c)

- Solder the 100 Ohm resistor (R5) to the PCB:
![resistor-100R-position](https://github.com/user-attachments/assets/0d35ff44-8518-44c7-b533-3ef45ccb8802)

## 6. Solder Header Connectors

- Solder 2-pin header connectors to the PCB. Match the connector orientation with the footprint on the PCB.
![XH_2-pin_connectors](https://github.com/user-attachments/assets/0ecdf37d-9fdd-45e4-b4a9-2b91677a1d53)

- Solder 3-pin header connector to the PCB. Match the connector orientation with the footprint on the PCB.
![XH_3-pin_connectors](https://github.com/user-attachments/assets/c762fdda-74ee-4639-9a21-2a74af15b464)

- Solder 4-pin header connector to the PCB. Match the connector orientation with the footprint on the PCB.

> *The 4 holes for the I2C expansion header are right next to the 4 pins for the display. Be careful to use the correct holes for the I2C connector.*

![XH_4-pin_connector](https://github.com/user-attachments/assets/8adfed6b-c252-49a3-a090-f928e1edf2f2)

- Solder 5-pin header connectors to the PCB. Match the connector orientation with the footprint on the PCB.
![XH_5-pin_connector](https://github.com/user-attachments/assets/8c357acb-1005-4250-9199-fa086f2060d2)

- Solder 10-pin header connectors to the PCB. Match the connector orientation with the footprint on the PCB.
![XH_10-pin_connector](https://github.com/user-attachments/assets/49f667bc-e328-4e32-a126-dcc175101764)

## 7. Check PCB

- Carefully check all solder connections. The display will cover some components and you will not have another chance to correct some solder joints.


