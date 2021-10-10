# VRX-Backpack for Rapidfire

## BOM:
- 1x ESP01F https://www.aliexpress.com/item/32957577407.html
- 1x AMS1117 3.3V Regulator https://www.aliexpress.com/item/32910803907.html
- Silicon wire
- Heat shrink
- Kapton tape or electrical tape

<img src="https://github.com/ExpressLRS/Backpack/blob/update-readme/img/parts-needed.jpg" width="400">

## Assembly

1. Using the pinout for the AMS1117, solder 2x black silicon wires to GND pin, and 1x red silicon wires to each of the other pins
<img src="https://github.com/ExpressLRS/Backpack/blob/update-readme/img/AMS1117-pinout.png" width="400">
<img src="https://github.com/ExpressLRS/Backpack/blob/update-readme/img/wires-on-reg.jpg" width="400">

2. Using the silkscreen on the back of the ESP01F, solder one of the GND wires from the reg to the top left GND pad on the ESP01F
3. Solder the output from the reg to the 3V3 pad on the ESP01F
4. Solder the rest of the silicon wires as per the diagram below:
<img src="https://github.com/ExpressLRS/Backpack/blob/update-readme/img/esp-wiring-diagram.jpg" width="800">
<img src="https://github.com/ExpressLRS/Backpack/blob/update-readme/img/reg-on-esp.jpg" width="800">

5. Stick a peice of kapton tape over the sheild on the ESP01F, then heat shrink the reg to the ESP01F:
<img src="https://github.com/ExpressLRS/Backpack/blob/update-readme/img/kapton-tape.jpg" width="400">
<img src="https://github.com/ExpressLRS/Backpack/blob/update-readme/img/heat-shrink.jpg" width="400">

6. Connect TX, RX, GND, and 5V (the input pin on the reg) to a FTDI
7. Bridge the IO0 wire to GND as you power up your FTDI
8. Under the `Rapidfire_Backpack` target in platformio, select Upload
9. Once flashed, you can remove the wires from the following pads: TX, RX, IO0
<img src="https://github.com/ExpressLRS/Backpack/blob/update-readme/img/disconnecting-wires-post-flash.jpg" width="800">

10. Solder 5V, GND, CLK, DATA and CS to the rapidfire pin header, as per the diagram below:
<img src="https://github.com/ExpressLRS/Backpack/blob/update-readme/img/rf-wiring0diagram.jpg" width="800">
<img src="https://github.com/ExpressLRS/Backpack/blob/update-readme/img/esp-on-rf.jpg" width="400">
<img src="https://github.com/ExpressLRS/Backpack/blob/update-readme/img/up-top-of-rf.jpg" width="400">

11. Install the Rapidfire back into the module, and tuck the VRX-Backpack into the space above the Rapidfire:
<img src="https://github.com/ExpressLRS/Backpack/blob/update-readme/img/installed.jpg" width="400">
<img src="https://github.com/ExpressLRS/Backpack/blob/update-readme/img/front-cover.jpg" width="400">
