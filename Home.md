Booster is an eight channel RF power amplifier, providing several Watt of RF between 40MHz and 500MHz. Mounted in a compact 2U high 19'' chassis, it is optimised for low cost and low power consumption, while providing good RF performance. It provides full interlocking and logging via a flexible ethernet-based remote interface.

Booster is offered in two variants:

* **Booster** optimized for high efficiency
* **Booster-HL** optimized for high linearity. It offers the second harmonic at -40dBm level.

Design files (schematics, PCB layouts, BOMs) can be found at [Booster/releases](https://github.com/sinara-hw/Booster/releases).  The mechanical parts have their own repository at [booster-mech](https://github.com/sinara-hw/booster-mech).

The legacy firmware has its own repository at [booster-firmware](https://github.com/sinara-hw/booster-firmware).

A complete rewrite of the firmware is being developed by [QUARTIQ](https://github.com/quartiq) to align Booster firmware development with the other projects (Stabilizer, Thermostat, ARTIQ), to resolve quality issues in the original firmware, and to enable continued maintenance and improvements. The firmware is offered as an option and licensed on a restrictive per-device basis with redistribution and reuse prohibited. End users obtain access to the source code to modify it but the number of installed instances is limited and certified. Once the development and maintenance investments have been recovered the firmware will be offered under LGPLv3. Contact [QUARTIQ](mailto:sales@quartiq.com) for requests. The improved firmware will also be available on M-Labs units.

Booster is currently available from [TechnoSystem](mailto:pkozakiewicz@technosystem.com.pl), [Creotech](mailto:sales@creotech.pl), [QUARTIQ](mailto:sales@quartiq.com), and [M-Labs](mailto:sales@m-labs.hk).

![Booster v1.3 produced by Croetech](./images/creotech_v1.3.jpg)
![Booster v1.3 produced by TechnoSystem](./images/technosystem_v1.3.jpg)

[![Booster-NGFW Telemetry](https://user-images.githubusercontent.com/1338946/92946932-9ce7f200-f457-11ea-9d37-c9e32962e6a6.png)](https://user-images.githubusercontent.com/1338946/92946932-9ce7f200-f457-11ea-9d37-c9e32962e6a6.png)

## Overview

Detailed characterisation data can be found spread among various [issues](https://github.com/sinara-hw/Booster/issues?utf8=%E2%9C%93&q=is%3Aissue). (_To do: sort data and post here!_)

<!-- 
These are outdated three year old design wishlist items from the time before the first design was complete and before any hardware existed.

- **Bandwidth**: 40MHz to 500MHz
- **P1db**: 36dBm min
- **Max CW output power**: 38dBm min
- **Gain @1dB compression**: 40dB ±1dB typ (±1.5dB max)
- **IP3**: 48dBm min
- **Crosstalk**: -80dB max
- **Input/output VSWR**: 1.5:1 max
- **Power supply**: 100VAC-240VAC, 50Hz-60Hz
- **Total power efficiency**: >35% at 1dB saturation from mains to RF
-->

## Features

- Ethernet interface for monitoring and configuration
- User-configurable interlocks protect both Booster and sensitive loads connected to it from damage
- Per-channel remote monitoring of: input, output forward and output reverse powers; temperature; current and voltage.
- Remote shut down of individual channels via Ethernet
- Open source hardware and firmware
- Modular design with individually field-replaceable channels, for example to change the frequency band

## Interlocks

Booster uses the following interlocks to protect itself and the loads it drives from damage:
- output forward power
  - this interlock is implemented "in hardware" and has a response time of a few microseconds to prevent damage. The other interlocks are implemented in software by the microprocessor and have a typical response time of a millisecond
  - user-adjustable threshold up to 39 dBm
  - this interlock is primarily intended to protect sensitive loads, such as AOMs, which could be damaged by excessive RF power
- output reverse (reflected) power
  - fixed 30dBm threshold
  - this interlock is primarily intended to protect Booster itself from damage
- current consumption
  - internal 30V and 6V supplies
  - hardware fold-back protection on the 30V PA supply
- temperature
  - software protection disables channel when temperature reaches 60 C
  - thermal switch cuts power to entire chassis at 80 C

Yellow LEDs on the front panel indicate that an RF power interlock has tripped, red LEDs indicate an error condition, such as over temperature or communication bus error. Booster's status can also be found using the remote programming interface.

When any interlock trips, the input RF is disconnected from the amplifier using an internal RF switch. In case of an error condition, such as excessive temperature in the amplifier, the amplifier power stage is also shut down.

Once an interlock has tripped, it must be manually cleared to resume normal operation by: pressing the "interlock reset" button; the remote programming interface; or, by power-cycling Booster. Note that disabling a channel (via the remote interface or by pressing the `standby` button) does not reset interlocks or errors, despite the fact that the OVERLOAD and ERROR LEDs turn off as long as the channel remains in standby. Once the channel is re-enabled, the LEDs will switch on again.

Error conditions can only be cleared by power cycling Booster. The [troubleshooting](https://github.com/sinara-hw/Booster/wiki/Troubleshooting) section has information for debugging error conditions.

## Diagnostics

The input, output forward and output reverse powers, along with diagnostics such as channel temperature and fan speed, can all be queried using the [remote interface](https://github.com/sinara-hw/Booster/wiki/Remote-programming-interface).

If the RF power is too low to be measured accurately by Booster, the reported values are clipped to the lowest accurately measurable value.

Note that, while the power measurements are a very useful feature of Booster, it is not a test and measurement grade network analyzer -- think of them as a replacement for getting out a directional coupler and power meter. In particular, high VSWRs may lead to dB-level errors in the forward power measurements.

## Front panel switches

Booster's front panel houses two push switches:
- `INTERLOCK CLEAR`: resets all interlocks, equivalent to the `INTERLOCK:CLEAR ALL` instruction
- `STANDBY`: toggles between enabling and disabling all channels, equivalent to the `CHANNEL:ENABLE ALL` and `CHANNEL:DISABLE ALL` instructions.

## Installation

By default, when Booster is turned on all channels are disabled. This behavior can be changed using the [VCP](https://github.com/sinara-hw/Booster/wiki/VCP-interface) interface.

To find Booster's MAC address, use the [VCP](https://github.com/sinara-hw/Booster/wiki/VCP-interface) `macconfig` command.

The minimum fan level can be configured via the [VCP](https://github.com/sinara-hw/Booster/wiki/VCP-interface) `fanlevel` command. Setting the minimum fan speed lower reduces the noise from Booster, but can lead to larger thermal fluctuations during warm-up, since the fans won't turn on until the chassis starts to heat up.

It's worth making a note of the device status, e.g. using the [VCP](https://github.com/sinara-hw/Booster/wiki/VCP-interface) `start` command when it first arrives. Watch out for any of the current draws being significantly different to the others (29V should be approx 50mA with no RF, 6V should be approx 250mA).

## Change Logs 
- [v1.4rc1](https://github.com/sinara-hw/Booster/issues/209) and [here](https://github.com/sinara-hw/Booster/issues/181)
- [v1.4rc2](https://github.com/sinara-hw/Booster/issues/209)