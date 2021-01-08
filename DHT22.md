### The DHT22 provides temperature and relative humidty.

We followed the information from this [site](https://pimylifeup.com/raspberry-pi-humidity-sensor-dht22/) to setup the sensor correctly on our Raspberry Pis

## Table of contents
1. [Connect the hardware](#connect)
2. [Run DHT22 Script](#run_dht22)

<a name="connect"></a> 
## Connect the hardware
The DHT22 sensor is equipped with 3 pins for Power, ground and data. Power and ground pins were connected in parallel to the BME280 pins.
* Pin 1 (marked with + on the sensor) is connected to the 3,3V
* Pin 3 (marked with - on the sensor) is connected to the ground
* Pin 2 (marked with "out") is the data pin and we connected to the GPIO 4 on the Raspberry Pi.

<a name="run_dht22"></a>
## Run DHT22 Script
Find the script to test the functionality of the DHT22 sensor [here](https://github.com/mjdeventer/AQ-JDMB/blob/main/DHT22.py)
