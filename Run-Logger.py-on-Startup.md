# We want to run our python data acquisition and logger on powerup of the Pi without the need to attach a keyboard or screen: 
in the example below, we assume that your python logger is named "**logger.py**"   
credits to [Matt](https://www.raspberrypi-spy.co.uk/2015/10/how-to-autorun-a-python-script-on-boot-using-systemd/) from raspberrypi-spy
### 1. create a service file using the command line editor:  

```python
sudo nano /lib/systemd/system/logger.service
```  
  
### 2. configure the service file:  
```python
[Unit]
Description=Logger Service
After=multi-user.target

[Service]
Type=idle
ExecStart=/usr/bin/python3 /home/pi/logger.py

[Install]
WantedBy=multi-user.target
```  
   
### 3. exit the command line editor by:  
[CTRL-X], [Y] then [ENTER]  
### 4. Set permissions:
```python
sudo chmod 644 /lib/systemd/system/logger.service
```
### 5. Configure systemd during startup:
```python
sudo systemctl daemon-reload
sudo systemctl enable logger.service
```

### 6. Reboot the Pi and your custom service should run :
```python
sudo reboot
```
### 7. check the status of your service using :
```python
sudo systemctl status logger.service
```
### 8 if needed: stop the service
```python
sudo logger.service ssh stop 
```

sudo service ssh stop
  