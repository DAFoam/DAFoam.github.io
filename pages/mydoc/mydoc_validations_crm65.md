---
title: CRM65 wing
keywords: validations, crm65
summary: 
sidebar: mydoc_sidebar
permalink: validations-crm65-wing.html
folder: mydoc
---

This validation case compares DAFoam simulations of the 8.9% scale CRM65 semispan wing (a 65% scale version of the NASA Common Research Model wing, 60 in semispan, 16.67 in mean aerodynamic chord) with clean-wing measurements from the Wichita State University (WSU) 7 by 10 ft wind tunnel (Lee et al., 2018; Broeren et al., 2017). The flow conditions are a Reynolds number of 1.6 million based on the mean aerodynamic chord and a Mach number of 0.18. Angles of attack are the wall-corrected values used in the experiment, from -5 to 16 degrees.

All simulations used the DARhoSimpleFoam solver with the Spalart Allmaras turbulence model. Four meshes were generated from the same wing geometry and settings, changing only the number of surface cells and boundary layers. The first cell height is 9.385e-6 m on every mesh, sized for y+ = 1. On each mesh, the angles of attack were run in increasing order, with each case started from the solution of the previous angle. Lift and drag coefficients use the experiment's reference area (865.3 in<sup>2</sup>) and mean aerodynamic chord.

| Mesh | Cells | Surface cells | Boundary layers | Mean y+ (6.35 deg) | Max y+ (6.35 deg) |
|---|---|---|---|---|---|
| Coarse | 456,000 | 6,325 | 80 | 0.83 | 2.80 |
| Medium | 927,360 | 8,945 | 112 | 0.83 | 2.90 |
| Fine | 1,702,296 | 11,833 | 148 | 0.83 | 2.99 |
| Finest | 2,423,484 | 14,143 | 177 | 0.82 | 3.00 |

Across all cases shown in the figures, the mean y+ is between 0.68 and 0.84 and the maximum y+ is below 3.8.

Figure 1 compares the lift coefficient with the experimental data (Lee et al., 2018). From -5 to 10.47 degrees, the lift coefficients on the fine and finest meshes differ by less than 0.25% (less than 0.0002 near zero lift), and all four meshes follow the experimental lift curve. On the three finer meshes, the highest lift coefficient is 1.00 to 1.02 at 13.5 to 14 degrees, compared with a measured maximum of 1.01 at 13.4 degrees. The coarse mesh stalls early, at 12 degrees. Beyond stall, the results are mesh dependent.

<img src="{{ site.url }}{{ site.baseurl }}/images/validations/crm65_cl_alpha.png" width="700" />

Fig. 1. Lift coefficient versus angle of attack for simulations of various mesh cell numbers.

Figure 2 compares the drag polar with WSU data from Broeren et al. (2017), which extends beyond stall. From -5 to 10.47 degrees, the drag coefficients on the fine and finest meshes differ by 0.15% to 0.48%. Near zero lift, the simulations predict slightly more drag than the experiment (0.0105 on the finest mesh versus 0.0082 measured). The difference is 0.0019 to 0.0026 for lift coefficients between -0.1 and 0.25, is within 0.001 between 0.4 and 0.55, and reverses at higher lift, where the simulations predict 0.0014 to 0.0031 less drag between 0.6 and 0.75. The simulations assume a fully turbulent boundary layer. Broeren et al. (2017) report that adding boundary-layer trips to this wing increased the drag near zero lift, which indicates regions of laminar flow, with lower skin friction, on the clean wing.

<img src="{{ site.url }}{{ site.baseurl }}/images/validations/crm65_drag_polar.png" width="700" />

Fig. 2. Drag polar for simulations of various mesh cell numbers.

Figure 3 compares the pressure distributions at 60% semispan with the experimental data (Lee et al., 2018) at 6.35 and 10.47 degrees (6 and 10 degrees before wall correction). The four meshes give nearly identical pressure distributions, which closely follow the measurements on both surfaces. At 10.47 degrees, the leading-edge pressure tap reads -7.8, while the simulated suction peak is about -5.8.

<img src="{{ site.url }}{{ site.baseurl }}/images/validations/crm65_cp_eta060.png" width="700" />

Fig. 3. The pressure distributions at 60% semispan for simulations of various mesh cell numbers.

The experimental data were digitized from the published figures.

References 

Lee, S., A. Broeren, B.S. Woodard, C.W. Lum, T.G. Smith, "Comparison of Iced Aerodynamic Measurements on a Swept Wing from Two Wind Tunnels," AIAA Paper 2018-3493, 2018.

Broeren, A.P., B.S. Woodard, J.M. Diebold, F. Moens, "Low-Reynolds Number Aerodynamics of an 8.9 Percent Scale Semispan Swept Wing for Assessment of Icing Effects," NASA/TM-2017-219533, AIAA Paper 2017-4372, 2017.

{% include links.html %}