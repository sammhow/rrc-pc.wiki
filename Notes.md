- To run the Ansible, use the command line

    ```ansible-playbook -i hosts site.yml --ask-become-pass --become```

- This has pre-built versions of the excellent RoverGauge and libcomm14cux
    - https://github.com/colinbourassa/rovergauge
    - https://github.com/colinbourassa/libcomm14cux
  - They are easy to compile, but building from source requires a host of packages I didn't want on my working device

- If you want the system to stop automatically logging in at boot time remove `LockOnStart=false` from .config/kscreenlockerrc

- There is an issue with permissions on WiFi connections, if it doesn't connect at boot time -
	- Edit /etc/NetworkManager/system-connections/[your wifi].nmconnection and remove the permissions
		- Before ```permissions=user:user:;```
		- After ```permissions=```

        - It looks like this has been fixed in v24.12
- If using a Raspberry Pi 4 I would suggest overclocking it

- You will probably need active cooling (i.e. a fan) for the Raspberry Pi

- In Waydroid, if apps like Amazon Music are not showing full screen and look like they are in portrait mode, try
    - Install Rotation Control and fix it to landscape
    - ```waydroid shell```
    - ```wm set-fix-to-user-rotation disabled```

- Also in Waydroid, strangely it doesn't seem to get the screen width correct, with my screen at least.
    - Use the ```waydroid prop set persist.waydroid.width``` command to set it
        - I ended up setting that to 980 - restart Waydroid and the app to make sure it looks correct

- I had major issues with the GPS signal after installing a new slightly tinted windscreen. Even my phone struggles to get a signal
    - Since adding an external GPS aerial and a usb powered repeater the signal is rock solid.
