# Autonomous Model Train

A control system that runs model trains around a track layout by themselves. It sets speed,
throws the track switches, and stops at stations from sensor feedback, with nobody at the
controls. Built for a mechatronics course.

![The full track layout running](media/train_layout.gif)

## The layout

- A track network with several loops and junctions rather than a single circle
- Powered switches at each junction, so a train can be routed onto a different path
- Sensors along the track report where a train is
- Everything wires back to a central controller in the middle of the layout

![Overview of the layout](media/train_overview.gif)

## What it does

- Runs the route with no manual input
- Speeds up and slows down smoothly instead of jumping between settings
- Throws switches to change a train's route
- Stops at stations, then continues

![A train running the loop](media/train_running.gif)

## How it works

- A state machine on the microcontroller manages the modes: accelerate, cruise, brake, stop
- Track sensors tell the controller when a train reaches a station or a known point
- Motor speed is set with PWM, which is what makes the transitions gradual
- Speed is corrected continuously from feedback rather than set once and hoped for

![Switching between routes](media/train_switches.gif)

## What was hard

- Many devices on one layout means many wires, and a single bad connection looks exactly like a
  logic bug until you find it
- The train is always moving, so a stop has to be commanded before the sensor that triggers it,
  not after

## Tools

- Arduino programmed in C and C++
- Track sensors for position
- Powered track switches
- PWM motor control

## Files

- `media/` clips of the layout running
- `train_Project_Proposal.docx` the original project proposal
