## Installation of klipper with kiauh

To make it as easy as possible to install (and update) klipper we are using [KIAUH](https://github.com/th33xitus/kiauh) (klipper istallation and update helper).

To install kiauh and the 3D Druckerplausch config we first have to install `git` using `sudo apt install git -y`

Next kiauh will be downloaded via:  
```bash
cd ~ 
git clone https://github.com/th33xitus/kiauh.git
```

And we start with the following command `./kiauh/kiauh.sh` showing us this screen:

[[images/install/kiauh_first_start.PNG|alt=kiauhfirststart]]

On first start nothing is installed what can be seen on the kiauh screen.
We now can install one by one klipper, moonraker and the GUI (in this tutoria fluidd) via selecting the corresponding menues.

[[images/install/kiauh_install_menu.PNG|alt=kiauinstallmenu]]

kiauh is asking us where the configurations are located and we do not change the proposed value `/home/pi/klipper_config`.
So we press Enter and answer the question `Set config directory to...` with `Y`. Next question is about the quantity of
klipper instances (number of printers) - we choose `1` and  confirm with `Y`.
Klipper will now be downloaded and dependencies will be installed (Time to get some coffee :))

If all went well we are back in the installation menu and we can continue with installing moonraker.

[[images/install/kiauh_install_moonraker.PNG|alt=kiauhinstallmoonraker]]

kiauh is checking the installed python version and the answer regarding the moonraker instance is `Y`. As before it´s time
watch the download and installation of moonraker and dependencies (Time to enjoy a sip of coffee :))

And we are back in the installation menu again. Now we choose our GUI (fluidd, selection 4) and again
several packages are being downloaded and installed.

[[images/install/kiau_install_fluidd.PNG|alt=kiauhinstallfluidd]]

As we are using our own configuration package we can safely answer `N` to the next question (macros are already there).
fluidd will be downloaded and installed and we are back in the installation menu once again.

If you are using a webcam to watch your printer you´ll have to install MJPG-Streamer (selection 10).
This will take quite a while since several packages are downloaded and compiled (Did somebody say coffee?!)

After finishing all installations we leave kiauh with `B` and `Q` - next stop "Creating and flashing firmware"