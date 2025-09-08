## Introduction
This section covers recommendations, tips and techniques that I (NV0E) used for building my TeensyMaestro. You may find other ways of wiring the connectors, or have other preferences for the rear panel of the enclosure. The following describes a set of parts and techniques that work to create a successful project. Hopefully this will help with whatever choices you make. Since I was testing multiple revisions of the PCB and determining which parts work best, one of my goals was to make it fairly easy to disconnect the PCB from the enclosure if I needed to. I didn't want to have to desolder anything to take it apart.

> All the enclosure parts listed are included in the Bill of Materials section.

You'll see in the picture below, I haven't added switches for all the header connectors, most notably the CW message buttons are not yet mounted.

![Enclosure Mounting](https://github.com/user-attachments/assets/41e99f53-3a64-43bc-919c-56dfc63ddaf5)

## Wiring Header Connectors

### Headers
There are a large number of headers on the reverse side of the board for connections to elsewhere inside the TeensyMaestro. There are some headers that must be connected (SLICE A and SLICE B), but the remainder are optional. If you use CW, you will want to wire KEY OUT, PADDLES and/or ST KEY to rear connectors and CW MSGS to momentary switches elsewhere in the enclosure. 

The PCB is designed to hold JST-XH sockets for the headers. These are readily available in pre-wired packs from Amazon. If another connector type is preferred, these could be substituted with any 2.54mm pitch socket.

| Header      | Purpose |
| :---------- | :---------------------------------- |
| SLICE A     | A 5-pin connector for 5V, GND, Phase A, GND and Phase B that connects to the large encoder on the left side. |
| SLICE B     | A 5-pin connector for 5V, GND, Phase A, GND and Phase B that connects to the large encoder on the right side. |
| TUNE        | A 2-pin connector for a Tune switch mounted in the enclosure. |
| KEY OUT     | A 2-pin connector for a rear-panel connector for CW Key output. This output uses an opto-coupler for electrical isolation. |
| PTT SW      | A 2-pin connector that can optionally be connected to a momentary contact push-to-talk switch that can be mounted in the enclosure. |
| PTT IN      | A 2-pin connector that can optionally be connected to a rear-panel connector for a foot-switch. |
| SIDE TONE   | A 2-pin connector for a speaker or side-tone amplifier and speaker. |
| ST KEY      | A 2-pin connector for a rear-panel connector for a CW straight key. |
| PADDLES     | A 3-pin connector for DOT (Tip), GND (Shield), DASH (Ring), which connect to a rear-panel connector for CW paddles. |
| I2C         | A 4-pin connector for SDA, SCL, GND, 3.3V that can be used for future expansion of the I2C bus to another internal PCB. |
| ON_OFF      | A 2-pin connector for a momentary contact switch to turn the TeensyMaestro on or off. |
| PROGRAM     | A 2-pin connector for a momentary contact switch to put the Teensy 4.1 into programming mode. |
| MIC_PROFILE | A 2-pin connector that can be connected to a 3PDT switch for switching between two mics and two Flex mic profiles. |
| CW_MSGS, ACC8, ACC9 | A 10-pin connector for connection to GND and 6 CW message playback buttons mounted in the enclosure. Two additional accessory pins are included for future use. |
| ACC0 - ACC7   | A 10-pin connector for GND and 8 accessory pins for future use. |

## Rear Panel Connectors

![Rear Enclosure Panel](https://github.com/user-attachments/assets/ba0d0e36-c4c1-4af3-a35b-8582a7451a23)

For DIY makers, using circular connectors helps make a good looking enclosure. It's much easier to drill a perfectly round hole than it is to cut a perfect square. Using a Step Bit allows you to drill large sized holes. Here's a step bit that is large enough for the rear panel connectors listed below: https://www.amazon.com/dp/B076QC5BWR

### Internal USB Cable
The TeensyMaestro must be powered via a USB cable connected to the Teensy 4.1. There is not a lot of room between the Slice A encoder and the Teensy 4.1, but using a USB cable with 90 degree left angle connector solves this issue. https://www.amazon.com/dp/B003YKX6W2

### USB Panel Mount Connector
I chose to have a USB Type-B connector on the rear panel as they are robust connectors. This is often just referred to as a printer cable. A rear connector that has USB Type-A on the inside (matches the internal USB cable) and USB Type-B on the outside: https://www.amazon.com/dp/B0CVX68HCH

### Internal Ethernet Patch Cable
A short (1ft or less) SlimRun ethernet patch cable can be used to connect to the Teensy 4.1's RJ45. These SlimRun cables are easier to work with in tight spaces: https://www.monoprice.com/product?p_id=15133 
I then used double sided tape to stick the Teensy 4.1's RJ45 Magjack to the inside of the enclosure wall. This seems to hold as long as there isn't a lot of movement on the connectors.

### Ethernet RJ45 Panel Mount Connector
This circular connector is easy to mount in the back panel of the enclosure: https://www.amazon.com/dp/B09WM84YRF

### Rear Panel Jacks
If needed, there are several headers that can be connected to jacks on the rear panel: Paddles, ST Key, Key Out, PTT In. I used these jacks: https://www.amazon.com/dp/B0C9MDDLNG

The Key Out is polarized - make sure that the GND wire connects to the shield of the panel jack.

### Straight Key Connector Jack

The Straight Key (ST_KEY) input is marked on the PCB with KEY(T), GND(S). These describe the parts of the jack: T=Tip, S=Shield

| Purpose | 3.5mm Jack | JST-XH Header Connector Wire | Pin Number |
| ------- | ---------- | ---------------------------- | :--------: |
| --      | Ring       | --                           |     --     |
| GND     | Sleeve     | Black                        |     1      |
| KEY     | Tip        | Red                          |     2      |

![TRS Plug](https://github.com/user-attachments/assets/d1fb5192-d52a-42a1-8e51-716e5623971a)

### Paddle Connector Jack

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

## Mounting the Front Panel

![Front Panel with Encoders](https://github.com/user-attachments/assets/4a20ed3a-d56d-4aa9-aed8-b2a822d0b030)

The enclosure listed in the BOM includes a front panel that will not be used. Instead use the aluminum front panel included in this project and was ordered with the PCB.

The front panel is only colored black on the front side. All of the edges are bare aluminum. Use a black permanent magic marker to color the inside edge of the display opening, the button holes and the outside edge of the panel. This will produce a better look than leaving the raw aluminum showing. Be careful not to get magic marker on the front of the panel as it will be noticeable.

If you use black screws on the front panel you will end up with a much nicer looking TeensyMaestro. If you prefer, you could counter sink the screws. This will expose raw aluminum, so don't forget to use the black magic marker to color the counter sunk holes.

### Small Encoders
The nine small encoders are each shipped with a washer and nut. While the 8mm spacers help a lot to prevent the front panel from bowing, adding extra nuts under the front panel on each encoder will help even further. Without them, the panel can warp and compress the display when you tighten the panel nuts on the top.

1. Place panel nuts on each encoder and screw them down far enough that with the front panel in place, the nuts don't touch it.
2. Now place the panel on the controls so that it rests on the spacers and put washers and nuts on the controls. Only tighten them enough to hold the panel with no slack (i.e. just touching).
3. Next, use a small screwdriver to turn the bottom nuts until they just touch the panel.
4. Finally, tighten the top nuts hand-tight and you are done.

If you elect to build without the additional panel nuts, be careful not to tighten the panel down very much. More than finger-tight will be too much.

### Large Slice Encoders
To attach the two large slice encoders, you will need a total of 6 x 3mm diameter x 12mm long screws. I used these: https://www.amazon.com/dp/B0CLLC3G3S 

### Enclosure Screws
You will need 4 screws to attach the panel to the enclosure. Black sheet metal screws with either a button head or truss head will work well.

### Knobs
If you are using the recommended aluminum knobs, you may prefer to wrap the nine small encoder shafts with adhesive aluminum tape to improve the fit of the knobs.
