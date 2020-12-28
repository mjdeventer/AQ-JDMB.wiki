### The BME280 provides temperature, relative humidty and atmospheric pressure via a I2C interface.

We followed the information from this [site](https://www.raspberrypi-spy.co.uk/2016/07/using-bme280-i2c-temperature-pressure-sensor-in-python/) to setup the sensor correctly on our Raspberry Pis

## Table of contents
1. [Configure I2C](#configure)
2. [Connect Hardware](#connect)
3. [Check Hardware Address](#check)
4. [Download BME280 Script](#download)
5. [Run BME280 Script](#run_bme280)
6. [Plot data](#plot)

<a name="configure"></a>
## Before starting we need to configure the I2C interface on the Raspberry Pi 
* This can be done either selecting "Interfacing Option" after opening a Terminal followed by the comand `sudo raspi-config`, or navigating to **Menu>Preferences>Raspberry Pi Configuration** and, under the "Interface" tab, enabling I2C.
* Debugging and initialisation of the interface run:
`sudo apt-get update` followed by `sudo apt-get install -y python-smbus i2c-tools`
* Shutdown and reboot the Pi running:
`sudo halt` and, after reboot, check the I2C status running: `lsmod | grep i2c_`. If the command list a "i2c_bcmXXXX" device, the module is running correctly.

<a name="connect"></a>
## Connecting the hardware

| Module    | Description | GPIO Header Pin|
| ----------|:------------|:---------------|
| VCC       | 3.3 V       | P1-01          |
| GND       | Ground      | P1-06          |
| SCL       | I2C SCL     | P1-05          |
| SDA       | I2C SDA     | P1-03          |

On the BME280 that we used we found other names for the Pin. Instead of SCL and SDA we found SCK and SDI. After a little search we found [here](https://www.reddit.com/r/AskElectronics/comments/8g21wf/what_is_the_difference_between_scl_and_sck/) that SCL "is the clock line for an I2C bus, while SCK is the clock line for SPI communication. The hardware difference is usually SCK is a puch-pull output driven by the master while SCL is an open drain signal pulled low by the master". We assumed that we can use SCL as SCK and SDA as SDI. So far everything worked smoothly. 

<a name="check"></a>
## Checking hardware address
After connecting the BME280 and powering the Raspberry Pi we need to test the hardware connection by running in terminal:
`i2cdetect -y 1`
which in our case gives shows that we have 1 device connected and its address is hex=77
(which corresponds to 119 in dec).

<a name="download"></a>
## Dowload the BME280 script
The python script that we used for this program was created by Matt Hawkins and the code can be downloaded [here](https://bitbucket.org/MattHawkinsUK/rpispy-misc/raw/master/python/bme280.py) using:

`wget https://bitbucket.org/MattHawkinsUK/rpispy-misc/raw/master/python/bme280.py`

<a name="run_bme280"></a>
## Run the script and pull data from the sensor

After connecting the hardware to the RaspberryPi and search the correct I2C address we can simply run the script in terminal using:

`python bme280.py`

This script returns the **Chip ID** and the **Chip Version** via the function `readBME280ID` and the **temperature, relative humidity and pressure**
via the `readBME280All` function. 

<a name="plot"></a>
## Use the function on the following [link](https://github.com/mjdeventer/AQ-JDMB/blob/main/bme280_graph.py) to plot the data

