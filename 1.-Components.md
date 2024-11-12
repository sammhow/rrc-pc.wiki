I have used off the shelf components which are relatively cheap and easy to get hold of

- Raspberry Pi
	- Preferably a 5 with an NVMe hat for improved boot time and general performance
        - An RPi 4 works perfectly well, but takes quite a bit longer to get to the login screen

- 7in Touch screen
        - I used a 7" Elecrow QLED touchscreen

- GPS receiver
	- I used a GlobalSat BU-353-S4 USB GPS Receiver
        - Needs to be in NMEA mode - ```gpsctl -f -n -s 4800 /dev/ttyUSB[0 or whatever]```

- USB sound card

- Programmable relay to auto power off the PC
	- [Multi-Functional 6V-28V Time Delay Relay](https://timers.shop/Multi-Functional-6V-28V-Time-Delay-Relay-Timer--10-amp-V8_p_79.html) is the only one I have found that does exactly what I need
        - You'll also need the [Universal programmer](https://timers.shop/Universal-programmer-for-timer-V8_p_78.html)
- I had problems with the voltage drop causing the RPi to reboot when starting the engine. I have now added a small 12v 1.2Ah lead acid battery and a diode which has cured the issue.

- 2x 12v-5v converters - one for RPi power the other for a powered USB hub
  - The RPi struggles to power much more than the screen - a 4 won't do the screen and an NVMe drive
  - I use a hub for the sound, gps and TTL adaptors (and NVMe with a RPi 4)

- 12v-3v converter to trigger power-off counter.
        - DollaTek 1117 are suitable

Connect the 3v output of the trigger converter to GPIO 17 and the ground to Pin 6

I also recommend a physical switch on the power in line to the RPi so that it can be power cycled independently to the vehicle ignition switch.

Wiring diagram - I take no responsibility for your wiring skills


![wiring diagram](https://github.com/user-attachments/assets/a878359d-22d1-4f4d-9c41-72741ea5417f)


