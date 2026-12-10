---
layout: project
title: "ENGRD 2020: Lightweight Pedestrian Gorge Bridge"
description: "Structural truss design involving static equilibrium, buckling, and virtual-work deflection analysis for a 12.0 m-spanning pedestrian bridge in Ithaca."
image: <img width="558" height="356" alt="Screenshot 2026-12-09 at 7 43 37 PM" src="https://github.com/user-attachments/assets/e807fca4-868f-4a28-9a93-5b07823f9456" />


---

**Portfolio Assignment - Rohan Tonmoy**
The Ithaca community is planning to construct a lightweight pedestrian bridge across a
narrow gorge. The bridge must support pedestrians safely while minimizing the amount of
material used in its construction.

The following design requirements must be met for the bridge-truss design:

Bridge span: 12 m
Truss height: 2.0–3.0 m
Bridge width: 2.0 m
Maximum vertical load: 30 kN
Minimum factor of safety: 2.0
Maximum allowable vertical deflection: 25 mm 
Support conditions: Pin and roller
Structural configuration: Planar, pin-jointed truss


An initial sketch of my bridge-truss design is shown below. My design includes two identical trusses spanning both sides of the 12.0 m long bridge.

<img width="443" height="278" alt="BeamDeflectionActivity" src="https://github.com/user-attachments/assets/3efbd07d-6e80-4dec-b138-f6dbc6c93487" />

Looking more specifically at one of the trusses, here is my proposed geometry and dimensioned engineering drawing.

<img width="1184" height="521" alt="image" src="https://github.com/user-attachments/assets/c8cebd78-2358-42cf-aed5-be8d9c4276d1" />


Within this design, the left-most support is a pin-support and the right-most support is a roller support.

Looking more in-depth at the reactions and loads applied to the truss, here is a free-body diagram of the truss:

<img width="1809" height="783" alt="image" src="https://github.com/user-attachments/assets/3d53c808-06d4-4c78-9055-38b73ca0b48e" />

Below, calculations are shown to find the dimensions/angles of the members within the truss, as well as the load distribution.

<img width="1324" height="632" alt="image" src="https://github.com/user-attachments/assets/4b8c1e19-3c98-486f-8b7f-2e328f74b251" />
<img width="1898" height="1534" alt="image" src="https://github.com/user-attachments/assets/374a9b54-3d42-4482-830d-6dcce85f5381" />

In order to gauge the magnitudes of these forces/loads, here is an analysis of the support reactions:

<img width="1188" height="440" alt="image" src="https://github.com/user-attachments/assets/4384dbd9-9992-4849-ae12-88edc0bc350c" />

With these support reaction magnitudes, the magnitudes of the forces within each member of the truss can be determined. For instance, a free-body diagram and member force analysis at joint A of the truss can be seen below:

<img width="1155" height="691" alt="image" src="https://github.com/user-attachments/assets/456f043f-8dc9-427d-8ca2-2ac2b0b84655" />
<img width="1896" height="1084" alt="image" src="https://github.com/user-attachments/assets/bc58778c-94ee-4400-93fd-da63fbb8cb75" />

In the above calculations, the member force calculations for the following joints after joint A were calculated using the JHU Truss Simulator Automation tool (ei.jhu.edu/truss-simulator) which solves net force equations in the x and y directions simultaneously for all 9 pins through an 18x18 matrix, using the same fundamental method shown for joint A.

As for the material properties and geometry in this design, a square hollow structural section (HSS) was utilized. More properties can be seen below:
<img width="1689" height="1273" alt="image" src="https://github.com/user-attachments/assets/589ff533-bf33-4a62-9a62-b1b43071ba71" />

The total truss mass/weight were calculated using these properties:
<img width="1272" height="722" alt="image" src="https://github.com/user-attachments/assets/46814a21-135f-4164-bc4b-53f411da1d83" />

Below, the stress and buckling analysis and vertical deflection calculations are shown, as well as the final truss design FBD.

<img width="1114" height="1686" alt="image" src="https://github.com/user-attachments/assets/2c75d261-7976-4421-8773-d518f1982b99" />
<img width="1723" height="776" alt="image" src="https://github.com/user-attachments/assets/27c809bf-ff24-4032-849a-58c32466eaf7" />


Lastly, this truss can be classified as rigid as shown below:
<img width="1154" height="559" alt="image" src="https://github.com/user-attachments/assets/351d6638-9f5a-40dd-97bf-9748cb902b28" />

All in all, this bridge design safely supports the 30.0 kN pedestrian live load as each truss supports 15.0 kN of the live load in addition to the 1.34 kN of each truss' own weight. The truss design is composed of a square HSS 45 mm x 45 mm x 2.5 mm cross section with the material being ASTM A36 steel. This achieves a total mass of 273.6 kg for both trusses combined and a midspan deflection of 2.86 mm (less than the 25.0 mm vertical deflection limit). The minimum Euler buckling factor of safety was also found to have a minimum value of 2.30 (along the top 3.0 m chord GH), which is greater than the minimum factor of safety requirement of 2.0.

In terms of design iterations, the first iteration of this design involved a smaller cross-sectional area and smaller total mass across both trusses.

The first iteration was performed with HSS 40 mm x 40 mm x 2.5 mm, which led to a two-truss total mass of 241.4 kg, factor of safety of 1.60, and vertical deflection of 3.21mm. Clearly, this first design iteration didn't satisfy the factor of safety requirement (greater than or equal to 2.0), though it did satisfy the vertical deflection requirement (less than or equal to 25.0 mm).

Thus, this second design iteration with the HSS 45 mm x 45 mm x 2.5 mm cross section fully satisfies all requirements of this bridge design while spanning 12.0 m, having a vertical truss height of 2.0 - 3.0 m, and adequately supporting the pedestrian live load of 30.0 kN across both trusses of the bridge design. All this is satisfied along with the minimum factor of safety requirement of 2.0 and maximum vertical deflection requirement of 25.0 mm.

In terms of real-world implementation and engineering recommendations, this design analysis doesn't cover the possibility of "horizontal" deflection in the event of wind or other strong natural forces being applied to the bridge in the horizontal (x) direction. So, further analysis can be done to evaluate the structural integrity of this design in that direction.




