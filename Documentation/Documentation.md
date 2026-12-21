\# Fast Line Follower Robot



A high-speed autonomous line-following robot developed for the TechnoXian robotics competition, featuring a custom brushless drivetrain, integrated PCB chassis, active vacuum traction system, and PID-based line tracking.



!\[Project Banner](Images/project-banner.jpg)



\## Overview



This project involves the design and development of a high-speed autonomous line follower robot built for the \*\*TechnoXian 2024\*\* competition.



Unlike conventional line followers that use geared DC motors, this robot employs high-RPM RS2205 brushless motors coupled with custom-designed 2:1 gear reduction assemblies. The mechanical drivetrain, electronics, and chassis were developed with the objective of achieving a compact, lightweight, and high-performance robotic platform.



An additional vacuum-based traction system was incorporated to generate downward force and improve the robot's grip on the track during high-speed operation.



The robot uses a Teensy 4.1 microcontroller, a Pololu QTR-16A analog reflectance sensor array, and PID-based control for autonomous line tracking.



\## Key Features



\- Custom 2:1 gear reduction assemblies for brushless motors.

\- RS2205 high-RPM brushless motors.

\- 3D-printed PETG gearbox and wheels.

\- Rubber-sleeved wheels for improved traction.

\- Configured Bluejay firmware on a 4-in-1 ESC for bidirectional motor operation.

\- Active vacuum traction system using an axial fan.

\- Pololu QTR-16A 16-channel analog reflectance sensor array.

\- Teensy 4.1-based control system.

\- PID-based autonomous line-following algorithm.

\- Custom PCB serving as both the electronics platform and structural chassis.



\## System Architecture



The robot consists of five primary subsystems:



1\. Line sensing and position estimation.

2\. Main controller and PID processing.

3\. Brushless motor drive system.

4\. Mechanical drivetrain.

5\. Active vacuum traction system.



\### Control Architecture



```text

&#x20;      QTR-16A Sensor Array

&#x20;               |

&#x20;               v

&#x20;      Teensy 4.1 Controller

&#x20;               |

&#x20;               v

&#x20;      Line Position Estimation

&#x20;         (QTR Library)

&#x20;               |

&#x20;               v

&#x20;         PID Controller

&#x20;               |

&#x20;               v

&#x20;      Differential Motor Control

&#x20;               |

&#x20;               v

&#x20;        4-in-1 ESC

&#x20;         /       \\

&#x20;        v         v

&#x20;   Left Motor  Right Motor

&#x20;        |         |

&#x20;        v         v

&#x20;    Gearbox     Gearbox

&#x20;        |         |

&#x20;        v         v

&#x20;      Wheels and Robot Motion

```



The vacuum traction system operates as an additional subsystem using a dedicated brushless motor and axial fan.



\## 1. Mechanical Design



\### Custom Gear Reduction Assembly



One of the primary engineering challenges was adapting high-speed brushless motors for a ground-based robotic application.



The RS2205 motors operate at high RPM, making direct coupling to the wheels unsuitable for the desired drivetrain characteristics.



To address this, custom gear reduction assemblies were designed and manufactured.



\*\*Design specifications:\*\*



\- Gear reduction ratio: 2:1.

\- Configuration: Single pair of gears.

\- Motor arrangement: Independently geared left and right motors.

\- Manufacturing process: 3D printing.

\- Material: PETG.



The reduction assembly lowers the output speed while increasing the available output torque, making the motors more suitable for driving the robot.



\### Custom Wheels



The wheels were also designed and 3D printed using PETG.



To improve grip on the competition track, rubber sleeves were stretched over the printed wheels, providing an additional friction surface.



\### Integrated PCB Chassis



Instead of using a conventional chassis, the custom-designed PCB itself served as the structural base of the robot.



The PCB was designed to accommodate the electronics and mechanical assemblies while minimizing the overall footprint.



Key design considerations included:



\- Compact component placement.

\- Direct mounting of the drivetrain and other assemblies.

\- Integration of the ESC between the PCB and secure solder connections on both sides.

\- Additional switches reserved for future functionality and expansion.



This approach combined the electronics platform and mechanical mounting structure into a single integrated assembly.



\## 2. Brushless Motor Drive System



\### RS2205 Brushless Motors



The robot uses RS2205 brushless motors as its primary drive motors.



Their high rotational speed, compact form factor, and power density made them suitable for the high-speed drivetrain.



However, bidirectional operation was necessary to support differential-drive steering.



\### 4-in-1 ESC and Bluejay Firmware



A 4-in-1 Electronic Speed Controller was used to drive the brushless motors.



Bluejay firmware was configured for RC operation, enabling bidirectional motor control.



This allowed the controller to command clockwise and anticlockwise motor rotation, supporting forward and reverse movement of each drive wheel.



The independent control of both motors enabled differential steering.



\## 3. Active Vacuum Traction System



