Follow these steps to flash the TX-Backpack on a compatible TX module.

## Wiring for flashing
1. Move the jumpers / DIP switches on the TX PCB to the "Bridge for backpack esp flash" position, using the images on this page as a guide https://www.expresslrs.org/1.0/quick-start/tx-es24tx/#flashing-via-usbuart

## Downloading the firmware binary
The TX-Backpack firmware binaries are distributed on the [Releases](https://github.com/ExpressLRS/Backpack/releases) page here on github. Go to the Assets section on the latest release and download the `Tx_Backpack` file.

## Downloading the flashing tool
If you already use VSCode and PlatformIO, you don't need this. If not, download the nodemcu-flasher from:
https://github.com/nodemcu/nodemcu-flasher

## Flashing
1. Hold down the GPIO button for the TX-Backpack as you plug the TX module into the computer via USB
<img src="https://github.com/ExpressLRS/Backpack/blob/add-images-for-gpio/img/tx-backpack-bl-button-es24tx.jpg" width="400">
<img src="https://github.com/ExpressLRS/Backpack/blob/add-images-for-gpio/img/tx-backpack-bl-button-slim.jpg" width="400">

2. Open nodemcu-flasher
3. Click the "Config" tab, and in the first slot, enter the filepath to the firmware binary you downloaded in the "Downloading the firmware binary" section
4. Click the "Advanced" tab, set Baudrate to `921600` and set Flash size to `1MByte`
5. Click the "Operation" tab, select the COM port that the FTDI is connected to, then click "Flash"
6. The "Log" tab will show realtime flashing status, wait till it finishes.
8. Done! Move on to Binding