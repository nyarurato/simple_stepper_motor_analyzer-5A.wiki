This is the board for the analyzer. <br>
Sensors and other components have already been installed, and the remaining work is to install the RaspberryPi Pico and connectors.
![PXL_20220728_071921528](https://user-images.githubusercontent.com/8384007/181451072-27e0409a-510f-4f97-a132-e666c0e0220b.jpg)

### RaspberryPi Pico installation

Attach the RaspberryPi Pico to the position shown below.
![PXL_20220728_071947931](https://user-images.githubusercontent.com/8384007/181451684-fa05231e-f381-492d-84b4-6f70658f7011.jpg)

Fixing with tape or other means makes it easier to work with.
![PXL_20220728_072436210](https://user-images.githubusercontent.com/8384007/181451843-6c910fd0-bcc8-4068-8a2f-4e4612c37fff.jpg)

Solder the pads on the board so that they connect to the pads on the RaspberryPi Pico.
![PXL_20220728_072301551](https://user-images.githubusercontent.com/8384007/181452535-3073b1c4-899c-4e68-9281-45d245b588e9.jpg)
![PXL_20220728_072553354](https://user-images.githubusercontent.com/8384007/181452685-22a5af1c-26b7-49ac-955e-5fe01d0ecf84.jpg)

Solder all the pads on the RaspberryPi Pico.
![PXL_20220728_073249919 MP](https://user-images.githubusercontent.com/8384007/181452990-4802b1c9-473d-4c77-884c-a1962f7c9233.jpg)

### Connector installation

Attach a connector to the board for connecting the stepping motor cable.<br>
Use the two green connectors. These connectors have already been cut so that their legs will not stick out from the back of the board. <br>
If the legs do pop out from the back of the board, cut the legs of the connectors.
![PXL_20220728_073339453 MP](https://user-images.githubusercontent.com/8384007/181453197-a1606849-3c3d-489c-8c5d-27b8710cf77e.jpg)
![PXL_20220728_073432978](https://user-images.githubusercontent.com/8384007/181453428-2971f7d4-7202-4e86-b727-bbb6eeecb643.jpg)
![PXL_20220728_073550641](https://user-images.githubusercontent.com/8384007/181453438-378bba54-3a60-41e6-be99-fca85770f660.jpg)

Fixing the position with tape or other means makes it easier to work with.
![PXL_20220728_073510634](https://user-images.githubusercontent.com/8384007/181454023-730b98f9-385a-4453-8305-6c4b2d07ca3f.jpg)

Solder the connectors; after soldering one hole, make sure it is firmly stuck and not floating.
![PXL_20220728_073609552 MP](https://user-images.githubusercontent.com/8384007/181454300-517be065-0d12-4c47-a4fb-eadcbeef0aef.jpg)
![PXL_20220728_073637319 MP](https://user-images.githubusercontent.com/8384007/181454687-0718fb96-60a8-4ac0-a64b-0264f5040411.jpg)

Solder all holes.
![PXL_20220728_073747167](https://user-images.githubusercontent.com/8384007/181454892-12ef1973-ee80-4ca7-90ac-177d5c11cbf1.jpg)

Soldering is now complete.
![PXL_20220728_073822114](https://user-images.githubusercontent.com/8384007/181455184-1b7ef91a-cc6e-4f4c-8b32-b0f0ba9f618d.jpg)

Since the LCD metal plate comes on the backside of the board, **be sure to insulate the connector legs with tape or double-sided tape to prevent short circuits.**
![PXL_20220728_074030351](https://user-images.githubusercontent.com/8384007/181455714-276f80e2-4488-4525-976c-2f664052b55e.jpg)

### Double-sided tape attachment
The square on the back of the board is a guide for attaching the double-sided tape. <br>
You can apply double-sided tape anywhere, but it is recommended to apply it to at least the top and bottom two sides.
![PXL_20220728_074204053](https://user-images.githubusercontent.com/8384007/181455921-1717b5ba-88d8-49a6-aca2-957a97f55605.jpg)

### LCD installation
Pass the film cable (wide) for the LCD and the film cable (small) for the touch panel through the hole in the board.
![PXL_20220723_081012877](https://user-images.githubusercontent.com/8384007/183792338-dd011253-2602-41d4-bf33-71ff5b79c82e.jpg)

Open and close the cable slot as shown in the figure below.<br>
With the slot open, insert the film cable all the way to the back, and then close it.
![PXL_20220810_015011999](https://user-images.githubusercontent.com/8384007/183793391-1febe835-3190-49f1-bb80-3d643899af84.jpg)

Both LCD and touch panel cables are connected to the board.
![PXL_20220720_063345762](https://user-images.githubusercontent.com/8384007/183793793-095529e7-ee85-4b9a-a4f9-5952cbe1b4c0.jpg)
![PXL_20220720_063412792](https://user-images.githubusercontent.com/8384007/183793927-5d6472db-c9fe-46e9-8f2b-3d0d8c3e406c.jpg)

This is a view of the completed cable connection.
![PXL_20220810_020750473](https://user-images.githubusercontent.com/8384007/183795526-f93a5ef8-cc6e-48d1-a7ce-d979179eb23f.jpg)

### Firmware Writing
You can download the firmware that supports 5A display from [here](https://github.com/nyarurato/simple_stepper_motor_analyzer-5A/releases).

Connect the RaspberryPi Pico to the PC while pressing the BOOTSEL button on the RaspberryPi Pico.
![PXL_20220810_021017466 MP](https://user-images.githubusercontent.com/8384007/183795789-dfc1827b-a333-40b5-971f-fd3cfa1337f8.jpg)

Then a drive will be opened as shown in the image below, and you can copy and paste the uf2 file you have downloaded into it.
For **MACOS**, it seems to work if you write the uf2 file after change it a short name such as F.UF2.
![スクリーンショット 2022-08-10 111052](https://user-images.githubusercontent.com/8384007/183796303-cd537eae-1908-45f0-8698-9ba319459672.png)

When the writing is complete, the RaspberryPi Pico will automatically restart and display the analyzer.<br>
If the screen is blank or touch does not work at this point, turn off the power and plug the LCD and touch panel cables back in.。
![PXL_20220810_021319611](https://user-images.githubusercontent.com/8384007/183796564-4aa545e6-3a25-41e6-85ce-285c93e38da6.jpg)

## Completed
This completes the assembly of the stepping motor analyzer.
The following should be performed optionally.
- Installation to the case
- Peel off the double-sided tape film to fix the LCD to the substrate