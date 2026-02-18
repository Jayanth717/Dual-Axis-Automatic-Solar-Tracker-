### Automatic Dual-Axis Solar Tracker

### Overview

This project focuses on the design and development of an automatic dual-axis solar tracking system that continuously aligns a photovoltaic (PV) panel perpendicular to sunlight. By dynamically tracking the sun’s position throughout the day, the system significantly improves power output and efficiency compared to a conventional static solar panel.

The tracker integrates embedded systems, sensor-based control, mechanical design, and data acquisition, making it a complete end-to-end renewable energy prototype.

### Motivation

With increasing concerns over climate change, global warming, and fossil fuel depletion, renewable energy sources have become essential. Solar energy is one of the most widely adopted sustainable energy sources; however, static solar panels fail to operate at maximum efficiency throughout the day due to the changing position of the sun.

This project addresses that limitation by implementing a dual-axis tracking mechanism to maximize solar irradiance on the panel.

### Problem Statement

Static solar panels receive maximum sunlight only for a limited duration each day. As the sun moves, the angle of incidence changes, resulting in reduced power generation and efficiency losses.

The challenge is to:

- Continuously track the sun’s position

- Adjust panel orientation in real time

- Improve voltage, power, and overall efficiency

### Solution Summary

The proposed system is a dual-axis solar tracker that:

- Uses LDR (Light Dependent Resistor) sensors to detect light intensity

- Processes sensor feedback using Arduino

- Controls two servo motors to rotate the panel along:

- Vertical axis (tilt)

- Horizontal axis (azimuth)

- Maintains optimal panel alignment with the sun throughout the day

### System Architecture

### Hardware Components

- Arduino microcontroller

- LDR sensors arranged for directional sensing

- Servo motors for dual-axis movement

- PV panel

- Mechanical mounting structure

### Software & Tools

- Arduino IDE (control logic)

- AutoCAD (mechanical design)

- TinkerCAD & Proteus (simulation)

- Excel PLX-DAQ (data acquisition and analysis)

### Working Principle

- LDR resistance varies with light intensity

- A voltage divider circuit converts light variation into voltage signals

- Arduino continuously compares sensor readings

- The system rotates the panel toward the direction of maximum light intensity

- The panel remains aligned until a new change in sunlight direction is detected

- This closed-loop feedback mechanism ensures optimal solar tracking.

### Methodology

- Sensor data acquisition using LDRs

- Signal processing and comparison in Arduino

- Servo motor actuation for dual-axis alignment

- Continuous feedback and adjustment

- Performance comparison with static solar panel

### Results & Discussion

### Data was collected using:

- Manual measurements

- Experimental setup with Excel PLX-DAQ

### Parameters analyzed:

- Voltage

- Current

- Power

- Efficiency

The dual-axis tracking system consistently outperformed the static system, demonstrating higher power output and improved efficiency throughout the day.

### Repository Contents

- Arduino/ – Source code for sensor reading and servo control

- CAD Design/ – AutoCAD models of the tracker structure

- Prototype/ – Physical build and assembly images

- Screenshots/ – Circuit simulations, graphs, and experimental results

- Project_Final Presentation.pptx – Final project presentation

### Technologies Used

- Arduino / Embedded C

- Servo Motors

- LDR Sensors

- AutoCAD

- TinkerCAD

- Proteus

- Excel PLX-DAQ

### Future Enhancements

- Integration of GPS-based solar tracking

- Replacement of LDRs with sun position algorithms

- IoT-based monitoring and remote data logging

- Improved mechanical stability for outdoor deployment

### Author 

Jayanth Kumar
