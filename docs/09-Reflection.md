---
title: Reflection
---

## Lessons Learned

1. **Choose the system architecture early and design it for debugging.** Our first plan daisy-chained the boards together. We switched to a hub-and-spoke layout once we realized that a single fault in a chain would take down every board after it and make problems hard to isolate. Because each node had its own link to the hub, we could test, unplug, and replace one board without affecting the others.

2. **Define shared interfaces before anyone starts designing.** Agreeing on one 8-pin ribbon cable pinout (UART, E-STOP, ALERT and ground) and one message format early on let five people design five boards in parallel. When every board used the same connector and microcontroller, integration became a matter of plugging boards in rather than redesigning them.

3. **Bring up and test each node on its own before integrating.** Every teammate verified their own board on the bench, with power, sensor readings and UART output, before connecting it to the hub. When the full system was assembled, most problems were already solved, and the remaining issues were easy to trace to a single board or cable.

4. **Build debugging features into the hardware.** Status LEDs, debug test headers and the hub's 16x2 LCD made it possible to see what each node was doing without a laptop attached. Showing live force, motor and slip status on the LCD saved us a lot of time during integration and made our demonstrations much clearer.

5. **Keep safety in hardware, not just software.** Running dedicated E-STOP and ALERT lines alongside the UART meant that urgent events never had to wait behind serial traffic or depend on firmware working correctly. We also learned that the motor's overload protection should live on the actuation node itself rather than relying on the hub.

6. **Simplify analog signal chains wherever possible.** Our original slip detection design used six op-amps for filtering and peak detection on three analog accelerometer axes. Moving to a digital accelerometer over I2C with a motion interrupt removed most of that circuitry and let us tune slip detection in firmware instead of by changing resistors and capacitors.

7. **Plan power and grounding for the whole system, not just each board.** Each of our nodes is self-powered, so a shared ground through the ribbon cable was essential for reliable UART and analog signals. We learned that power decisions affect every board, and a shared power rail is one of the first things we would change in a second version.

8. **Scope the project to what can be finished in one semester.** Our ideation produced 100 features, including capacitive tactile arrays, 6-axis force sensors and vacuum attachments. Ranking features against our highest-priority user needs helped us focus on force sensing, proximity, slip detection and a reliable feedback loop, which we could actually build, test and integrate on time.

9. **Keep documentation in step with the hardware.** As the design evolved, from load cell to FSR and from an analog to a digital accelerometer, our block diagram, flowcharts and website had to be updated to match. We learned that outdated diagrams cause confusion during reviews and integration, so documentation should be updated as soon as a design change is made.

10. **Consistent communication and clear roles keep a team on track.** Meeting twice a week, posting status updates in Discord, and rotating roles such as meeting leader, recorder and project monitor kept everyone aware of deadlines and of each other's progress. Raising problems early, and helping teammates who were stuck, prevented small delays from turning into missed milestones.

## Recommendations for Future Students

1. **Learn the basics of PCB design before the semester starts.** Practicing schematic capture and board layout in a tool like KiCad will make your first board design much faster and help you avoid common footprint and routing mistakes.

2. **Get comfortable with the PIC microcontroller toolchain early.** Spend time with MPLAB X and MPLAB Code Configurator, and try simple UART, ADC, PWM and I2C examples on a Curiosity Nano so firmware development does not hold up your project later.

3. **Practice using an oscilloscope and logic analyzer.** Knowing how to probe signals, trigger on serial data and read a waveform will save you hours when debugging communication and sensor problems on real hardware.

4. **Review op-amp circuits and basic analog signal conditioning.** Most sensors need amplification and filtering before the microcontroller can use them, so being comfortable with amplifiers, filters and voltage dividers will help you design reliable sensor front ends.

5. **Start early and order parts as soon as your design is stable.** PCB fabrication and component shipping take longer than expected, so leave time for a board revision and for integration testing before the final deadline.
