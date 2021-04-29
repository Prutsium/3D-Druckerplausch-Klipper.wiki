To switch off smart plugs etc. you need to get the status of the printer in your Smart Home system.

For this tutorial, we use ioBroker with already set-up Telegram adapter.

Tutorials for installing ioBroker on a Raspberry Pi (NOT your FluiddPi!), Docker, Linux, Mac etc. you can find [here](https://github.com/ioBroker/ioBroker/wiki/Installation).

Installing Telegram adapter is described [here](https://github.com/iobroker-community-adapters/ioBroker.telegram).

## Get the printer status into your ioBroker

Create a new Blockly script under Scripts.

Import the following Code (Flag-Icons on the upper right): [Link](https://github.com/Prutsium/3D-Druckerplausch-Prusa-MK3-Klipper/blob/main/doc/iobroker_fluiddpi.txt)

It should now look like this:

![Blockly](https://raw.githubusercontent.com/Prutsium/3D-Druckerplausch-Prusa-MK3-Klipper/main/doc/iobroker_blockly.png)

