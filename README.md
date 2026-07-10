# Basic CMOS Inverter Design using LTSPICE

## Hi! 👋 I'm Izzat
At the time of this project, I am 18 years old studying my degree of Electronics Engineering, and in order to improve my skills in analog and digital design, I'm building and simulating different critical components and circuits in the analog design field as personal projects.

## Overview
Designed and simulated a basic CMOS inverter using NMOS and PMOS transistors in LTspice. In short words, the summary of this project is that the absoute transistor size will control the gain, speed, and capacitance of the circit, while the relative transistor size between the PMOS and NMOS controls circuit behavior such as switching point, current ratios, and bias points.

In this project, I am simulating what happens to the gain, and switching voltage as the circuit goes through different NMOS & PMOS Width configurations.

The project explores:
- CMOS Operation
- MOSFET sizing (transistor sizing) using Width 
- Voltage transfer characteristics (VTC)
- Carrier Mobility Differences
- Switching threshold voltage
- Voltage gain
- How transistor sizing changes the circuit behaviour

## Tools Used
- LTspice
- NMOS & PMOS transistor models
- Basic analog IC design principles

## Circuit Specifications
Supply Voltage:
VDD = 5V

## Results

### Voltage Transfer Characteristic
(insert image)

Switching Voltage:
≈ 2.07V

Maximum Voltage Gain:
≈ -29.45 V/V

## Key Observations

- CMOS inverter provides rail-to-rail output swing.
- Gain is highest near switching threshold.
- PMOS/NMOS sizing affects switching point and gain.

## Future Improvements

- Add transistor sizing optimization
- Calculate noise margins
- Simulate using BSIM models
- Layout using Cadence Virtuoso
