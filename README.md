# Autonomous Model Train Control

Two model trains sharing one track layout without ever colliding. Each train runs at its own
fixed speed, and the controller tracks where both are using an ultrasonic sensor at every
junction, then sets the switches so their paths can never conflict. Built for a mechatronics
course on an STM32 Nucleo board in C.

![The full track layout running](media/train_layout.gif)

## The layout

- A track network with several loops and junctions rather than a single circle
- A powered switch at every junction
- An ultrasonic sensor at every junction that detects a train entering and leaving
- Everything wires back to one controller in the middle of the layout

![Overview of the layout](media/train_overview.gif)

## How it knows where the trains are

- Nothing on the trains reports position. The only sensors are at the junctions.
- The controller is told each train's starting position and heading
- Every time a train passes a junction, that event updates the stored state
- From the starting state plus every junction crossing since, the system knows which section
  each train is in and which way it is pointing

![A train running the loop](media/train_running.gif)

## The rule that prevents collisions

- Each junction holds one of three states: 0, 1 or 2
- If a train is heading out of a junction, no adjacent switch is allowed to point back toward
  that junction
- That single rule is what keeps two trains from being routed into the same section

![Switching between routes](media/train_switches.gif)

## Design choices

- **Fixed speeds.** Neither train speeds up or slows down. Constant speed keeps the timing
  predictable, so the routing logic only has to reason about position and heading.
- **Sensors at junctions, not on trains.** Junctions are the only places a route can change, so
  that is the only place the system needs to see.

## What was hard

- Many devices on one layout means many wires, and a single bad connection looks exactly like a
  logic bug until you find it
- Position is tracked from a known start plus every event since, so a missed sensor reading
  puts the model out of step with reality

## Tools

- STM32 Nucleo board programmed in C
- Ultrasonic sensors at each junction
- Powered track switches

## Files

- `media/` clips of the layout running
- `train_Project_Proposal.docx` the original project proposal
