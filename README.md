# Smart_Parking_System
Automated parking lot management system with vehicle detection, barrier control, and reserved space management using digital logic gates and Verilog.
# Smart Parking Management System (Logic Gate Based)

[cite_start]This project features an automated parking lot management system designed to optimize operations through real-time vehicle detection and zone-based monitoring[cite: 11, 12]. [cite_start]Developed using **Verilog**, **Logisim**, and **Tinkercad**, it integrates digital logic to manage entry barriers, reserved spaces, and occupancy indicators[cite: 21, 45].

## 📑 Table of Contents
* [Introduction](#introduction)
* [System Features](#system-features)
* [Technical Specifications](#technical-specifications)
* [Logic Design](#logic-design)
* [Simulation & Testing](#simulation--testing)
* [Risk Management](#risk-management)

---

## 🚀 Introduction
[cite_start]The primary goal of this project is to develop a sensor-based solution for efficient parking lot management[cite: 24]. [cite_start]By utilizing digital logic gates and hardware description languages, the system provides a robust alternative to manual tracking, ensuring real-time data flow for both users and administrators[cite: 30, 43].

## ✨ System Features
* [cite_start]**Multi-Zone Management:** Four distinct parking areas (Zones A, B, C, D) managed independently[cite: 15, 36].
* [cite_start]**Real-Time Detection:** Switch-based vehicle detection for continuous occupancy monitoring[cite: 28, 30].
* [cite_start]**Reserved Space System:** Special priority management for reserved spots, indicated by yellow LEDs[cite: 16, 38].
* [cite_start]**Barrier Automation:** Automated control of entry and exit barriers based on vehicle presence[cite: 14, 34].
* [cite_start]**Visual Status Indicators:** Tri-color LED system (Red/Green/Yellow) for immediate status recognition[cite: 54, 71].

## 🛠 Technical Specifications
### [cite_start]Hardware Components (Simulated) [cite: 101, 102]
* [cite_start]**Logic Gates:** 74HC08 (AND), 74HC32 (OR), and 74HC04 (NOT) ICs[cite: 108, 109, 110, 111].
* [cite_start]**Inputs:** Slide switches simulating vehicle sensors and reservation toggles[cite: 103, 119, 120].
* [cite_start]**Indicators:** Red, Green, and Yellow LEDs for status signaling[cite: 104, 105, 106, 107].
* [cite_start]**Power:** Dual 3V AA battery configuration[cite: 112].

### Software Tools
* [cite_start]**Verilog:** Used for hardware description and system logic authoring[cite: 42, 43].
* [cite_start]**Logisim:** Employed for digital circuit design and logic verification[cite: 48, 50].
* [cite_start]**Tinkercad:** Utilized for electronic circuit prototyping and breadboard simulation[cite: 46, 47].

## 🧠 Logic Design
[cite_start]The system architecture relies on fundamental Boolean logic to process sensor inputs[cite: 52, 64]:
* [cite_start]**Occupancy Logic:** Uses `OR` gates to detect vehicle entry and `NOT` gates to verify vacant spots[cite: 92, 94].
* [cite_start]**Verification Logic:** `AND` gates confirm reserved status and ensure status LEDs (Yellow/Green) never conflict[cite: 40, 93].
* [cite_start]**Indicator Logic:** Each space features a dedicated logic block with OR, AND, and NOT gates to drive the corresponding status LED[cite: 66, 68, 97].

## [cite_start]🧪 Simulation & Testing [cite: 133, 134]
The project underwent a three-phase validation process:
1. [cite_start]**Vehicle Detection:** Verified that switches correctly trigger Red (Occupied) and Green (Vacant) LEDs in each zone[cite: 135, 139, 140].
2. [cite_start]**Logic Validation:** Confirmed that logic gate ICs process input signals accurately for occupancy and vacancy conditions[cite: 141, 146, 148].
3. [cite_start]**Reservation Priority:** Ensured that toggling the reserved switch activates the Yellow LED and prevents the Green LED from lighting up simultaneously[cite: 149, 153, 154].

## [cite_start]🛡 Risk Management [cite: 156]
* [cite_start]**Technical Risks:** Mitigated through redundant systems and backup power strategy to prevent system failure[cite: 157, 160].
* [cite_start]**Operational Risks:** Addressed via clear signage and instructional aids to prevent user error and manage overcrowding[cite: 166, 169, 173].
* [cite_start]**Environmental Risks:** System design considers weather-resistant materials for outdoor durability[cite: 184, 187].
* [cite_start]**Security Risks:** Implementation of surveillance and tamper-proof enclosures to prevent vandalism[cite: 175, 178, 179].
