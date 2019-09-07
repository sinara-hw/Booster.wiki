Booster provides a virtual COM (USB-serial) interface primarily used for debugging purposes. Users will generally not need to use this interface.

The serial port operates at 115200k Baud (8n1).

# Command help
Type `help <command>` to print detailed help (if available)  

# Commands
#### `devid`

Print device unique id

---

### `reboot`

Reboot device

---

### `version`

Print software version information  

---

### `bootloader`

Enters DFU bootloader

---

### `eepromr`

Read module EEPROM address  

eepromr usage:  
	`eepromr <channel id> <address>`
    
Used to read selected channel module EEPROM memory.
> eepromr 5 0  
> [eepromr] EEPROM reg[0] = 2"

---

### `eepromw`

Write module EEPROM address

eepromw usage:  
`eepromw <channel id> <address> <data>`  

Used to write to selected channel module EEPROM memory.
> eepromw 5 0 2  
> [eepromw] EEPROM reg[0] = 2  

---

### `task-stats` 

Display task info  

---

### `start`

Start the watch thread  

---

### `stop`

Stop the watch thread  

---


### `ifconfig`

Change or display network settings  

ifconfig usage:  
`ifconfig` - display network configuration info  
`ifconfig dhcp` - enable DHCP  
`ifconfig <ip src> <gw ip> <netmask>` - set static network address  

---


### `macconfig`

Change network MAC address  

macconfig usage:  
`macconfig default` - restore original MAC address  
`macconfig XX:XX:XX:XX:XX:XX` - sets selected MAC address  

---

### `enable`

Enable selected channel mask  

enable usage:  
`enable <channel mask>` - enable specified channel with bitmask. eg 255 enables all channels = 11111111  

---


### `disable`

Disable selected channel mask  

disable usage:  
`disable <channel mask>` - disable specified channel with bitmask. eg 255 disables all channels = 11111111  

---

### `bias`

Set channel bias voltage DAC value  

bias usage:  
`bias <channel> <value>` - sets specified DAC value for selected channel in order to adjust bias current.  

**Changes are not saved to EEPROM**  

---

### `int`

Set output interlock by raw value

int usage:  
`int <channel> <value>` - sets raw value to output interlock comparator  

---

### `intv`

Set output interlock by power level

intv usage:  
`intv <channel> <power>` - sets value for output interlock comparator based on output power

---

### `chanid` 

Display channel UUID

---


### `dac`
Set module DAC channel values

dac usage:
`dac <channel> <dac_channel> <value>` - sets selected channel DAC values. DAC channel range 0-1, value 0-65535  

---


### `detected`

Return detected channel bit mask

---

### `enabled`

Show enabled and sigon channel masks  

---

### `status`

Display channel brief status

---

### `i2cdetect`

Detect I2C devices on selected channel  

i2cdetect usage:  
`i2cdetect <channel>` - scan I2C bus for selected channel

---

### `clearint` 
Clear interlock status of selected channel  
clearcal usage:  
`clearcal <channel>` - clear selected channel interlock. If channel number is left blank all channel interlocks are cleared  

---

### `i2cw`

Write I2C on selected channel  
i2cw usage:  
`i2cw <channel> <address> <data>` - write one byte to selected channel address  

---

### `i2cr`
Read I2C on selected channel  
i2cr usage:  
`i2cw <channel> <address>` - read one byte from selected channel address  

---

### `currents`

Return list of all P30V currents

---

### `powercfg`

Configure powering channels after boot

---

### `fanlevel`

Configure minimum fan level while channels are enabled

---
