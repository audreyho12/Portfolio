---
layout: project
title: Statics and Mechanics of Materials - Bridge Problem
description: Design a suitable truss with given conditions
technologies:
featured: false   # change to true to always show this project on your home page
image: /assets/images/statics/cover-photo.png
imagealt: image of truss design
---

**Given Information:**
The Ithaca community is planning to construct a lightweight pedestrian bridge across a narrow gorge. The bridge must support pedestrians safely while minimizing the amount of material used in its construction. You have been hired to develop a suitable truss design.

You are responsible for:
1. Proposing a suitable truss configuration.
2. Selecting appropriate material, cross-sectional geometry and dimensions of each member.
3. Verifying that the structure meets the required factor of safety.
4. Minimizing the total weight of the structure while satisfying all design requirements.

There is no single correct truss design. Your objective is to develop and justify an efficient
engineering solution.

**Design Requirements:**

| Parameter | Column 2 |
| -------- | -------- |
| Parameter   | 12m     |
| Truss height    | 2.0–3.0 m     |
| Bridge width    | 2.0 m     |
| Maximum vertical load    | 30 kN     |
| Minimum factor of safety   | 2.0     |
| Minimum factor of safety    | 25 mm (**see below)     |
| Support conditions    | Pin and roller     |
| Structural configuration    | Planar, pin-jointed truss     |

• The bridge must support a uniformly distributed pedestrian load equivalent to a 30 kN total vertical load.
• The loading must be transferred symmetrically to the two longitudinal trusses.
• Include the self-weight of the truss members in your final design verification

In addition your design must be:
• Rigid.
• Constructed from straight members connected by idealized pin joints.
• Symmetrical about the centerline of the bridge.
** For the truss deflection analysis, can use unit-load method (or virtual work method)


![Calculations page 1](/assets/images/statics/statics-calcs1.png)

![Calculations page 2](/assets/images/statics/statics-calcs2.png)

![Calculations page 3](/assets/images/statics/statics-calcs3.png)

**Discussion**
A symmetric, 4-panel Pratt truss ($12.0\text{ m}$ span, $2.0\text{ m}$ height) was selected to provide a rigid, statically determinate structure ($m + r = 2j = 16$) that efficiently transfers the $30\text{ kN}$ pedestrian load across the gorge. By orienting the interior diagonals downward toward the center, the Pratt configuration places the longer diagonal members ($FC, CH$) in tension while restricting compression to the shorter top chord and end posts. 

Iteration 1 (W530 × 66, ASTM-A992 Grade 50 Steel):
The initial design used the lightest wide-flange I-beam from the reference table ($A = 8.39 \times 10^{-3}\text{ m}^2$, $66.0\text{ kg/m}$). While it easily satisfied the strength and stiffness criteria—achieving a minimum yield factor of safety of $\eta = 89.5$ and a midspan deflection of $\delta = 0.45\text{ mm}$—the structure was heavily over-designed. Its self-weight ($24.88\text{ kN}$ per truss) exceeded the $15\text{ kN}$ pedestrian live load, resulting in an excessive total structural mass of $5,072\text{ kg}$ for both trusses, and a very high factor of safety.

Iteration 2 (L64 × 51 × 6.4 Angle, ASTM-A36 Steel): Switching from a bending-optimized I-beam to a compact unequal-leg angle ($A = 6.84 \times 10^{-4}\text{ m}^2$, $5.40\text{ kg/m}$) dramatically improved structural efficiency. This change reduced the total truss mass by 91.8%—from $5,072\text{ kg}$ down to $415\text{ kg}$—and lowered the self-weight per truss to just $2.04\text{ kN}$. Under combined live and dead loads, the maximum axial stress occurred in the top chord ($FG, GH$) at $18.97\text{ MPa}$, yielding a governing factor of safety of $\eta = 13.1$ (well above the $2.0$ minimum). Using the unit-load method, the midspan vertical deflection increased to $2.23\text{ mm}$, remaining more than an order of magnitude below the $25\text{ mm}$ allowable limit.   