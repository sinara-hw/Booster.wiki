Booster is an eight channel RF power amplifier, providing up to 5W of RF between 40MHz and 500MHz. Mounted in a compact 2U high 19'' chassis, it is optimised for low cost and low power consumption, while providing good RF performance. It provides full interlocking and logging via a flexible ethernet-based remote interface.
 
![Design mock up](https://user-images.githubusercontent.com/4325054/38627572-95010588-3daf-11e8-8bf5-b8bc6880e9ab.jpg)
![mechanical design](https://github.com/m-labs/sinara/blob/master/Drawings/8CHPA..JPG)

## Overview

- **Bandwidth**: 40MHz to 500MHz
- **P1db**: 36dBm min
- **Max CW output power**: 38dBm min
- **Gain @1dB compression**: 40dB ±1dB typ (±1.5dB max)
- **IP3**: 48dBm min
- **Crosstalk**: -80dB max
- **Input/output VSWR**: 1.5:1 max
- **Power supply**: 100VAC-240VAC, 50Hz-60Hz
- **Total power efficiency**: >35% at 1dB saturation from mains to RF
- **Cost**: €6000

## Features

- Text-based (SCPI-like) Ethernet interface for monitoring and configuration
- Protection circuit shuts down individual channels in case of: input power overload; reverse power overload; channel failure. Protection tripped indicator LED for each channel on the front panel, also readable via Ethernet. Protection circuit may be reset either using push-button on front panel or via Ethernet. The input power overload threshold is user-adjustable on a per-channel basis using the Ethernet interface. This allows users to ensure that the maximum power rating of sensitive loads, such as AOMs cannot be exceeded accidentally. 
- Per-channel remote monitoring of: forward and reverse power; temperature; current and voltage. 
- Remote shut down of individual channels via Ethernet, for example to avoid power dissipation from unused channels.
- Each channel is an independent unit for easy field replacement

## Interlocks

Booster uses a series of interlocks to protect both itself and the loads it drives from fault conditions. If any of these interlocks trip the input RF is disconnected from the amplifier and redirected to an internal 50 ohm load, and the amplifier power stage is shut down. When the interlock is cleared -- either by pressing the "interlock rest" button or via the remote programming interface -- the power stage is first reenabled before reconnecting the input RF.

The **input and output RF powers** are interlocked using fast (ns) hardware interlocks. The threshold for the output power interlock is user-adjustable via the remote programming interface to protect sensitive loads, which cannot tolerate Booster's full output power. The input power interlock has a fixed threshold, used to protect Booster itself.


- **PA bias current** bias current for each power amplifier is hard-coded threshold in software
- **Temperature** each channel.The temperature of each amplifier channel is monitored by software. If it exceeds a (hard-coded) maximum value then the channel is shut down (bias current cut off and switch closed)
- **Output reverse power** -  The output reverse power is monitored by ADCs. There will be a software interlock used to limit it. 

If any of these interlocks trip, the input switch is shut off (input disconnected) and the power FET bias current/voltage is shut off.

## Remote programming interface

Booster provides a SCPI-like remote programming interface over ethernet similar.

- All commands must be terminated with a new line (`\n`) character
- `?` denotes a query that expects a response from the device
- Booster responds to all non-query commands with either `OK` or an error string
- Capital letters denote a part of the command that must be specified, lower case letters are optional. Commands are case insensitive. For example `INTERLOCK:INPUT 0 -5', 'int:inp 0 -5' and 'INT:INP 0 -5' are all equivalent
- Triangular brackets denote a named parameter, which should be substituted for a value when forming the command
- `|` denotes a choice between two different parameters
 
Commands:
- `*IDN?` returns a device ID string, including the hardware and firmware revision numbers
- `INTerlock:INPut <channel> <power>` max input power in dBm, e.g. `INT:INP 0 -5` to set the input power interlock threshold for channel 0 to -5dBm. If the threshold is above a hard-coded (please document what the threshold is) maximum, an error is returned and the threshold is not adjusted.
`INTerlock:INPut? <channel>` returns the input power interlock threshold for a given channel in dBm. 
- `INTerlock:OUTput <channel> <power>' max output power in dBm e.g. 'INT:OUT 0 33` to set the output power interlock threshold for channel 0 to 33dBm. If the threshold is above a hard-coded (please document what this max is) maximum, an error is returned and the threshold is not adjusted.
- `INTerlock:OUTput? <channel>` returns the output forward power interlock threshold
- ~`INTerlock:SAVe' save all interlock thresholds to non-volatile memory.~
- `INTerlock:REVerse <channel> <power>' max output reverse power in dBm e.g. 'INT:REV 0 33` to set the output reverse power interlock threshold for channel 0 to 33dBm. If the threshold is above a hard-coded (please document what this max is) maximum, an error is returned and the threshold is not adjusted.
- `INTerlock:REVerse? <channel>` returns the output reverse power interlock threshold
- `INTerlock:STAtus? ALL|<channel>' returns the interlock status (`1` or `0`) for either 1 channel or for all channels (and-ed together).
- `INTerlock:CLEar ALL|<channel>` resets the interlock for either a given channel or for all channels
- `MEAsure:TEMperature? <channel>` returns the temperature for a given channel in C
- `MEAsure:CURrent? <channel>` returns the bias current for a given channel in amps
- `MEAsure:VOLtage? <channel>` returns the bias voltage for a given channel in volts
- `MEAsure:INPut? <channel>` returns the input power for a given channel
- `MEAsure:OUTput? <channel>` returns the forward output power for a given channel
- `MEAsure:REVerse? <channel>` returns the output reverse power for a given channel
- `CHAnnel:ENAble ALL|<channel> <enabled>` enables/disables (`1` or `0`) the power FET bias current/voltage for a given channel or for all channels
- `CHAnnel:ENAble? ALL|<channel>` returns `1` if the bias for a given channel is enabled or `0` if it is disabled. If `ALL` (default) then it returns the status for all channels anded together
- `CHAnnel:BIAS? <channel>` returns the bias voltage for a given channel
- `CHAnnel:BIAS <channel>` sets the bias voltage for a given channel. If this is outside the safe range (hard-coded into the firmware) then an error is returned and the bias setting is not changed. Note that there is additional protection when changing the bias voltage since the firmware interlock continuously monitors the bias current.

Please make sure to document things like the safe range for the bias voltage etc.

## Firmware Update
### Linux 

Required libraries: **dfu-util**
* Download update.dfu file from github
* Place jumper into DFU pins on PCB and connect USB cable
* Run **dfu-util -l** and mark down alt number for Internal Flash option

> dfu-util 0.9
> 
> Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
> Copyright 2010-2016 Tormod Volden and Stefan Schmidt
> This program is Free Software and has ABSOLUTELY NO WARRANTY
> Please report bugs to http://sourceforge.net/p/dfu-util/tickets/
> 
> Found DFU: [0483:df11] ver=2200, devnum=29, cfg=1, intf=0, path="3-5", alt=3, name="@Device 
Feature/0xFFFF0000/01*004 e", serial="377533563436"  
> Found DFU: [0483:df11] ver=2200, devnum=29, cfg=1, intf=0, path="3-5", alt=2, name="@OTP Memory /0x1FFF7800/01*512 e,01*016 e", serial="377533563436"  
> Found DFU: [0483:df11] ver=2200, devnum=29, cfg=1, intf=0, path="3-5", alt=1, name="@Option Bytes  /0x1FFFC000/01*016 e", serial="377533563436"  
> Found DFU: [0483:df11] ver=2200, devnum=29, cfg=1, intf=0, path="3-5", **alt=0**, name="@Internal Flash /0x08000000/04*016Kg,01*064Kg,07*128Kg", serial="377533563436"

* Run command **dfu-util -D update.dfu -a 0**, with selected memory region alt number
* Wait for operation to complete, then remove jumper and reboot device

### Windows
* Download application [DfuSe Demo](http://www.st.com/en/development-tools/stsw-stm32080.html)
* Download firmware update file from github
* Place jumper into DFU pins on PCB and connect USB cable
* Run DfuSeDemo
* Select **Internal Flash** from **Select target(s)** menu.
* In **Upgrade or Verify Action** click **Choose** and select firmware update file
* Click **Yes** in dialog box
* Wait for operation to complete, then remove jumper and reboot device