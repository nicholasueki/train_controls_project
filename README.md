# Autonomous Model Train

A control system that runs a model train around a track by itself. It accelerates, holds a
steady speed, and brakes into each station using sensor feedback, with nobody at the controls.
Built for a mechatronics course.

## What it does

- Runs the route with no manual input
- Speeds up and slows down smoothly instead of jumping between settings
- Knows where it is on the track from sensors, and stops at stations
- Holds a steady speed on uphill and downhill sections

## How it works

- A state machine on the microcontroller manages the modes: accelerate, cruise, brake, stop
- Track sensors tell the train when it has reached a station or a known point
- Motor speed is set with PWM, which is what makes the transitions gradual
- Speed is corrected continuously from feedback rather than set once and hoped for

## Tools

- Arduino programmed in C and C++
- Track sensors for position
- PWM motor control

## Files

- `train_Project_Proposal.docx` the original project proposal
