We want to run our python DAQ on powerup of the Pi  
therefore we create a service file:  
``
[Service]  
WorkingDirectory=/home/pi/  
ExecStart=node /home/pi/logger2.py  
Restart=always  
StandardOutput=syslog  
StandardError=syslog  
SyslogIdentifier=logger2  
User=root  
Group=root  
Environment=NODE_ENV=production  
[Install]  
``
Put that file into /etc/systemd/system/logger2.service  
Make sure it is readable/writeable/executable by root:  
`$ sudo cp   propanel.service  /etc/systemd/system/  
$ sudo chmod u+rwx /etc/systemd/system/propanel.service`

test
test  
test