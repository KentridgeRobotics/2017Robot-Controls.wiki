Welcome to the 2017Robot-Controls wiki!

## Useful links
* WPI Screenstep: https://wpilib.screenstepslive.com/s/4485
* Adding 3rd party libraries for hardware: http://wpilib.screenstepslive.com/s/4485/m/13503/l/682619-3rd-party-libraries
* In particular, we need to install "CTRE Libraries and Software for FRC Motor Controllers": http://www.ctr-electronics.com/control-system/hro.html#product_tabs_technical_resources
* Once you have that, more information on how to implement the Talon SRX can be found in the software manual (http://www.ctr-electronics.com/downloads/pdf/Talon%20SRX%20Software%20Reference%20Manual.pdf) starting at page 30
* CANTalon Java API (http://www.ctr-electronics.com/downloads/api/java/html/index.html)
* FRC 2017 game manual: http://www.firstinspires.org/resource-library/frc/competition-manual-qa-system
* Parallax IR Sensor datasheet (graph on page 5): http://www.mouser.com/ds/2/321/gp2y0a21yk_e-3493.pdf


More on configuring your Java project:

You'll probably need to add External Jar Files to your project, to get it to build. Here's how you do that:
* Right click on the name of the project and select "Properties" from the pop-up menu.
* In the Properties screen, select "Java Build Path"
* Select the "Libraries" tab
* Click "Add External JARs..."
* In the file menu that pops up, select all the .jar files from C:\Users\YOURNAME\wpilib\java\lib
* Then do it again, and select the one .jar file from C:\Users\YOURNAME\wpilib\user\java\lib

## Lunar Lander

There's a fun Java game for learning Java programming here:
- https://github.com/cpdupuis/LunarLander




That should make everything build
## 

SN: M82X13820