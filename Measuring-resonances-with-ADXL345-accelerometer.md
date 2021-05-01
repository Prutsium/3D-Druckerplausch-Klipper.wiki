When printing at higher speeds, resonances can be quite disturbing and may have a strong impact on your overall printing quality.

To bypass this problem, we use the Klipper-integrated support of the ADXL345 accelerometer (4-5€ on Amazon) for [Resonance Compensation](https://www.klipper3d.org/Resonance_Compensation.html).

Klipper has its own [guide](https://www.klipper3d.org/Measuring_Resonances.html) on this topic, we will get things together, so use it as a reference.

# Wiring

You will need a soldering iron, wire as well as crimping tools or corresponding wires that can be plugged into the GPIOs of the raspberry and the ADXL345.

![Source: https://www.klipper3d.org/Measuring_Resonances.html](https://www.klipper3d.org/img/adxl345-fritzing.png)

Source: [Klipper](https://www.klipper3d.org/Measuring_Resonances.html)

# Software

