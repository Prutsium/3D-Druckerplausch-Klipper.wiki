## Downloading the required config files

We are using a modular configuration - more information can be found [here](Explanation-of-the-cfg-files)

You can download the configuration with the command `git clone https://github.com/Prutsium/3D-Druckerplausch-Klipper.git` from our repository.
This is creating a folder called `3D-Druckerplausch-Klipper` in the actual folder. Using `git pull` from within `3D-Druckerplausch-Klipper`
you will always get the latest version of our configuration.

What we going to use as configuration for our printer lives within `3D-Druckerplausch-Klipper/Klipper_cfg/Prusa_Universal_Config_Revised/`:

```bash pi@fluiddpi:~ $ ls -la 3D-Druckerplausch-Klipper/Klipper_cfg/Prusa_Universal_Config_Revised/
total 676
drwxr-xr-x 12 pi pi   4096 Dec 19 01:15 .
drwxr-xr-x  5 pi pi   4096 Dec 19 01:15 ..
drwxr-xr-x  2 pi pi   4096 Dec 19 01:15 additions
drwxr-xr-x  6 pi pi   4096 Dec 19 01:15 Boards
drwxr-xr-x  3 pi pi   4096 Dec 19 01:15 Display
drwxr-xr-x  2 pi pi   4096 Dec 19 01:15 Extruder
drwxr-xr-x  2 pi pi   4096 Dec 19 01:15 Helpers
drwxr-xr-x  2 pi pi   4096 Dec 19 01:15 Macros
-rw-r--r--  1 pi pi   2154 Dec 19 01:15 mcu_example.cfg
drwxr-xr-x  4 pi pi   4096 Dec 19 01:15 MMU
-rw-r--r--  1 pi pi 561283 Dec 19 01:15 pa_test.gcode
-rw-r--r--  1 pi pi  12078 Dec 19 01:15 printer_example_Duet.cfg
-rw-r--r--  1 pi pi  10750 Dec 19 01:15 printer_example_Einsy.cfg
-rw-r--r--  1 pi pi  12029 Dec 19 01:15 printer_example_Octopus.cfg
-rw-r--r--  1 pi pi  12027 Dec 19 01:15 printer_example_Octopus_MMU.cfg
-rw-r--r--  1 pi pi  12397 Dec 19 01:15 printer_example_SKR1.4.cfg
-rw-r--r--  1 pi pi   3415 Dec 19 01:15 README.md
-rw-r--r--  1 pi pi    264 Dec 19 01:15 resonances_example.cfg
drwxr-xr-x  2 pi pi   4096 Dec 19 01:15 scripts
drwxr-xr-x  2 pi pi   4096 Dec 19 01:15 Sensors
drwxr-xr-x  2 pi pi   4096 Dec 19 01:15 Stepper
```
