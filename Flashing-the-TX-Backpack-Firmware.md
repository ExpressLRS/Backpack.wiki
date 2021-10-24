Follow these steps to flash the TX-Backpack on a compatible TX module.

## Wiring for flashing
1. Move the jumpers / DIP switches on the TX PCB to the "Bridge for backpack esp flash" position, using the images on this page as a guide https://www.expresslrs.org/1.0/quick-start/tx-es24tx/#flashing-via-usbuart

## Downloading the firmware binary
The TX-Backpack firmware binaries are distributed on the [Releases](https://github.com/ExpressLRS/Backpack/releases) page here on github. Go to the Assets section on the latest release and download the `Tx_Backpack` file.

## Downloading the flashing tool
If you already use VSCode and PlatformIO, you don't need this.
If not, download the `ESP8266Flasher.exe` from nodemcu. [Win64 exe](https://github.com/nodemcu/nodemcu-flasher/tree/master/Win64/Release) or [Win32 exe](https://github.com/nodemcu/nodemcu-flasher/tree/master/Win32/Release) .

## Flashing
1. Plug the TX module into the computer via USB
2. Hold down the GPIO0 button for the TX-Backpack as you press the Reset button (keep holding GPIO0 until you release reset), then release GPIO0
<img src="https://github.com/ExpressLRS/Backpack/blob/master/img/tx-backpack-buttons.jpg" width="800">

3. Open `ESP8266Flasher.exe`
4. Click the "Config" tab, and in the first slot, enter the filepath to the firmware binary you downloaded in the "Downloading the firmware binary" section
<img src="https://github.com/ExpressLRS/Backpack/blob/master/img/node-flasher-config-tab.png" width="400">

5. Click the "Advanced" tab, set Baudrate to `921600`, set Flash size to `1MByte`, and set SPI Mode to `DOUT`
<img src="https://github.com/ExpressLRS/Backpack/blob/master/img/node-flasher-advanced-tab.png" width="400">

6. Click the "Operation" tab, select the COM port that the USB is connected to, then click "Flash"
7. The flash should begin. If it doesn't, perform step 2 again (reset while holding GPOI0) and it should start.
8. The "Log" tab will show realtime flashing status, wait till it finishes.
9. Unplug the module from USB (power off), then move the jumpers / DIP switches on the TX PCB to the "Reserved" position, using the images on this page as a guide https://www.expresslrs.org/1.0/quick-start/tx-es24tx/#flashing-via-usbuart
10. Done! Move on to Binding