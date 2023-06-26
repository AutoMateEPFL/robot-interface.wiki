# Mechanical Design

The mechanical design of the robot is based on the laser cutter [ACRO](https://makersupplies.dk/de/cnc-maschinen-bausatze/andere-bausatze/acro-laserschneider/acro-laserschneider-openbuilds-acro-500x500) supplied by openbuilds. The z-axis was completely custom made but inspired by the z-axis of the the [farmbot](https://farm.bot/). 

## Possible Improvements

We noticed that the platform is large for a normal biological lab. The current version, with a dimension of 750 x 1000 does not fit into a fume hood. Also, the extension in the Z-axis was a problem as these biological labs often have stowage room above working tables. This limits the available vertical space, as can be seen in the picture below.

<p align="center">
<img src="https://github.com/AutoMateEPFL/robot-interface/assets/16036727/948f9f62-26e7-4484-a12f-07ff5bf1b0fe" width="500">
</p>

### Z-Axis
In the current design iteration, the z-axis starts dropping if power to the motion controller is cut. This should be prevented to keep the end effector out of the working area. A possible solution could be to change the pitch on the threaded rod.

Another possibility is to make a holder for the end effector in the home position. As the z-axis is always first homed, this solution should not interfere with the homing procedure. But it would be necessary to implement collision avoidance during protocols.


### Electrical compartment
The electrical components are either fixed to the frame or are freely movable, like the Power supply. This is not a good solution if the robot should be delivered to a customer. All the components should be in an electronics box or mounted below the baseplate. This would also improve the optical appearance of the platform.


# Electrical Design
There are three main electrical components to the electrical design. These components are listed in the following and how communication to each component is done. 

[**X32 BlackBox motion controller**](https://openbuildspartstore.com/BlackBox-Motion-Control-System-X32)

_Purpose:_ It controls the motion of the stepper motors and, therefore the positioning of the end effector

_Communication:_ Serial communication, sending G code and GRBL-specific strings

[**U2D2 Dynamixel controller board**](https://emanual.robotis.com/docs/en/parts/interface/u2d2_power_hub/)

_Purpose:_ This board supplies the dynamixels with power and enables a serial connection with the motors. 

_Communication:_ Serial connection using the dynamixel SDK as an interface

[**Raspberry Pi**](https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/)

_Purpose:_ The Raspberry Pi was meant to be the main computer to control the BlackBox and the dynamixels. However, it was easier to replace the RaspberryPi Pi with a laptop for development purposes.

_Communication:_ The Raspberry Pi is connected to the internet over Lan. Then you can SSH into the Raspberry Pi to launch any commands.





The motion control of the robot is done with a grbl

## Power supply

All the components are powered by one 24 V Power supply. As the dynamical requires 12 volts and the Arduino requires 5V, buck-converters put in the serial are used to provide the required voltages. This wiring can be seen in the figure below.


<p align="center">
<img src="https://github.com/AutoMateEPFL/robot-interface/assets/16036727/90b6886b-321b-4d26-b871-ceecc7a2ed1f" width="800">
</p>


