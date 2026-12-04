🚦 3-Way Traffic Light Controller Using Finite State Machine (FSM)

#Project Overview

A fully hardware-based 3-Way Traffic Light Controller designed for T-junction intersections using TTL logic ICs and 555 timer circuits, without any microcontroller or embedded software.

The system automates traffic signal sequencing across three independent junctions using a Finite State Machine (FSM). It incorporates a real-time 7-segment countdown display, accurate terminal count detection, and a dedicated yellow-phase timer to ensure smooth and controlled signal transitions.

The complete circuit schematic and PCB layout are designed using KiCad EDA.

#Key Features

- Fully hardware-based traffic signal control without a microcontroller.
- FSM-based sequential control for three traffic junctions.
- 1 Hz clock generation using an ICM7555 timer in astable mode.
- BCD decade counting using the 74LS90 IC.
- 7-segment countdown display using 74LS47 decoder.
- Terminal count detection using 74LS04 and 74LS21 logic ICs.
- Dedicated yellow-phase timing using a monostable 555 timer.
- BC547 transistor-based triggering circuit.
- 5V regulated power supply.
- Decoupling capacitors for improved power supply stability.
- Custom schematic and PCB layout developed in KiCad.

#Hardware Components

Component| Function
ICM7555 Timer (2)| Clock generation and yellow-phase timing
74LS90| BCD decade counter
74LS47| BCD-to-7-segment decoder
D198K Display| Countdown visualization
74LS04| Hex inverter
74LS21| 4-input AND gate
BC547| NPN transistor switch
74LS574| D-type flip-flop based FSM
74LS08| AND gate logic
LEDs| Traffic signal indication
KiCad PCB| Hardware design and layout

#Working Principle

The system operates through the following stages:

1. Clock Generation: The ICM7555 timer generates an approximately 1 Hz clock signal in astable mode.

2. Countdown Generation: The clock drives the 74LS90 decade counter, producing a BCD counting sequence from 9 to 0.

3. Display Interface: The 74LS47 decodes the BCD output and drives the common-anode 7-segment display to indicate the remaining phase time.

4. Terminal Count Detection: The 74LS04 inverter and 74LS21 AND gate detect the terminal count condition (9).

5. Yellow Phase Timing: The detected signal triggers a BC547 transistor, which activates the monostable 555 timer to generate the yellow-phase pulse.

6. FSM-Based Signal Control: The 74LS574 flip-flops implement the sequential state machine responsible for controlling the traffic signal sequence across all three junctions.

7. Output Control: Logic gates and output buffer circuitry provide the appropriate Red, Yellow, and Green signals through external connectors.

#Design and Implementation

- EDA Tool: KiCad
- Schematic Design: Complete circuit schematic with component-level connections.
- PCB Design: Custom PCB layout with power and ground routing.
- Power Supply: Regulated 5V DC.
- Decoupling: 100nF capacitors placed near IC power pins.
- PCB Routing: 0.4mm signal tracks and 0.8mm power tracks.

#Experimental Results

The prototype was assembled on a PCB and tested under controlled laboratory conditions.

Parameter| Observed Result
Clock Frequency| Approximately 1.02 Hz
Counter Sequence| 9 to 0
Countdown Display| Successfully verified
Yellow Phase Pulse| Approximately 0.36 seconds
Terminal Count Detection| Correctly detected at count 9
FSM Operation| Sequential operation verified
Traffic Signal Control| Three junctions tested
Green Signal Exclusivity| Verified during testing

The controller successfully completed ten test cycles with correct signal sequencing and no simultaneous Green outputs across multiple junctions.

 Software and Tools

- KiCad EDA – Schematic capture and PCB design
- Digital Electronics – Combinational and sequential logic design
- TTL Logic ICs – Hardware implementation

#Project Structure

3-Way-Traffic-Light-Controller/
 Schematic/
TL2.kicad_sch

 PCB/
TL2.kicad_pcb

 Images/
 circuit_schematic.png
pcb_layout.png

Documentation/
 Project_Report.pdf

 README.md
 

#Future Scope

- Adaptive traffic signal timing using vehicle detection sensors.
- Pedestrian crossing control.
- IoT-based remote monitoring.
- Emergency vehicle priority management.
- Fault detection and automatic recovery.
- Expansion to intelligent multi-junction traffic management.

#learning outcomes

This project provided practical experience in:

- Digital logic circuit design.
- Finite State Machine implementation.
- BCD counters and decoder interfacing.
- 555 timer applications.
- Sequential and combinational circuit design.
- PCB schematic capture and layout using KiCad.
- Hardware integration, testing, and debugging.

#Author#

Harsh Bhausaheb Salunke

B.Tech – Electronics and Telecommunication Engineering

Government College of Engineering, Amravati
:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::

This project was developed as part of the Minor Project (ET1607) during the academic year 2025–2026.

⭐ If you find this project useful, consider giving this repository a star!
