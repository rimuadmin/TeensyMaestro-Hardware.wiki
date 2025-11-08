### Main PCB
| Item                                        | Qty   | URL                                                                                            |
| :------------------------------------------ | ----: | :----------------------------------------------------------------------------------------------|
| Teensy 4.1                                  |   1   | The same board is available from either Digikey or AdaFruit: <ul><li>https://www.digikey.com/en/products/detail/sparkfun-electronics/16771/12180099</li><li>https://www.adafruit.com/product/4622</li></ul>The Teensy 4.1 and Ethernet kit are available in a single kit from Amazon: <ul><li>https://www.amazon.com/PJRC-Cortex-M7-iMXRT1062-Microcontroller-Development/dp/B08RSCFBNF</li></ul>*Warning: Be careful not to purchase the 'Teensy 4.1 without Ethernet' as that board doesn't have an Ethernet PHY chip and can't be used for this project.* |
| Teensy 4.1 Ethernet kit                     |   1   | https://www.digikey.com/en/products/detail/sparkfun-electronics/18615/15775140<p><i>You don't need this if you ordered the combination Teensy 4.1 and Ethernet kit from Amazon</i>                 |
| MicroSD card, 16 to 64 GB, A1, UHS I, U1    |   1   | The card only needs to hold a single configuration file, and so it doesn't need to be large capacity. Smaller capacity cards (32 GB or less) formatted as FAT32 are ideal. Larger capacity cards (i.e. 64 GB, A1, UHS I, U1) formatted as exFAT are known to work as well. |
| Main PCB                                    |   1   | See [Ordering the PCB and Front Panel](https://github.com/rimuadmin/TeensyMaestro-Hardware/wiki/Ordering-the-PCB-and-Front-Panel) wiki page.                                              |
| Front Panel (either Aluminum or FR4)        |   1   | See [Ordering the PCB and Front Panel](https://github.com/rimuadmin/TeensyMaestro-Hardware/wiki/Ordering-the-PCB-and-Front-Panel) wiki page.                                              |
| MCP23008 I/O Expander                       |   2   | https://www.digikey.com/en/products/detail/microchip-technology/MCP23008-E-P/735951            |
| MCP23017 I/O Expander                       |   1   | https://www.digikey.com/en/products/detail/microchip-technology/mcp23017-e-sp/894272           |
| LTV-817 Optoisolator                        |   1   | https://www.digikey.com/en/products/detail/liteon/LTV-817/385836                               |
| 1nF THT MMC Capacitors                      |   4   |                                                                                                |
| 100nF THT MMC Capacitors                    |   59  | Buy one pack: https://www.amazon.com/dp/B08B3VCK42                                             |
| 1K Resistors (1/4 W through-hole)           |   5   | 1K Ohm resistors                                                                               |
| 4K7 Resistors (1/4 W through-hole)          |   2   | 4.7K Ohm resistors                                                                             |
| 100R Resistors (1/4 W through-hole)         |   1   | 100 Ohm resistor                                                                               |
| 4.0in 480x320 TFT Touch Screen LCD          |   1   | https://www.amazon.com/dp/B0CKRJ81B5                                                           |
| Enclosure                                   |   1   | The same enclosure is available from either Amazon or Digikey: <ul><li>https://www.amazon.com/dp/B005T58ZTO</li><li>https://www.digikey.com/en/products/detail/bud-industries/pc-11491/439698</li></ul>This enclosure comes with a front panel that will be replaced by the front panel in this project. |
| Slice Tuning Knobs (32mm diameter)          |   2   | https://www.amazon.com/dp/B09CDNKMKD                                                           |
| Slice Tuning Rotary Encoders 600 PPR        |   2   | These are the two large encoders used to tune each Slice, that the main PCB sits in between. https://www.amazon.com/dp/B01MZ4V1XP                                                           |
| Bourns Rotary Encoders 20 PPR 6mm x 20mm    |   9   | These are the smaller encoders that are soldered on to the main PCB. https://www.digikey.com/en/products/detail/bourns-inc/PEC11L-4120F-S0020/4699171               |
| Additional M7 x 0.75mm nuts for encoders    |   9   | Buy one pack of https://www.amazon.com/dp/B0CN2JCNFY                                           |
| MEC Switches 3ETH9 Pushbutton 12mm          |   4   | https://www.digikey.com/en/products/detail/mec-switches/3ETH9-12-0/5253118                     |
| Black Aluminum 6mm shaft, 17mm wide knobs   |   9   | Buy three packs of https://www.amazon.com/dp/B07TXYBB7Z							     	       |
| <ul><li>9 x 2-pin JST-XH Headers</li><li>1 x 3-pin JST-XH Headers</li><li>1 x 4-pin JST-XH Headers</li><li>2 x 5-pin JST-XH Headers</li><li>2 x 10-pin JST-XH Headers</li></ul>                |   15   | Buy one pack containing multiple sizes: https://www.amazon.com/gp/product/B0DS2GHWRS               |
| 40 Pin 2.54mm Single Row Male Header        |   1   | Buy one pack containing 30 pieces & cut pieces to length: https://www.amazon.com/dp/B0F2FL972R <p>(if out of stock see alternative parts list) |
| 40 Pin 2.54mm Single Row Female PCB Header  |   1   | Buy one pack containing 60 pieces & cut pieces to length: https://www.amazon.com/dp/B07CGGSDWF <p>(if out of stock see alternative parts list) |
| DIP IC Socket 18 pin                        |   2   |  |
| DIP IC Socket 28 pin                        |   1   |  | 
| M2.5 x 6mm + 6mm brass hex spacer standoffs |   6   | https://www.amazon.com/dp/B08F2F96HM                                                           |
| M2.5 Head Machine Screws Nuts Washers       |   1   | https://www.amazon.com/dp/B07CLQFQ4C                                                           | 

### Alternative PCB Parts
| Item                                        | Qty   | URL                                                                                            |
| :------------------------------------------ | ----: | :----------------------------------------------------------------------------------------------|
| CL170844FR 6mm D-shaft Knob - Grey          |   9   | These have a line on the top and side, so may not be suitable for the Teensy Maestro, but they are available in multiple colors and fit well. This link is for the grey color option: https://www.digikey.com/en/products/detail/cliff-electronic-components-ltd/CL170844FR/19559125 |
| 2-pin JST-XH Headers and wires              |   9   | These have a longer (50cm) and heavier (22AWG) wire. If you are frequently opening the enclosure, these are more robust and easier to work with. https://www.amazon.com/dp/B0BW9VGY7D  |
| 3-pin JST-XH Headers and wires              |   1   | These have a longer (50cm) and heavier (22AWG) wire. If you are frequently opening the enclosure, these are more robust and easier to work with. https://www.amazon.com/dp/B0BW9VGY7D  |
| Slice Tuning Knobs (34mm diameter)          |   2   | These have a slightly larger diameter but have an arrow on the top side. https://www.amazon.com/dp/B07TY32628       |
| 40 Pin 2.54mm Male and Female Header Connectors |   1   | Buy one pack containing 30 pieces & cut pieces to length: https://www.amazon.com/dp/B01MQ48T2V     |

### Enclosure Mounting Parts
The maker has a lot of flexibility in how the PCB is wired internally and what connectors to use. You may find it more economical to purchase the screws at a hardware store than buy the packs listed below. These are what I used:
| Item                                        | Qty   | URL                                          |
| :------------------------------------------ | ----: | :------------------------------------------- |
| Short USB 90deg left cable                  |   1   | https://www.amazon.com/dp/B003YKX6W2         |
| USB Type A to Type B Panel Mount Connector  |   1   | https://www.amazon.com/dp/B0CVX68HCH         |
| RJ45 Panel Mount Connector                  |   1   | https://www.amazon.com/dp/B09WM84YRF         |
| SlimRun Ethernet patch cable                |   1   | https://www.monoprice.com/product?p_id=15133 |
| Mini Speaker                                |   1   | https://www.amazon.com/dp/B07FTB281F         |
| 3.5mm Jack socket                           |   1   | https://www.amazon.com/dp/B0C9MDDLNG         |
| Black Sheet Metal Screws				      |   4   | |
| Black Button Head Socket Cap M3 Screws      |   6   | https://www.amazon.com/dp/B0CLLC3G3S         |
| 12mm Momentary Push Button Switch           | See note | The number of 12mm push button switches you need depends on which buttons you plan to add to the enclosure. The following are possible uses: Power Switch, Program Switch, CW message Switches (6), PTT Switch, Tune Switch. 1 pack of contains 5 switches: https://www.amazon.com/dp/B09BKXT1J1 |
| Female RCA Phono Panel Mount Connector      | 1 | RCA plugs are the most commonly used connectors for PTT In. 1 pack contains 6 connectors: https://www.amazon.com/dp/B093YX4L9X |



### Tools
| Item                                       | Qty   | URL                                          |
| :----------------------------------------- | ----: | :------------------------------------------- |
| Step Drill Bit                             |   1   | https://www.amazon.com/dp/B076QC5BWR         |

