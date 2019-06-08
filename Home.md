# Welcome to the camp-water-sensor wiki!

## Intro

This is a project for building a water-pressure and -temperature sensor for chaos communication camp 2019.
As water will be in short supply (the camp will use all the water that the
pipe infrastructure there can deliver), it is expected that there will be
clearly visible fluctuations in the water pressure during the day.
We hope to make graphs about that.

## Hardware

### main board

The current plan is to use [Olimex ESP32-POE-ISO](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/) as the main board. These can by powered in a number of ways, including standard POE or USB. They also have a builtin LiPo-charger and -connector, so you can simply attach a battery for battery backup. These can be sourced from Olimex in Bulgaria with about 1 week of delivery time.

### pressure sensor

For measuring the pressure, stainless steel pressure sensors will be used.

The expected Pmax is below 12 bar, probably even below 10 bar (i.e. a sensor with a range up to 10 bar would be fine as long as it does not get damaged when that is temporarily exceeded).

There are a few possibilities:
* [dfrobot pressure sensor 16 bar (230 PSI)](https://www.komputer.de/zen/index.php?main_page=product_info&products_id=471) - these have a G1/4 thread and come with a G1/2 adapter. They can be sourced from the german shop with about 1 day of delivery time.
* [Pressure sensors on AliExpress](https://www.aliexpress.com/item/*/33006708582.html) - these have a G1/8 thread and are available with practically every imagineable measurement range. They can be sourced with the usual extra-long delivery time from china.

### ADC

An ADC is needed because the pressure sensor output a 0 - 4.5V voltage depending on the pressure.
The ESP32-boards also have a 12 bit ADC onboard, but the quality of this ADC is somewhat questionable according to the Internet. It might be a good idea to use a dedicated ADC.

### temperature sensor

A DS18B20 will probably be used as the temperature sensor. These are available enclosed in stainless steel casing from various sources.
* [DS18B20 vergossen in Edelstahlhuelse](https://www.komputer.de/zen/index.php?main_page=product_info&products_id=202) - this one has the advantage that it is properly sealed, while practically all others use shrink wrap at the rear end which is not as durable and might be in the way.
The plan is to put this sensor in a thermowell (Tauchhuelse) into the water stream.

### mounting

first sketch of how it is intended to be mounted:
[[https://github.com/poempelfox/camp-water-sensor/blob/master/doc/img/skizze-wasserdrucktempsensor1.jpg]]

### Misc

## Software

Yes!
