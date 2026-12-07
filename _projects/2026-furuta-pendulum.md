---
layout: project
title: Furuta Pendulum
description: Developed a novel sensing architecture equipped with a gimbal motor, a 3-axis magnetometer, and a magnetic encoder to measure pendulum arm angles while enabling infinite arm rotation without a slip ring
technologies:
  -SolidWorks, MATLAB, UART/SPI, brushless motor control (Moteus), magnetic encoders (MA600), 3-axis magnetometers
featured: true   # change to true to always show this project on your home page
image: /assets/images/furuta.png
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

Challenge: I wanted to find an approach that would allow drone propellers to spin indefinitely without using a slip ring. This is because slip rings develop inconsistencies over time, which leads to issues in measuring propeller angle. Therefore, I wanted to apply this to a similar system that has a downstream angle measurement, so I decided on a Furuta Pendulum.

My Role: I independently designed and constructed all of the mechanical and electrical aspects of this device, while teaching myself engineering dynamics.
Approach: In the design, there is a base with a ring magnet connected to the motor’s stator, and a MA600 sensing the angle on an off-axis configuration. Standoffs go from the base to the top of the magnet, with a TMAG 5273 on top that stays put as the pendulum arm and trunk rotates. It senses the angle of the pendulum arm by a press fit ring magnet on a shoulder bolt that goes through two bearing blocks.

Result: A novel design and sensing paradigm that measured trunk and pendulum angles with infinite rotation without a slip ring