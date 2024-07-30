- This has pre-built versions of the excellent RoverGauge and libcomm14cux
    - https://github.com/colinbourassa/rovergauge
    - https://github.com/colinbourassa/libcomm14cux
  - They are easy to compile, but building from source requires a host of packages I didn't want on my working device


- There is an issue with permissions on WiFi connections, if it doesn't connect at boot time -
	- Edit /etc/NetworkManager/system-connections/[your wifi].nmconnection and remove the permissions
		- Before ```permissions=user:user:;```
		- After ```permissions=```
- If using a Raspberry Pi 4 I would suggest overclocking it

- You will probably need active cooling (i.e. a fan) for the Raspberry Pi

- In Waydroid, if apps like Amazon Music are not showing full screen and look like they are in portrait mode, try
    - Install Rotation Control and fix it to portrait
    - ```waydroid shell```
    - ```wm set-fix-to-user-rotation disabled```


