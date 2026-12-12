---
title: Team Block Diagram
---

## Design Decisions

**Hub-and-spoke topology.** Board 1 is the only board that talks to every other board. This keeps the system's decision-making in one place, lets each teammate develop and test a node independently, and means a fault in one node cannot corrupt the others.

**One function per board.** The nodes are split by job: Board 2 actuates the grip, and Boards 3, 4 and 5 sense force, proximity and slip. Because all boards use the same MCU and the same 8-pin connector, any node can be swapped or debugged without changing the hub's hardware.

**Dedicated UART per node instead of a shared bus.** The hub has four UART peripherals, so one per connector. This avoids addressing, arbitration and collision handling, and each node only needs one simple serial port.

**Hardwired safety lines.** Each ribbon cable carries a discrete E-STOP (hub to node) and ALERT (node to hub) line next to the UART. Safety and urgent events therefore do not depend on software or serial traffic. Board 2 also has its own current sense and overload detect stage on the motor, so motor protection does not depend on the hub. The hub's E-Stop button drives the shared E-STOP line to every node.

**Signal conditioning at the edge.** Each sensing node conditions its own signal, so only digital data crosses the cable. Each front end matches its sensor:

- FSR (Board 3): a signal conditioning stage converts force to a voltage, then an active low-pass filter smooths the small, slow signal. A tare button zeroes the reading.
- IR proximity (Board 4): photodiode pair with an op-amp band-pass filter to reject ambient light.
- Accelerometer (Board 5): a digital 3-axis accelerometer read over I2C, with a motion interrupt so the MCU reacts to sudden movement without constant polling.

**Self-powered nodes.** Every board has its own supply. The hub takes an off-board DC wall adapter through power input protection and a 5 V regulator that feeds its Nano, LCD and LEDs. Board 5 has its own DC input with protection and 5 V and 3.3 V regulators, the 3.3 V rail powering the accelerometer. Ground is shared through pin 8 of each ribbon cable.

**Hub user interface and debugging.** Board 1 shows system status on a 16x2 character LCD and indicator LEDs (one status LED plus one per node), and has an E-Stop button, a debug push-button and debug test headers for scope and logic analyzer access. Board 5 adds a slip alert/clear button, normal/slip status LEDs and its own debug header.

**Our Cabling.** The 8-pin ribbon carries UART (pins 1-2), E-STOP (3), ALERT (4) and ground (8), with pins 5-7 spare for future needs such as a power rail or sync line.

## Images

![Team 104 Block Diagram](image/team104blockdiagram.png)  


A full-resolution copy of the block diagram is available [*here*](image/team104blockdiagram.png).
<br><br>
