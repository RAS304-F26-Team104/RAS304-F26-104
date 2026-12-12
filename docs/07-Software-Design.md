---
title: Software Design
---

## Overview

The Smart Gripper's software runs on five Microchip PIC18F57Q43 Curiosity Nano boards, one per node. Each team member owns one board's hardware and firmware. Board 1, the hub, connects to every other board over its own 8-pin ribbon cable. Each cable carries a dedicated UART link plus hardwired E-STOP and ALERT lines.

| Board | Owner | Role | Software responsibility |
| --- | --- | --- | --- |
| 1 – Bus Master & UI (hub) | Sakiya Mason | Coordinates the system | Polls the four node UARTs, applies grip logic, collects ALERTs, drives the shared E-STOP line from the E-Stop button, reads the debug button, and shows system status on the 16x2 LCD and indicator LEDs (status plus one per node) |
| 2 – Grip Actuation | Emmanuel Garcia | Moves the jaws | Sets motor direction and PWM from hub commands and stops on hub command or current overload |
| 3 – Tactile Force | Jared Chapman | Measures grip force | Reads the FSR through its force-to-voltage conditioning stage and active low-pass filter, converts it to force, zeroes the reading on a tare button press, and raises ALERT when force passes the threshold |
| 4 – Object Proximity | Joseph Zimmerman | Detects the object | Reads the band-pass-filtered IR photodiode signal and reports when an object is nearby |
| 5 – Slip Detection | Aakash Kumar | Detects slip | Reads the digital 3-axis accelerometer over I2C, wakes on its motion interrupt, decides when a slip happens, raises ALERT, and shows normal/slip on its status LEDs; a button clears the slip alert |

### Updates for the Final Design

Since the proposal, we updated the software design to match the hardware we built:

- **Slip detection moved to a digital accelerometer.** Board 5 originally conditioned an analog accelerometer with op-amp high-pass filters and peak detectors on three ADC channels. It now reads a digital 3-axis accelerometer over I2C. The firmware reads acceleration registers instead of ADC channels, and the sensor's motion interrupt wakes the slip check instead of constant polling. A slip alert/clear button and normal/slip status LEDs were also added.
- **The hub has a user interface.** Board 1 drives a 16x2 character LCD and indicator LEDs (one status LED plus one per node). They show live force (`F`), motor state (`M`) and slip status (`Slip`), which helped us debug and demonstrate the integrated system. The hub also reads an E-Stop button, which drives the shared E-STOP line, and a debug push-button, and it has debug test headers for a scope or logic analyzer.
- **Force sensing has a tare function.** Board 3 zeroes its FSR reading when its tare button is pressed, and its status LED shows the node's state.
- **Every node is self-powered.** Each board has its own supply. The hub runs from a wall adapter through power protection and a 5 V regulator, and Board 5 has its own 5 V and 3.3 V regulators. Ground is shared through pin 8 of each ribbon cable.

## Decision-Making Process

We structured the software diagram as **one flowchart per board**, laid out side by side (Figure 1). We chose this layout for three reasons:

1. **It matches the hardware and the team.** Each node is a separate PCB with its own MCU and owner. A separate flowchart for each board let every teammate develop and test their firmware on its own bench setup before integration.
2. **Every node follows one common pattern.** Each node initializes, then loops through *read → decide → report → 10 ms delay*. With one structure across all boards, timing stays predictable, the code is easy to review, and any teammate can read another's flowchart.
3. **Decisions happen next to the signal they belong to.** Sensor nodes apply their own thresholds (force limit, slip threshold) before reporting, and the actuator node protects itself from overcurrent. The hub only polls the node UART links and routes data, matching the one-UART-per-node hardware. Urgent events use the hardwired ALERT and E-STOP lines, so they never wait behind serial traffic.

## How the Software Meets Product Requirements

| Requirement | How the software meets it |
|---|---|
| Sense grip force | Board 3 reads the conditioned FSR signal, converts it to force, and reports it to the hub; the tare button zeroes it |
| Detect object proximity | Board 4 reads and processes the filtered IR photodiode signal and reports it |
| Detect slip | Board 5 reads the accelerometer over I2C, uses its motion interrupt to catch sudden movement, and flags slip past a threshold |
| Control grip strength | Board 2 sets motor direction and PWM from hub commands; the hub adjusts grip based on force and slip data |
| Protect the motor and object | Board 2 stops on a current overload; Boards 3 and 5 raise ALERT on high force or slip; the E-Stop button makes the hub assert E-STOP to every node |
| Report status | Board 1 shows live system status on the LCD and per-node indicator LEDs; debug headers allow scope and logic analyzer access |

## Flowcharts

![Team 104 Software Design Flowchart](image/Team104SoftwareProposal.drawio.png){width=800px}
**Figure 1:** Complete software execution flow and polling loops for the Smart Gripper subsystem nodes.

## Block Diagram

![Team 104 Block Diagram](image/team104blockdiagram.png){width=800px}
**Figure 2:** Team 104 system block diagram showing each board, its owner, power, and the hub-and-spoke ribbon-cable connections.

## Version 2.0: Hardware Improvements

If we built a Version 2.0, the software would benefit most from the following hardware changes. Each one is based on the block diagram in Figure 2.

**1. Replace point-to-point UART with a shared bus.** The hub currently uses four UART peripherals and 16 pins (TX, RX, ESTOP and ALERT for each of its four connectors). That uses up its UARTs, so adding a sixth node would require a new hub board. Moving to a shared differential bus such as CAN or RS-485, using the spare ribbon pins 5–7, would let nodes be added without changing the hub. The cost is that the software would need node addressing and message arbitration.

**2. Add position feedback to the grip node.** The Board 2 flowchart checks "Position Reached?", but the block diagram shows no position sensor on the motor and lead screw: only PWM, DIR and current sense. An encoder or jaw limit switches would let the software close the loop on jaw position instead of estimating it from time and current. This would make grip control more repeatable and stop the jaws from driving into their end stops.

**3. Let the MCU control the IR emitter.** On Board 4, the IR photodiode pair feeds a fixed band-pass filter and a single analog line to the MCU, so the firmware can only read a level. If the MCU pulsed the IR emitter from a PWM pin, the software could sample with the emitter on and off and subtract the two. That would reject ambient light more reliably than the analog filter alone and allow tuning in code. Board 5 already showed this benefit: moving to a digital accelerometer let us tune slip detection in firmware instead of by changing resistors and capacitors.

**4. Sense force across the whole gripping surface.** Board 3 reads a single FSR through one analog channel. Our top user need, from the expert interview, was sensing force *across* the gripping surface. A small FSR array on both jaws, read through a multiplexer, would let the software detect uneven or off-center grips.

**5. Distribute power through the ribbon cable.** Every node is currently self-powered: the hub has its own wall supply, protection and 5 V regulator, and Board 5 repeats that with its own supply and 5 V and 3.3 V regulators. Routing a regulated supply rail from the hub on a spare ribbon pin (5–7) would remove the duplicate power circuits and let the system run from one adapter. It would also keep every node on the same ground reference for the UART and analog signals, and let the E-Stop cut power to the whole system.
