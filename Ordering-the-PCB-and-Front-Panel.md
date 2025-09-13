## Introduction
These instructions describe how you can order PCBs and Front Panels yourself. To date, everyone we're aware of has used the fabricator jlcpcb.com. Their minimum order quantity is 5 PCBs and/or 5 Front Panels, so finding a group of people who want to purchase at the same time is considerably cheaper.

## Group Buy
Several individuals have organized group buys of PCBs and Front Panels with significant price savings. Others are planning on providing kits of all the parts. Please check the following groups for more details: 
- https://groups.io/g/FlexRadioSmartSDR 
- https://community.flexradio.com/

## Ordering
If you want to order your own boards then follow these instructions:

> Ordering the Main PCB and Front Panel in the same order will save on shipping costs.

### Add the Main PCB to the cart
1. Download the zip file (TeensyMaestro Main PCB/production/TeensyMaestro Main PCB_3.0.zip) from this repository to your PC
2. Open JLCPCB's web page (jlcpcb.com) in your browser
3. Click 'Order Now'
4. Use the 'Add gerber file' button to select the zip file that you downloaded
5. The order page will import the gerber files and you should see the 2D representation of the front and rear of the panel displayed.
6. JLCPCB examines the zip file and sets the Layers and Dimensions values.
7. The default quantity is 5, which is the minimum order quantity.
8. The remaining defaults don't need to be changed, but if you prefer a different color PCB you could select it here.
9. Optionally, select 'Surface Finish: LeadFree HASL'
10. Click 'Save to Cart'.

### Add the Front Panel to the cart

> The Front Panel can be fabricated in aluminum or FR4. Aluminum is more expensive, and in my opinion a better finish, but many people are entirely satisfied with FR4. These instructions describe ordering an aluminum front panel.

1. Download the zip file (TeensyMaestro Front Panel/production/TeensyMaestro_Front_Panel_v2.0.zip) from this repository to your PC.
2. Open JLCPCB's web page (jlcpcb.com) in a browser
3. Click 'Order Now'
4. Use the 'Add gerber file' button to select the zip file that you downloaded
5. The order page will import the gerber files and you should see the 2D representation of the front and rear of the panel displayed.
6. JLCPCB examines the zip file and sets the Layers and Dimensions values.
7. Select 'Base Material: Aluminum'
8. The default quantity is 5, which is the minimum order quantity.
9. Select 'PCB Color: Black'
10. Optionally, select 'Surface Finish: LeadFree HASL'
11. Select 'Mark on PCB: Remove Mark' *(If you don't remove this, the fabricator will print the order number on the front panel)*
12. Click 'Save to Cart'.

### Check out and purchase the boards.