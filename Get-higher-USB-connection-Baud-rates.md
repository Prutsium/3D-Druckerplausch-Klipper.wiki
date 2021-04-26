Thanks to Chris Warkocki for his [tutorial](https://www.patreon.com/posts/stock-prusa-mk3s-48015680), which we use as a reference.

We will set up things a bit simpler - by only using a Raspberry Pi, which you need anyway for using Klipper.

# What's the problem?

The serial connection of the Prusa Einsy Boards is too slow at factory defaults, to allow high Baud rates which Klipper needs, to send its commands.
To make it usable at higher printing speeds, an other firmware has to be flashed onto the Einsy Board.

# HowTo

## Software

Install a debian-based Linux onto your Raspberry Pi - it doesn't matter, if Ubuntu or Raspbian. The octopi Image works as well.

Open a SSH connection to your Raspberry and trigger a `sudo apt update` and `sudo apt upgrade -y` to get the most current packages. Afterwards install the required packages: `sudo apt install avrdude avr-gcc make -y` (See following [manual](https://learn.adafruit.com/program-an-avr-or-arduino-using-raspberry-pi-gpio-pins/installation))

Reboot the Raspberry and edit the `/etc/avrdude.conf`, for further reference see this [manual](https://learn.adafruit.com/program-an-avr-or-arduino-using-raspberry-pi-gpio-pins/configuration).

E.g. use `sudo nano /etc/avrdude.conf` and look for a section containing `linuxgpio`. Edit the lines as following:
```
# Linux GPIO configuration for avrdude.
# Change the lines below to the GPIO pins connected to the AVR.
programmer
  id    = "pi_1";
  desc  = "Use the Linux sysfs interface to bitbang GPIO lines";
  type  = "linuxgpio";
  reset = 12;
  sck   = 24;
  mosi  = 23;
  miso  = 18;
;
```

With this change, you created a `pi_1` programmer, to be used when programming the USB interface of the Einsy Board.

Now shutdown your raspberry pi and remove power from both - Raspberry and Prusa printer.

## Hardware

For correct wiring, we use a modified version of [this](https://github.com/PrusaOwners/mk3-32u2-firmware) tutorial. Please take a look at the pictures for further reference as well as the Raspberry [GPIO](https://www.raspberrypi.org/documentation/usage/gpio/) documentation.

| Einsy PIN | Einsy Location | Raspberry PIN |
| 1 | Upper Left |  |
| 2 | Upper Right |  |
| 3 | Centre Left |  |
| 4 | Centre Right |  |
| 5 | Lower Left |  |
| 6 | Lower Right |  |

# Conclusion

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
