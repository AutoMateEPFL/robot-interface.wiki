This page is dedicated to the motion controller of the robotic platform. The Openbuilds [BalckBox X32](https://openbuildspartstore.com/BlackBox-Motion-Control-System-X32) controls the movement through stepper motors.

# Firmware

The BlackBox motion controller runs [grblHAL](https://github.com/grblHAL/core) an adapted version of the original (grbl)[https://github.com/grbl/grbl] controller. GRBL is a free, open-source, high-performance software for controlling the motion of machines. It was initially designed for the Arduino Uno to run a 3-axis CNC machine.

In the [wiki](https://github.com/grbl/grbl/wiki/Interfacing-with-Grbl) of the original grbl the communication protocol is very well documented. The interface for the grbl controller was based on this documentation.

## Settings
Grbl has several settings that can be adjusted, like the maximum range of the different axis. These settings can best be changed with the [OpenBuilds CONTROL](https://software.openbuilds.com/) software. The OpenBuilds control software allows you to download these settings. These settings are stored here : `robotinterface/hardware_control/FirmwareSettings/grbl-settings.txt`.


# Hardware
How to wire up the BlackBox controller is pretty self explanatory, just the connection of the second y-axis motor requires special care as the rotation direction has to be inverted. This can be done by changing the order of the cables, as can be seen in the picture below.

<p align="center">
 <img src="https://github.com/AutoMateEPFL/robot-interface/assets/16036727/2636761b-3a29-4eb6-a996-046234942134" width="500">
</p>

