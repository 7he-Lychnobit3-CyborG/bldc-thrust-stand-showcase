# BLDC Motor Thrust Stand

A test stand and desktop dashboard for evaluating brushless (BLDC) motor and propeller combinations used on drones.

![Thrust stand with the dashboard running on a laptop](thrust-stand-setup.jpg)

## About the project
A thrust stand holds a motor and propeller securely while the throttle is varied, so that performance can be studied before the motor goes on an aircraft. This project combines a custom-built stand, Arduino firmware and a Python dashboard connected over a serial link.

## Hardware
• Aluminium extrusion frame with a front-mounted motor plate<br>
• BLDC motor and propeller driven through an ESC<br>
• Arduino Mega controller<br>
• Load cell with HX711 amplifier for thrust measurement<br>
• Interrupt-based RPM sensing and a piezo vibration sensor<br>
• Enclosure with an on-board digital meter

## Dashboard
![Thrust monitor dashboard](dashboard.png)

*In this version of the dashboard, the RPM, thrust, vibration and temperature readings shown are simulated.*

• Throttle lever with live PWM value<br>
• Start, stop, abort, reset and all-stop controls<br>
• Tare button for zeroing<br>
• RPM and thrust gauges, vibration trace and temperature bar<br>
• System status, telemetry log and session peak summary

## Earlier version (v1.0)
![Version 1.0 of the thrust tester](dashboard-v1.png)

Version 1.0 has thrust, PWM, RPM, motor health and run time tiles, with an analysis log and a test report panel.

## Technology
Arduino (C++), Python, Tkinter, serial communication

## Source code
The source code is private. A demonstration is available on request.

## Author
Designed and developed by **Subhamoy Paul**<br>
GitHub: [7he-Lychnobit3-CyborG](https://github.com/7he-Lychnobit3-CyborG)

Copyright (c) 2026 Subhamoy Paul. All rights reserved.

## Contact
📞 **Phone:** +91 72783 18398<br>
📧 **Email:** [subhamoy.paul7278318398@gmail.com](mailto:subhamoy.paul7278318398@gmail.com)<br>
💼 **LinkedIn:** [Subhamoy Paul](https://www.linkedin.com/in/subhamoy-paul-b65179294)
