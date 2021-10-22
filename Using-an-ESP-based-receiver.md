## BOM:
- Silicon wire
- Heat shrink
- ESP based ExpressLRS receiver (this example uses the Happy Model EP1)

<img src="https://github.com/ExpressLRS/Backpack/blob/add-images/img/ep1-install-rapidfire/EP1.JPG" width="800">

## Assembly

1. Solder 4 silicon wires to the GND, 5V, TX and RX pads on the receiver
<img src="https://github.com/ExpressLRS/Backpack/blob/add-images/img/ep1-install-rapidfire/EP1-wired.JPG" width="400">

2. Add a small amount of solder to the BOOT pin on the receiver, then carefully add the 5th silicon wire. Take care that you don't bridge the BOOT pag to the GND pad next to it.
<img src="https://github.com/ExpressLRS/Backpack/blob/add-images/img/ep1-install-rapidfire/EP1-wired-boot0.JPG" width="400">

3. Remove the rapidfire from the goggles, and split the 2 PCBs in half (remove the plastic standoff first)
<img src="https://github.com/ExpressLRS/Backpack/blob/add-images/img/ep1-install-rapidfire/rapidfire-splitting.JPG" width="400">

4. Solder the other end of the 5 wires to the rapidfire header using the pinout below:
Where:
* The BOOT pad on the receiver is CLK
* The RX pad on the receiver is DATA
* The TX pad on the receiver is CS
<img src="https://github.com/ExpressLRS/Backpack/blob/add-images/img/rf-wiring0diagram.jpg" width="800">

5. Apply heat shrink to the receiver
<img src="https://github.com/ExpressLRS/Backpack/blob/add-images/img/ep1-install-rapidfire/EP1-heat-shrink.JPG" width="400">

6. Install the Rapidfire back into the module, and tuck the VRX-Backpack into the space above the Rapidfire:
<img src="https://github.com/ExpressLRS/Backpack/blob/add-images/img/ep1-install-rapidfire/rapidfire-installed.jpg" width="400">

7. Before attempting to flash the firmware onto the receiver to transform it into a VRX-Backpack, power up the goggles, and use the channel button furthest away from the faceplate to set the channel as high as it will go (channel 8). Power cycle the goggles / module, and flash the receiver.
<img src="https://github.com/ExpressLRS/Backpack/blob/add-images/img/ep1-install-rapidfire/HDO2-button.JPG" width="400">
