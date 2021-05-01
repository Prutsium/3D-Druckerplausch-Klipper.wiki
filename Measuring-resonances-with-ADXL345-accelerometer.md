When printing at higher speeds, resonances can be quite disturbing and may have a strong impact on your overall printing quality.

To bypass this problem, we use the Klipper-integrated support of the ADXL345 accelerometer (4-5€ on Amazon) for [Resonance Compensation](https://www.klipper3d.org/Resonance_Compensation.html).

Klipper has its own [guide](https://www.klipper3d.org/Measuring_Resonances.html) on this topic, we will get things together, so use it as a reference.

# Wiring

You will need a soldering iron, wire as well as crimping tools or corresponding wires that can be plugged into the GPIOs of the raspberry and the ADXL345.

We recommend to not connect the ADXL345 until the software configuration is completed.

![Source: https://www.klipper3d.org/Measuring_Resonances.html](https://www.klipper3d.org/img/adxl345-fritzing.png)

| ADXL345 | Raspberry Pin/GPIO | Pin Name |
| ------------- |:-------------:| -----:|
| 3V3 / VCC | 01 / 3.3v | DC power |
| GND | 06 / GND | Ground |
| CS | 24 / GPIO08 | SPI0_CE0_N |
| SDO | 21 / GPIO09 | SPI0_MISO |
| SDA | 19 / GPIO10 | SPI0_MOSI |
| SCL | 23 / GPIO11 | SPI0_SCLK |

Source: [Klipper](https://www.klipper3d.org/Measuring_Resonances.html)

# Software

