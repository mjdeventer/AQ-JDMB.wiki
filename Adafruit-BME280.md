### The BME280 provides temperature, relative humidty and atmospheric pressure via a I2C interface.

We followed the information from this [site](https://www.raspberrypi-spy.co.uk/2016/07/using-bme280-i2c-temperature-pressure-sensor-in-python/) to setup the sensor correctly on our Raspberry Pis

1. **Before starting we need to configure the I2C interface on the Raspberry Pi**

* This can be done either selecting "Interfacing Option" after opening a Terminal followed by the comand `sudo raspi-config`, or navigating to **Menu>Preferences>Raspberry Pi Configuration** and, under the "Interface" tab, enabling I2C.
* Debugging and initialisation of the interface run:
`sudo apt-get update` followed by `sudo apt-get install -y python-smbus i2c-tools`
* Shutdown and reboot the Pi running:
`sudo halt` and, after reboot, check the I2C status running: `lsmod | grep i2c_`. If the command list a "i2c_bcmXXXX" device, the module is running correctly.

2. **Connect the hardware**

