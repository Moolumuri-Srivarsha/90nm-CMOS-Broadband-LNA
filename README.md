# 90nm CMOS Broadband Low-Noise Amplifier (LNA)
90nm CMOS Broadband Low Noise Amplifier Design and Simulation using Cadence Virtuoso

## Project Overview

This project focuses on the design and simulation of a **90nm CMOS Broadband Low-Noise Amplifier (LNA)** using Cadence Virtuoso 6.1.8.

A Low-Noise Amplifier is an important component in wireless communication receivers. It amplifies weak signals received by an antenna while introducing as little additional noise as possible.

The main objective of this project is to design an LNA circuit and analyse its performance through simulation.

## Objectives

- Design a Low-Noise Amplifier using 90nm CMOS technology.
- Understand the working of an LNA circuit.
- Create and configure a testbench for simulation.
- Perform transient and frequency-domain simulations.
- Analyse the output waveform and circuit performance.
- Study power consumption and delay.

## Tools and Technology

- **Design Tool:** Cadence Virtuoso 6.1.8
- **Technology:** 90nm CMOS (GPDK 90nm)
- **Circuit Components:** NMOS transistors and supporting circuit elements
- **Simulation:** Cadence Virtuoso simulation environment

## Circuit Design

The LNA circuit was designed using NMOS transistors in 90nm CMOS technology.

The circuit is intended to amplify weak input signals while maintaining low noise. The transistor-level schematic was created in Cadence Virtuoso.

### Circuit Schematic

![Circuit Schematic](circuit%20schematic.jpeg)

## Testbench Design

A testbench was created to verify the designed circuit.

It includes the input signal, DC power supply, ground connections and output load required for simulation.

### Circuit Testbench

![Circuit Testbench](circuit%20testbench.jpeg)

## Simulation and Results

The designed circuit was simulated using Cadence Virtuoso.

Transient simulation was performed to observe the output waveform and understand the circuit's response to the input signal.

### Transient Waveform

![Transient Waveform](Transient%20waveform.jpeg)

### Reported Simulation Parameters

| Parameter | Value |
|---|---|
| CMOS Technology | 90nm |
| Power Consumption | 4.69 nW |
| Delay | 56.76 ps |
| Design Tool | Cadence Virtuoso 6.1.8 |

## Applications

- Wireless communication receivers
- RF receiver front-end circuits
- Mobile communication systems
- Wireless sensing applications

## Advantages

- Amplifies weak input signals.
- Designed using CMOS technology.
- Suitable for RF receiver applications.
- Allows simulation-based performance analysis.

## Future Improvements

- Further optimise gain and bandwidth.
- Improve input and output impedance matching.
- Perform detailed noise figure analysis.
- Explore power and performance optimisation.

## Conclusion

The 90nm CMOS Broadband Low-Noise Amplifier was designed and simulated successfully using Cadence Virtuoso 6.1.8.

The project helped us understand transistor-level circuit design, testbench development and simulation-based performance analysis of an LNA.

## Project Report

For detailed information about the design and simulation, refer to the complete project report