An additional feature of the robot was its active vacuum-based traction mechanism.



A custom suction shroud was integrated into the robot's assembly, with a small brushless motor driving an axial fan.



The fan generates airflow through the shroud, creating a pressure difference intended to produce additional downward force on the robot.



\*\*Objectives:\*\*



\- Increase the normal force acting on the wheels.

\- Improve tyre-to-track grip.

\- Reduce the likelihood of losing traction during high-speed manoeuvres.

\- Improve stability during rapid directional changes.



This system was designed as an additional traction mechanism alongside the rubber-sleeved wheels.



\## 4. Line Sensing System



\### Pololu QTR-16A



The robot uses a Pololu QTR-16A analog reflectance sensor array for line detection.



The sensor array consists of 16 reflectance sensing channels, allowing the controller to obtain a detailed representation of the line's position relative to the robot.



The analog sensor readings are processed using the Pololu QTR library to estimate the line position.



This position information is subsequently used by the PID controller to calculate steering corrections.



\## 5. Main Controller



\### Teensy 4.1



The Teensy 4.1 serves as the primary controller of the robot.



It was selected primarily for its processing capabilities and sufficient analog input availability to interface with the 16-channel QTR sensor array.



\*\*Controller responsibilities:\*\*



\- Acquiring analog reflectance sensor readings.

\- Calculating line position using the QTR library.

\- Executing the PID control algorithm.

\- Generating differential motor control commands.

\- Coordinating the robot's movement.



\## 6. Control Algorithm



\### PID-Based Line Following



A Proportional-Integral-Derivative (PID) controller was implemented to maintain the robot's alignment with the track.



The QTR library calculates the estimated line position from the sensor readings. The controller compares this position with the desired reference position to determine the tracking error.



The PID algorithm processes this error and generates a steering correction.



The resulting correction is applied to the individual motor commands to control the robot's direction.



The three PID terms contribute as follows:



\- \*\*Proportional:\*\* Responds to the current tracking error.

\- \*\*Integral:\*\* Accounts for accumulated tracking error.

\- \*\*Derivative:\*\* Responds to changes in tracking error.



This enables continuous steering corrections as the robot follows the track.



\## 7. Hardware Specifications



| Component | Specification |

|---|---|

| Main Controller | Teensy 4.1 |

| Line Sensor | Pololu QTR-16A |

| Drive Motors | RS2205 Brushless Motors |

| Motor Driver | 4-in-1 ESC |

| ESC Firmware | Bluejay (configured) |

| Gear Reduction | Custom 2:1 |

| Gearbox Material | PETG |

| Wheel Material | PETG with rubber sleeves |

| Traction System | Axial fan with custom suction shroud |

| Chassis | Custom-designed PCB |

| Control Algorithm | PID |



\## 8. Competition \& Achievements



\### TechnoXian 2024



The first iteration of this robot was developed and participated in the TechnoXian 2024 robotics competition.



Although the team did not secure a podium finish in its first year, the experience provided valuable insights into high-speed robotic motion, drivetrain design, traction management, and control optimization.



\### TechnoXian 2025



Building upon the experience gained during the initial development and competition, the team returned the following year and achieved a \*\*2nd-place podium finish\*\*.



This milestone reflected the team's continued development and improvement in competitive robotics.



\## 9. Technologies \& Tools



\- \*\*Embedded Systems:\*\* Teensy 4.1, C/C++.

\- \*\*Motor Control:\*\* Brushless DC motors, ESC, Bluejay.

\- \*\*Sensors:\*\* Pololu QTR-16A.

\- \*\*Control Systems:\*\* PID control.

\- \*\*Mechanical Design:\*\* 3D printing, PETG, custom gear design.

\- \*\*Electronics:\*\* Custom PCB design.

\- \*\*Prototyping:\*\* Mechanical fabrication and hardware integration.



\## 10. Repository Structure



```text

Fast-Line-Follower-Robot/

│

├── README.md

├── LICENSE

├── .gitignore

│

├── Firmware/

│   └── Fast\_Line\_Follower/

│

├── Hardware/

│   ├── Schematic/

│   ├── PCB/

│   └── Wiring\_Diagram/

│

├── CAD/

│   ├── Gearbox/

│   └── Wheels/

│

├── Documentation/

│

└── Images/

```



\## 11. Future Improvements



Potential areas for further development include:



\- Optimization of gear geometry and drivetrain efficiency.

\- Improved vacuum shroud geometry and airflow management.

\- Further reduction of overall robot weight.

\- Improved PID tuning and control response.

\- Additional performance measurements and testing.



\## License



This project is licensed under the MIT License. See the \[LICENSE](LICENSE) file for details.



\---



\*\*Developed for TechnoXian Robotics Competition.\*\*



\*Designed, fabricated, and developed with a focus on high-speed robotics, embedded control, and mechanical innovation.\*

