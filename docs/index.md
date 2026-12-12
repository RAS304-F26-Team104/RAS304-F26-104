---
title: Home
tags:
- tag1
- tag2
---
<div style="text-align:center; line-height:1.3; margin-bottom:1.5em;">
  <div style="font-size:2em; font-weight:400;">End-Effector - Force Sensing Gripper</div>
  <div style="font-size:1.2em; margin-top:0.3em;">Team 104 · Submission: December 11, 2026</div>
  <div style="margin-top:0.3em;">Arizona State University · RAS 304 · Professor Thangavelu</div>
</div>

## Final Project

![Team 104 Smart Gripper final hardware: three custom node PCBs with PIC18F57Q43 Curiosity Nano boards, an LCD status display, an FSR force sensor, and an accelerometer, wired together on the bench](image/final-project.jpg){ width="700" style="display:block; margin:0 auto;" }
<center><i>Final assembled Smart Gripper system: custom Team 104 node PCBs communicating over UART, with the FSR force sensor connected and the LCD showing live force and slip status.</i></center>

## Team Introduction

Our team is building a robotic gripper that will be able to sense how much force is being exerted on the object being picked up. Our system is divided into 4 nodes, a grip actuation node, a force sensing node, an object proximity node utilizing an IR photodiode, and a 3-axis accelerometer node for slip detection. Each node is built on one PCB and will send accumulated data to the bus node. The goal of our project is to utilize force data, object proximity, and slip detection to build a smart gripper that is capable of handling tasks and performing corrections automatically as well as gripping non-fragile and fragile objects.

### Project Summary
The Smart Gripper we are constructing is an end-effector that uses a five-node architecture. 
A central Master bus node (powered by a PIC18F57Q43) coordinates telemetry from four dedicated peripheral subsystems: grip actuation, tactile force sensing, infrared proximity detection, and a digital 3-axis accelerometer for real-time slip detection. 
By continuously polling sensor data and evaluating logic states across the UART network, the master controller dynamically adjusts motor actuation. 
This closed-loop feedback allows the system to autonomously adjust its grip strength, ensuring it can safely secure delicate items without crushing them and automatically recover if payload slippage is detected.

## Team Organization

Over the semester our team carried this project from concept through custom PCB design, firmware, and integration. Our charter and mission statement below were updated to reflect the final design we delivered. The full team organization, communication plan, and roles are on the [Team Organization](02-Team-Organization.md) page.

!!! abstract "Team Charter"

    Team 104 came together around a shared passion for robotics and custom electronics. We set out to build a working robotic gripper from start to finish, and in doing so learned to integrate hardware, mechanical design, and software into one complete embedded system. Each of us designed our own custom PCB node, and together we brought those nodes up on a shared UART bus. We prioritized a modular, serviceable design so individual nodes and worn components can be swapped without tearing down the whole gripper. The finished product showcases practical, end-to-end product development skills to future employers and collaborators.

!!! success "Product Mission Statement"

    **To build a smart robotic gripper that senses force, proximity, and slip, and uses that feedback to automatically adjust its grip, so it can safely handle both fragile and non-fragile objects.**

    Our final design pairs a master bus node with dedicated sensing and actuation nodes, closing the feedback loop in firmware. We focused on reliable movement and a robust feedback loop over overly complex physical features, and the modular node architecture let us test, troubleshoot, and improve each subsystem on its own.


## Team Members Datasheet links

| **Team Member**        |**Ind Datasheet Links** |
| ---------------------- | -----------------------|
| Jared Chapman          | [Jared Chapman's Github](https://jmchapman06.github.io/1238518829_RAS304_F26/) |
| Emmanuel Garcia        | [Emmanuel Garcia's Github](https://emmanuelgarcia2006.github.io/engarci7_RAS304_F26/) |
| Aakash Kumar           | [Aakash Kumar's GitHub](https://iicaros.github.io/akuma501_RAS304_F26/) |
| Sakiya Mason           | [Sakiya Mason's GitHub](https://samaso12.github.io/samaso12_RAS304_F26/) |
| Joseph Zimmerman       | [Joseph Zimmerman's Github](https://thespiff.github.io/jmzimme7_RAS304_F26/) |
