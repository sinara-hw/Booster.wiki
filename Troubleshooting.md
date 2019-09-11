If you see a red error led on any booster channel, please:
- connect to the [VCP](https://github.com/sinara-hw/Booster/wiki/VCP-interface) (USB) diagnostic interface
- run the `logstash` command and save its output
- check the status of the I2C bus on the misbehaving channel using the `i2cdetect` and `i2cerr` commands
- record the channel status with the `status` command
- record the device status using the `start` command. This logs continuously, so once it's printed status data you need to disable it with the `stop` command