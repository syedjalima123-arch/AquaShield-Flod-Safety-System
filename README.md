🌊 AquaShield – Intelligent Flood Detection and Underpass Safety System

Smart Sensing, Safer Roads.

1. Project Overview

AquaShield is an Arduino Uno-based intelligent flood detection and underpass safety system developed and simulated using the ElectronicWings EWsim platform.

The project aims to improve road safety by monitoring changing water levels in underpasses and automatically responding to potentially dangerous flooding conditions.

It uses an analog input to simulate water-level measurements, processes the readings through embedded C/Arduino programming and activates appropriate safety mechanisms. The system integrates LED indicators, an emergency buzzer, a servo-operated road barrier and an HD44780 LCD display.

2. Problem Statement

During heavy rainfall, underpasses and low-lying roads can become flooded within a short period. Drivers may not recognize the increasing water depth, potentially leading to dangerous accidents and vehicle damage.

Traditional warning signs and manual monitoring may not provide sufficiently quick responses to changing water conditions.

AquaShield addresses this problem by introducing an automated monitoring and warning mechanism that identifies different water-level conditions and controls road access accordingly.

3. Proposed Solution

AquaShield continuously monitors a simulated water-level input and classifies the readings into three operating conditions:

- SAFE: Green LED is activated, and the road barrier remains open.
- WARNING: Yellow LED is activated to indicate increasing water levels.
- DANGER: Red LED and emergency buzzer are activated, and the servo motor closes the road barrier.

An HD44780 LCD provides real-time information about the calculated water-level percentage and corresponding safety status.

4. Hardware Components

Component| Purpose
Arduino Uno| Main processing and control unit
100KΩ Potentiometer| Simulates water-level sensor input
Servo Motor| Controls the automatic road barrier
Green LED| Indicates safe condition
Yellow LED| Indicates warning condition
Red LED| Indicates danger condition
Buzzer| Provides audible emergency alert
HD44780 LCD| Displays water level and system status
220Ω Resistors| Protect LEDs
Breadboard and jumper wires| Circuit connections

5. Software and Technologies

- Simulation Platform: ElectronicWings EWsim
- Microcontroller: Arduino Uno
- Programming Language: Arduino C/C++
- Analog Input Processing
- Conditional Statements
- Servo Motor Interfacing
- LCD Interfacing using 4-bit mode
- Embedded System Design

6. Working Principle

The system uses a 100KΩ potentiometer connected to analog pin A0 to simulate changing water levels.

The Arduino reads the analog value, converts it into a percentage and determines the corresponding risk category.

Water-level classification:

Water Level| Condition
Below 20%| SAFE
20–49%| WARNING
50% and above| DANGER

Based on the classification, the controller automatically updates the LEDs, buzzer, servo motor and LCD display.

7. Step-by-Step Implementation

Step 1 – Simulation Setup

Created a new project in EWsim and selected Arduino Uno as the main controller. Added all required electronic components to the simulation workspace.

Step 2 – Analog Input Interfacing

Connected a 100KΩ potentiometer to analog pin A0. The potentiometer provides variable analog readings to represent changing water levels.

Step 3 – Embedded Programming

Developed the Arduino program to read analog values, calculate water-level percentages and classify conditions using conditional statements.

Step 4 – LED Indication

Interfaced three LEDs to represent SAFE, WARNING and DANGER conditions. Programmed the controller to activate the appropriate LED automatically.

Step 5 – Emergency Alert Integration

Connected a buzzer to generate an audible warning when the system detects a dangerous water level.

Step 6 – Automatic Barrier Control

Interfaced a servo motor to control the road barrier. The barrier remains open during SAFE and WARNING conditions and closes automatically during DANGER conditions.

Step 7 – LCD Integration

Connected an HD44780 LCD in 4-bit mode to display the calculated water-level percentage and current system status.

Step 8 – Simulation and Testing

Tested the complete system under different input conditions and verified the operation of all connected components. Successfully demonstrated all three operating conditions.

8. Simulation Results

The following results were successfully demonstrated:

Test Condition| Expected System Response
SAFE (10%)| Green LED ON, barrier open
WARNING (35%)| Yellow LED ON, warning displayed
DANGER (75%)| Red LED ON, buzzer ON, barrier closed

The LCD dynamically displays the corresponding water-level percentage and safety status.

9. Key Features

- Simulated real-time water-level monitoring.
- Three-level risk classification.
- Automatic traffic indication.
- Audible emergency warning.
- Servo-based automatic barrier control.
- Real-time LCD status display.
- Integrated embedded control logic.

10. Future Enhancements

The project can be extended into a physical prototype by replacing the simulated potentiometer with an actual water-level sensor or ultrasonic sensor.

Additional improvements include:

- IoT-based remote monitoring.
- Mobile application notifications.
- Wireless emergency alerts.
- Cloud-based water-level data logging.
- Multiple underpass monitoring.

11. Conclusion

AquaShield demonstrates the application of embedded systems and automation in addressing a real-world road safety challenge.

By integrating analog input processing, embedded programming, visual and audible alerts, LCD interfacing and actuator control, the project successfully demonstrates an intelligent flood-monitoring and underpass safety system through EWsim simulation.

This project strengthened practical understanding of embedded C programming, hardware interfacing, sensor simulation, control logic and system integration.

---

Project Name: AquaShield – Intelligent Flood Detection and Underpass Safety System

Developed by: Seyyad Alima Afrin J.

Platform: ElectronicWings EWsim

Controller: Arduino Uno

Project Domain: Embedded Systems | Smart Automation | Road Safety
