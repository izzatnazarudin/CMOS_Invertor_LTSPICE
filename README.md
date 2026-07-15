# Basic CMOS Inverter Design using LTSPICE

## Hi! 👋 I'm Izzat
At the time of this project, I am 18 years old studying my degree of Electronics Engineering, and in order to improve my skills in analog and digital design, I'm building and simulating different critical components and circuits in the analog design field as personal projects.

## Overview
Designed and simulated a basic CMOS inverter using NMOS and PMOS transistors in LTspice. In short words, the summary of this project is that the absoute transistor size will control the gain, speed, and capacitance of the circit, while the relative transistor size between the PMOS and NMOS controls circuit behavior such as switching point, current ratios, and bias points.

In this project, I am simulating what happens to the gain, and switching voltage as the circuit goes through different NMOS & PMOS Width configurations.

<img width="958" height="931" alt="image" src="https://github.com/user-attachments/assets/63b704df-8f9c-4cdb-92a1-e5e502f0c582" />


## Objectives

- Design a CMOS inverter
- Understand NMOS and PMOS operation
- Perform DC sweep analysis
- Measure switching voltage
- Calculate voltage gain
- Investigate the effect of transistor sizing

## Tools Used
- LTspice
- NMOS & PMOS transistor models
- Basic analog IC design principles

## Theory
### MOSFET
A Metal-Oxide-Semiconductor Field-Effect Transistor (MOSFET) is a semiconductor device that acts as a voltage-controlled switch or voltage-controlled current source, depending on how it is operated. It is the fundamental building block of modern integrated circuits (ICs), including digital processors, memories, operational amplifiers, and analog circuits.

A MOSFET has four terminals:

Gate (G) – Controls the transistor by means of an electric field.
Drain (D) – Terminal through which current enters or leaves the transistor.
Source (S) – Terminal through which current enters or leaves the transistor.
Body (B) – Also known as the substrate; in CMOS ICs, the body is typically connected to ground for NMOS devices and to the positive supply voltage for PMOS devices.

There are two complementary types of MOSFETs used in CMOS technology: NMOS and PMOS. Their complementary operation allows CMOS circuits to achieve low static power consumption while providing fast switching characteristics.

### NMOS (N-channel MOSFET)
The N-Channel Metal-Oxide-Semiconductor (NMOS) transistor consists of a p-type substrate with two heavily doped n-type regions that form the source and drain terminals.

Under normal conditions, there is no conductive path between the source and drain. When a positive gate-to-source voltage (VGS) greater than the threshold voltage (VTH) is applied, an electric field is generated beneath the gate oxide. This field attracts electrons toward the surface of the substrate, creating an inversion layer, also known as the conductive channel, between the source and drain.

Once this channel is formed, electrons flow from the source to the drain (equivalently, conventional current flows from the drain to the source) when a drain-to-source voltage (VDS) is applied. As VGSincreases, the channel becomes stronger, allowing more current to flow. Consequently, the NMOS transistor behaves as a stronger pull-down device and is responsible for connecting the output to ground in a CMOS inverter.

### PMOS (P-Channel MOSFET)

The P-Channel Metal-Oxide-Semiconductor (PMOS) transistor is constructed in the opposite manner. It consists of an n-type substrate (or n-well in CMOS technology) with two heavily doped p-type regions forming the source and drain.

Unlike an NMOS transistor, a PMOS device turns on when the gate voltage is lower than the source voltage by more than the threshold voltage. Applying a sufficiently negative gate-to-source voltage creates a conductive channel of holes between the source and drain.

When the PMOS is conducting, holes flow from the source to the drain (equivalently, conventional current flows from the source to the drain), allowing the transistor to pull the output toward the positive supply voltage (VDD).

Since hole mobility is approximately two to three times lower than electron mobility, PMOS transistors conduct less current than equally sized NMOS transistors. To compensate for this difference, PMOS devices are typically designed with a wider channel width, allowing them to achieve a current drive comparable to that of the NMOS transistor. This improves the symmetry of the CMOS inverter's switching characteristics.

### CMOS Inverter Operation
A CMOS inverter combines one NMOS transistor and one PMOS transistor with their gates connected together to form the input and their drains connected together to form the output.

The operation can be summarized as follows:
Input Voltage = 0, NMOS = OFF, PMOS = ON, Output = VDD 
Input Voltage = VDD, NMOS = ON, PMOS = OFF, Output = 0

During the transition between logic low and logic high, both transistors conduct simultaneously for a short period. This region produces the steep transition observed in the Voltage Transfer Characteristic (VTC) and is where the inverter exhibits high voltage gain, allowing it to function as a simple analog amplifier in addition to its primary role as a digital logic gate.

## Design Specifications
Supply Voltage: VDD = 5V
NMOS W/L: 20um / 1um
PMOS W/L: 20 um / 1um 
Input Sweep (VIN): 0-5V

<img width="820" height="376" alt="image" src="https://github.com/user-attachments/assets/f4cb1ed7-d7d0-4a26-b1b5-4467120a0ba8" />

## Baseline VTC
<img width="822" height="379" alt="image" src="https://github.com/user-attachments/assets/47c62896-16d0-4d35-8835-4a96b4d1fa46" />
Switching voltage, VM = 2.92~2.93 V
Voltage Gain, Av = -12.37

Ideally, for an inverter with VDD of 5V and matched transistor strengths, the VM should be approximately 2.5 V, however here I obtained ~2.93V. This implies the PMOS is effectively stronger than the NMOS in this simulation, the NMOS requires higher VG to overcome the PMOS pull-up current.

To improve inverter given these values, there are some ideas:
- reduce PMOS width
- increase NMOS width
- change transistor model as mobility values or threshold voltages of this transistor may not be as expected

## Results

## Key Observations

- CMOS inverter provides rail-to-rail output swing.
- Gain is highest near switching threshold.
- PMOS/NMOS sizing affects switching point and gain.

## Future Improvements

- Add transistor sizing optimization
- Calculate noise margins
- Simulate using BSIM models
- Layout using Cadence Virtuoso
