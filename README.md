# MedDrive — High-Performance PMSM/BLDC Motor Driver

![Build Status](https://img.shields.io/badge/Hardware-v1.0-blue.svg)
![License](https://img.shields.io/badge/License-All_Rights_Reserved-red.svg)
![Application](https://img.shields.io/badge/Control-FOC_--_Field_Oriented_Control-green.svg)

**MedDrive** is a custom-designed, compact, and efficient power electronics driver board engineered for Permanent Magnet Synchronous Motors (PMSM) and Brushless DC (BLDC) motors. Designed specifically to support advanced **Field Oriented Control (FOC)** algorithms, this hardware offers precise current sensing, low-latency gate driving, and high power efficiency.

---

## 📸 Hardware Overview

> *(Upload high-resolution 3D renders or clear photos of your assembled PCB into an `images/` folder and update the paths below)*

<p align="center">
  <img src="Images/PCB_Top.png" alt="MedDrive Top View" width="45%">
  <img src="Images/PCB_Bottom.png" alt="MedDrive Bottom View" width="45%">
</p>

---

## 🚀 Key Features & Specifications

* **Topology:** 3-Phase Inverter Bridge using low $R_{DS(on)}$ N-Channel MOSFETs.
* **Control Method:** Optimised for Field Oriented Control (FOC) & Trapezoidal Control.
* **Operating Voltage:** $12\text{V}$ – $48\text{V}$ DC input capability.
* **Current Handling:** Up to $15\text{A}$ Continuous ($30\text{A}$ Peak with heatsink).
* **Gate Driver:** High-speed 3-phase gate driver with integrated bootstrap diodes and dead-time management.
* **Current Sensing:** Low-side inline shunt resistors with high-bandwidth Operational Amplifiers for precise phase current measurement.
* **Position Feedback Support:** Interfaces for Quadrature Encoders, Hall Effect Sensors, and Sensorless back-EMF networks.
* **Protection Mechanisms:**
  * Over-Current Protection (OCP)
  * Under-Voltage Lockout (UVLO)
  * Thermal Dissipation Copper Pouring Strategy

---
## 📩 Contact & Author

* **Author:** Mohamed Khemila
* **Specialization:** Electronics, Automation & Embedded Systems
* **Email:** [mohammed.khemila@gmail.com](mailto:mohammed.khemila@gmail.com)

---

## 📐 System Architecture

[ DC Power Input ] ---> [ Bulk Capacitors ] ---> [ 3-Phase Inverter Bridge ] ---> [ PMSM Motor ]
                                                         |
[ MCU / Controller ] <--- [ Current Shunts & OpAmps ] <---+
         |
         +-------------> [ Gate Drivers ] -------------> [ MOSFET Gates ]
		 
		 
