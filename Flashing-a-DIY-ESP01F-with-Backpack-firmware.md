Follow these steps if you are using a DIY build with the ESP01F and the AMS1117 regulator.

## Wiring for flashing
1. Follow steps 1 down to 5 on the [DIY ESP01F VRX Backpack for Rapidfire](https://github.com/ExpressLRS/Backpack/wiki/DIY-ESP01F-VRX-Backpack-for-Rapidfire) page.
2. Connect TX, RX, GND, and 5V (the input pin on the reg) to a FTDI
3. Bridge the IO0 wire to GND as you plug your FTDI into the computer

## Downloading the firmware binary
The backpack firmware binaries are distributed on the [Releases](https://github.com/ExpressLRS/Backpack/releases) page here on github. Go to the Assets section on the latest release and download the `<module type>_<backpack hardware type>_Backpack` file. For example, if you are using the DIY backpack on the Rapidfire module, you would use `Rapidfire_ESP01F_Backpack`.

## Downloading the flashing tool
If you already use VSCode and PlatformIO, you don't need this.
If not, download the `ESP8266Flasher.exe` from the [Releases](https://github.com/ExpressLRS/Backpack/releases) page.

## Flashing
1. Plug in the FTDI with IO0 held to ground, as per step 3 in "Wiring for flashing"
2. Open `ESP8266Flasher.exe`
3. Click the "Config" tab, and in the first slot, enter the filepath to the firmware binary you downloaded in the "Downloading the firmware binary" section
<img src="https://github.com/ExpressLRS/Backpack/blob/master/img/node-flasher-config-tab.png" width="400">

4. Click the "Advanced" tab, set Baudrate to `921600`, set Flash size to `1MByte`, and set SPI Mode to `DOUT`
<img src="https://github.com/ExpressLRS/Backpack/blob/master/img/node-flasher-advanced-tab.png" width="400">

5. Click the "Operation" tab, select the COM port that the FTDI is connected to, then click "Flash"
6. The "Log" tab will show realtime flashing status, wait till it finishes.
7. Done! Move on to Binding

