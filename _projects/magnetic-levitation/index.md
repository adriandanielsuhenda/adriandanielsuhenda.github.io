---
title: Magnetic Levitation Device
summary: Stabilized an open-loop unstable electromagnet system with Hall-effect feedback and a hand-tuned analog compensator.
context: UBC engineering project
date_range: Aug 2025 – Sep 2025
tags: [Control systems, Hall-effect sensing, Analog circuits, PCB soldering, Lathe and mill]
category: school
featured: true
order: 3
---
## Problem
- Suspend a ferromagnetic object against gravity with an electromagnet. The system is open-loop unstable: the attractive force grows as the air gap shrinks, so any disturbance makes the object fall or snap onto the coil
- Hold the object at a fixed position continuously, which requires closed-loop feedback fast enough to correct the gap before the object is lost

## Solution
- Closed the loop with a Hall-effect sensor measuring the object's position, feeding an analog compensator that drives the coil through a current-sensing driver stage
- Tuned the compensator gain with a potentiometer, adjustable from roughly 21× to 128× (LM324 op-amp stage, set by 100–600 kΩ over 4.7 kΩ), balancing response speed against oscillation
- Soldered and debugged a 40+ component analog control PCB, tracing oscillation and sensor inconsistency to their root causes with an oscilloscope and multimeter
- Machined 10+ chassis components to ±0.1 mm on a lathe and mill from engineering drawings, so the sensor, coil and object stayed aligned

## Results
- Achieved stable levitation of a metal object by tuning the feedback loop until the oscillations were resolved
- Gained hands-on experience with closed-loop control of a dynamically unstable plant, sensor noise and offset, and electromechanical troubleshooting
