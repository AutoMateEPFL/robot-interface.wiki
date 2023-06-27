<p align="center">
<img src="https://github.com/AutoMateEPFL/robot-interface/assets/16036727/f08f9100-398f-4c9b-a025-1d1bf1a9efb5" width="500">
</p>

# AutoMate Platform Wiki

Welcome to the comprehensive documentation of the AutoMate platform. Here, you will find information regarding the practical usage, architecture, and implementation of the platform.

## Platform Architecture Overview

The entire project's codebase is designed around a two-tier architectural model consisting of a presentation layer (to be implemented in future iterations) and an application layer. The overview of this structure is also shown in the figure below.

### Future Presentation Layer

The presentation layer, once developed, will serve as the user interface, facilitating interaction with the robot. This front-end layer will enable users to seamlessly access and control the functionality the AutoMate platform offers.

### Application Layer

The application layer represents the core of the AutoMate platform, incorporating two integral software components: the hardware interface and the REST API server.

#### Hardware Interface

The hardware interface allows for direct interaction and control over the underlying robotic hardware, translating high-level commands into lower-level instructions that the robot can execute. This Hardware interface is designed, so that it can also run as a standalone software package on a personal computer.

#### REST API Server

The REST API server component facilitates communication between the hardware interface and any potential front-end interface, transmitting commands and relaying responses. An initial attempt was made to construct the server using the FastAPI framework, but the implementation process has yet to be completed.




<p align="center">
<img src="https://github.com/AutoMateEPFL/robot-interface/assets/16036727/ae9034bf-b511-44d7-8847-5f95e34c1f5e" width="700">
</p>


