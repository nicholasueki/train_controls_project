# Train Controls Project — Autonomous Model Train Control System

> **Note:** Full project documentation is being added.

An embedded control system for a model train that automates speed regulation, station stopping, and route logic using sensor feedback and a microcontroller.

---

## Objective

Design a closed-loop train control system that handles autonomous operation — accelerating, cruising, decelerating into stops, and responding to track sensors — without manual input. The focus was on reliable state machine design and precise motor control under real hardware constraints.

---

## What I Built

*(Full details coming — project documentation is being migrated to this repository.)*

Core components:
- **State machine firmware** managing operational modes (accelerate, cruise, brake, stop)
- **Track sensors** for position detection and station identification
- **PWM motor control** for smooth speed transitions
- **Closed-loop speed regulation** using feedback to maintain consistent velocity on varying grades

---

## Tech Stack

- **Microcontroller:** Arduino
- **Control:** PWM motor drive, sensor-triggered state transitions
- **Sensors:** IR / Hall effect for position detection
- **Language:** C/C++
