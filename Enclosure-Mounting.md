## Introduction
This section covers recommendations, tips and techniques that I (NV0E) used for building my TeensyMaestro. You may find other ways of wiring the connectors, or have other preferences for the rear panel of the enclosure. The following describes a set of parts and techniques that work to create a successful project. Hopefully this will help with whatever choices you make. Since I was testing multiple revisions of the PCB and determining which parts work best, one of my goals was to make it fairly easy to disconnect the PCB from the enclosure if I needed to. I didn't want to have to desolder anything to take it apart.

> All the enclosure parts listed are included in the Bill of Materials - 'Enclosure Mounting Parts' section.

You'll see in the picture below, I haven't added switches for all the header connectors, most notably the CW message buttons are not yet mounted.

![Enclosure Mounting](https://github.com/user-attachments/assets/41e99f53-3a64-43bc-919c-56dfc63ddaf5)

## Wiring Header Connectors

### Headers
There are a large number of headers on the reverse side of the board for connections to elsewhere inside the TeensyMaestro. We recommend that all the header connectors be soldered on the PCB, because after the display is soldered to the PCB you can't solder some of them on. 

Not all of the connectors have to be used, but having them allows future extensibility.

There are some headers that must be connected to external devices (SLICE A, SLICE B and PROGRAM), but the remainder are optional. If you use CW, you will want to wire KEY OUT, PADDLES and/or ST KEY to rear connectors and CW MSGS to momentary switches elsewhere in the enclosure. 

The PCB is designed to hold JST-XH sockets for the headers. These are readily available in pre-wired packs from Amazon. If another connector type is preferred, these could be substituted with any 2.54mm pitch socket.

| Header      | Required/Optional | Purpose |
| :---------- | :---------------- | :---------------------------------- |
| SLICE A     | Required | A 5-pin connector for 5V, GND, Phase A, GND and Phase B that connects to the large encoder on the left side. |
| SLICE B     | Required | A 5-pin connector for 5V, GND, Phase A, GND and Phase B that connects to the large encoder on the right side. |
| TUNE        | Optional | A 2-pin connector for a Tune switch mounted in the enclosure. |
| KEY OUT     | Optional | A 2-pin connector for a rear-panel connector for CW Key output. This output uses an opto-coupler for electrical isolation. |
| PTT SW      | Optional | A 2-pin connector that can be connected to a momentary contact push-to-talk switch that can be mounted in the enclosure. |
| PTT IN      | Optional | A 2-pin connector that can be connected to a rear-panel connector for a foot-switch. |
| SIDE TONE   | Optional | A 2-pin connector for a speaker or side-tone amplifier and speaker. |
| ST KEY      | Optional | A 2-pin connector for a rear-panel connector for a CW straight key. |
| PADDLES     | Optional | A 3-pin connector for DOT (Tip), GND (Shield), DASH (Ring), which connect to a rear-panel connector for CW paddles. |
| I2C         | Optional | A 4-pin connector for SDA, SCL, GND, 3.3V that can be used for future expansion of the I2C bus to another internal PCB. |
| ON_OFF      | Recommended | A 2-pin connector for a momentary contact switch to turn the TeensyMaestro on or off. |
| PROGRAM     | Required | A 2-pin connector for a momentary contact switch to put the Teensy 4.1 into programming mode. This is required for installing and upgrading the firmware. |
| MIC_PROFILE | Optional | A 2-pin connector that can be connected to a 3PDT switch for switching between two mics and two Flex mic profiles. |
| CW_MSGS, ACC8, ACC9 | Optional | A 10-pin connector for connection to GND and 6 CW message playback buttons mounted in the enclosure. Two additional accessory pins are included for future use. |
| ACC0 - ACC7   | Optional | A 10-pin connector for GND and 8 accessory pins for future use. |

## Rear Panel Connectors

![rear_enclosure_panel](https://github.com/user-attachments/assets/475e1a69-d6a5-40b3-a997-6913edda66dd)

For DIY makers, using circular connectors helps make a good looking enclosure. It's much easier to drill a perfectly round hole than it is to cut a perfect square. Using a Step Bit allows you to drill large sized holes. Here's a step bit that is large enough for the rear panel connectors listed below: https://www.amazon.com/dp/B076QC5BWR

### Internal USB Cable
The TeensyMaestro must be powered via a USB cable connected to the Teensy 4.1. There is not a lot of room between the Slice A encoder and the Teensy 4.1, but using a USB cable with 90 degree left angle connector solves this issue. https://www.amazon.com/dp/B003YKX6W2

![USB LH Connector](https://github.com/user-attachments/assets/80c66446-fd99-4a2d-8187-c2a277a889a8)

### USB Panel Mount Connector
I chose to have a USB Type-B connector on the rear panel as they are robust connectors. This is the same USB connector as used on printers. A rear connector that has USB Type-A on the inside (matches the internal USB cable) and USB Type-B on the outside: https://www.amazon.com/dp/B0CVX68HCH

![USB-Type-A_to_USB-B](https://github.com/user-attachments/assets/2385debd-95dc-4cd6-b5c4-ddf2c8827c83)

Some builders prefer to use USB-C for the external connector as that is rapidly becoming the standard, especially in some regions like the EU.

### RJ45 Ethernet Connector

This circular connector is easy to mount in the back panel of the enclosure: https://www.amazon.com/dp/B09WM84YRF

A short (1ft or less) SlimRun ethernet patch cable can be used to connect to the Teensy 4.1's RJ45. These SlimRun cables are easier to work with in tight spaces: https://www.monoprice.com/product?p_id=15133 

I then used double sided tape to stick the Teensy 4.1's RJ45 Magjack to the inside of the enclosure wall. This seems to hold as long as there isn't a lot of movement on the connectors.

![RJ45_Connector](https://github.com/user-attachments/assets/18e4a589-0417-43d2-9ba4-ca91b0b37db8)

### Power Switch
The power switch is a momentary action switch. Click once to turn off, click again to turn on. I used this switch: https://www.amazon.com/dp/B09BKXT1J1

### PPT In
This connector is useful if you want to connect a foot switch to activate PTT. RCA Phono connectors are the most commonly used connector for PTT switches. I used these: https://www.amazon.com/dp/B093YX4L9X

### Program Switch
The program switch is a momentary action switch. It is required so that the firmware can be installed and updated in the future. I used this switch: https://www.amazon.com/dp/B09BKXT1J1

### Key Out Connector Jack
I used these jacks: https://www.amazon.com/dp/B0C9MDDLNG

The Key Out is polarized - make sure that the GND wire connects to the shield of the panel jack.

| Purpose | 3.5mm Jack | JST-XH Header Connector Wire | Pin Number |
| ------- | ---------- | ---------------------------- | :--------: |
| --      | Ring       | --                           |     --     |
| GND     | Sleeve     | Black                        |     1      |
| KEY     | Tip        | Red                          |     2      |

![TRS Plug](https://github.com/user-attachments/assets/d1fb5192-d52a-42a1-8e51-716e5623971a)

### Straight Key Connector Jack

I used these jacks: https://www.amazon.com/dp/B0C9MDDLNG

The Straight Key (ST_KEY) input is marked on the PCB with KEY(T), GND(S). These describe the parts of the jack: T=Tip, S=Shield

| Purpose | 3.5mm Jack | JST-XH Header Connector Wire | Pin Number |
| ------- | ---------- | ---------------------------- | :--------: |
| --      | Ring       | --                           |     --     |
| GND     | Sleeve     | Black                        |     1      |
| KEY     | Tip        | Red                          |     2      |

![TRS Plug](https://github.com/user-attachments/assets/d1fb5192-d52a-42a1-8e51-716e5623971a)

### Paddle Connector Jack

I used these jacks: https://www.amazon.com/dp/B0C9MDDLNG

The paddle connector needs to be wired correctly to work. See the chart below for the pinout and wiring colors. The PCB is marked with DOT(T), GND(S), DSH(R). These describe the parts of the jack: T=Tip, S=Shield, R=Ring

| Purpose | 3.5mm Jack | JST-XH Header Connector Wire | Pin Number |
| ------- | ---------- | ---------------------------- | :--------: |
| DASH    | Ring       | Red                          |     1      |
| GND     | Sleeve     | Black                        |     2      |
| DOT     | Tip        | Yellow                       |     3      |

![TRS Plug](https://github.com/user-attachments/assets/d1fb5192-d52a-42a1-8e51-716e5623971a)

## Internal Connections

### Mini Speaker for Sidetone
This mini speaker can be connected to the side tone header connector, and then use double sided tape to stick it to the inside wall of the enclosure: https://www.amazon.com/dp/B07FTB281F

### Slice Encoder Connections
The large slice encoders have long leads attached that make cable management inside the enclosure difficult. I trimmed the length of the leads, soldered the XH connector wires and covered the connections with heatshink tubing. See the chart below for the header pin outs and wire color mapping.

| Purpose | Encoder Wire | JST-XH Header Connector Wire | Pin Number |
| ------- | ------------ | ---------------------------- | :--------: |
| Phase A | Green        | Black                        |     1      |
| GND     | Shield       | Red                          |     2      |
| GND     | Black        | White                        |     3      |
| +5V     | Red          | Yellow                       |     4      |
| Phase B | White        | Orange                       |     5      |
