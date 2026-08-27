# **Bhargav2026A4PS1168H_Avionics_SEDS_INDUCTION — README**

# Task 1: Finding the Sea Floor

Goal: read the depth sensor data, clean it, and show it as an animated graph.

Files: Bhargav2026A4PS1168H_Avionics_TASK-1.py, Depth Data.csv, Bhargav2026A4PS1168H_Avionics_TASK-1.png

Approach

The raw data was not complete, one row had a invalid value, and a couple of readings spiked wildly for a split second before jumping right back to normal. I filled the broken value using the surrounding readings, and fixed the spikes by detecting points that jumped away and immediately back (a pattern real depth changes don't show, only sensor glitches do). After cleaning, I smoothed the remaining spikes with a filter that follows the natural curve of the data rather than flattening it, giving a clean, smooth line. I then animated the graph to build itself one second at a time, matching the sensor's real sampling rate, with labeled axes and depth.

# Task 2: Keeping Watch Over Odysseus

Goal: build a Tinkercad circuit and Arduino state machine (Open Sea, Anchor Dropped, Storm, Charybdis, Wrecked) reacting to a distance sensor, light sensor, and push button.

Files: Bhargav2026A4PS1168H_Avionics_TASK-2.ino, Bhargav2026A4PS1168H_Avionics_TASK-2.png

Approach

I built the circuit in Tinkercad (Arduino, ultrasonic sensor, light sensor, LCD, push button, LED, buzzer) and wrote the code to match the task's state rules of storm/Charybdis timers, anchor dropped, and a permanent wrecked state. I was mostly stuck on the wiring part of the circuit than the code with misplaced resistors, wires landing on the wrong side of the breadboard's center gap, and an LCD that stayed blank despite correct code. I debugged each part individually with simple test output until every sensor and component worked as expected.

Thresholds: storm below half light range, Charybdis under 100cm, wreck after 5 continuous seconds in danger without anchoring.

# How to run

Task 1: run the Python script (pandas, numpy, matplotlib, scipy).

Task 2: open the Arduino code in Tinkercad with the circuit wired as described, and start the simulation.
