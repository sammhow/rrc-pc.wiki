- TTL serial cable for RoverGauge
- DVB receiver for DAB radio - note that welle.io is not avaiable in the default repos.
- Temperature probe for outside and or inside temps

- To view output from the temperature sensor I used the 'Command Output [Plasma 6]' Widget
	- The command is `echo "Outside Temp:" ; echo $(/usr/local/bin/temp-sensor.py)"
	- And run it every 5000ms or so
	- You will also need to add ```w1-gpio``` and ```w1-therm``` to ```/etc/modules```
        - And ```dtoverlay=w1-gpio,gpiopin=27``` to ```usercfg.txt```
- To use the script included here the sensor will need to be connected to GPIO 27