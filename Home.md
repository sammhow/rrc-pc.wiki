Welcome to the rrc-pc wiki!

This is the basic setup of a car pc for a Range Rover Classic - although it could be for anything

![homescreen](https://github.com/user-attachments/assets/675c1967-6542-4735-a9d1-93a96aadab90)

[RoverGauge](https://github.com/colinbourassa/rovergauge) and [libcomm14cux](https://github.com/colinbourassa/libcomm14cux) are the things that make this specific to the Range Rover 

For example, you could add [MEMSGauge](https://github.com/colinbourassa/memsgauge) with [librosco](https://github.com/colinbourassa/librosco) for the Mini

I created this because I haven't found anything else that does exactly what I want

It's designed to be completely standalone, and doesn't require an internet connection to operate.
  - You will need a network connection to do the initial install, and to update packages and maps etc.

[CrankShaft](https://getcrankshaft.com) is a great option if you want to use AndroidAuto, but it hasn't been updated for a while

I used PostmarketOS with PlasmaMobile because it gives the best experience for a touch interface that I have tried.

The system has a small Python script which monitors a GPIO pin to detect when the ignition is switched off. 
Once the ignition is switched off, the counter immediately blanks the screen, then waits 9 minutes - enough time to pay for petrol etc. - before soft powering off the RPi

If the ignition is switched back on within 9 minutes the screen should power back up and automatically unlock the session (touching the screen while it is off also brings it back)

After 10 minutes the programmable relay cuts power, saving the battery

Remember to drive carefully and concentrate on the road.
