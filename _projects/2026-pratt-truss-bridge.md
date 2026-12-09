---
layout: project
title: "Lightweight Pedestrian Pratt Truss Bridge"
description: "Structural design, member-force analysis, and virtual-work deflection of a 12 m pedestrian bridge."
technologies: [Statics, Mechanics of Solids, Excel, Structural Design]
image: /assets/images/geometry.png
imagealt: Hand-drawn six-panel Pratt truss with pin and roller supports
featured: false
---

## Executive summary

This ENGRD 2020 project is to design a lightweight pedestrian bridge spanning a narrow gorge in Ithaca. The proposed design uses two identical planar Pratt trusses to carry a total pedestrian load of 30 kN along with self-weight of the members. The analysis combines static equilibrium, axial stress, yielding and virtual work to evaluate member sections. 

## Design requirements

| Parameter | Requirement | Proposed geometry |
|---|---:|---:|
| Span | 12 m | 12 m |
| Height | 2–3 m | 3 m |
| Width | 2 m | 2 m |
| Total pedestrian load | 30 kN | 15 kN per truss |
| Minimum factor of safety | 2.0 | Checked against yield |
| Maximum vertical deflection | 25 mm | Checked at lower joints |
| Supports | Pin and roller | A and R |

## Initial sketches and dimensioned geometry

![Figure A — Original Pratt truss concept]({{ "/assets/images/geometry.png" | relative_url }})

*Figure A — Original Pratt truss concept*
![Figure B — Bridge deck plan]({{ "/assets/images/deck.png" | relative_url }})

*Figure B — Bridge deck plan*
![Figure D — Dimensioned longitudinal truss]({{ "/assets/images/dimensions.png" | relative_url }})

*Figure D — Dimensioned longitudinal truss*

The six equal panels have length $a=L/6=2$ m and height $h=3$ m. The diagonal length is $L_d=\sqrt{a^2+h^2}$. There are 12 joints, 21 members and three support reactions per truss. The triangulated geometry satisfies the determinacy count $m+r=2j=24$.

## Loading and free-body diagrams

![Figure E — Pedestrian loading at the lower joints]({{ "/assets/images/pedestrian.png" | relative_url }})

*Figure E — Pedestrian loading at the lower joints*

For one longitudinal truss, $w=P_{total}/(2L)$. Interior lower joints receive $wa$ and end joints receive $wa/2$. Member self-weight is $W_i=\rho_i g A_i L_i$; half is assigned to each connected joint. Define $P_j$ as the combined downward load at a lower joint and $Q_j$ as the combined self-weight at an upper joint.

$$P_j=P_{ped,j}+\frac12\sum_{i\in j}W_i,\qquad Q_j=\frac12\sum_{i\in j}W_i.$$

![Figure G — Global equilibrium with combined nodal loads]({{ "/assets/images/global-fbd.png" | relative_url }})

*Figure G — Global equilibrium with combined nodal loads*

With the origin at A, equilibrium gives

$$A_x=0,\qquad R_y=\frac{\sum_j x_j V_j}{L},\qquad A_y=\sum_j V_j-R_y,$$

where $V_j$ denotes the downward nodal load. For symmetric sizing and loading, $A_y=R_y=(wL+\sum_i W_i)/2$.

## Method of joints

![Figure F — Original individual joint free-body diagrams]({{ "/assets/images/joint-fbds.png" | relative_url }})

All member forces are initially assumed tensile. Negative results indicate compression. Starting at A, the solution proceeds through C, B, E, D and F; symmetry gives the right-hand forces for symmetric sizing.

At A:

$$A_y+F_{AB}\frac{h}{L_d}-P_A=0,\qquad F_{AB}\frac{a}{L_d}+F_{AC}=0.$$

The resulting symbolic force table is:

| Members (symmetric pairs) | Axial force |
|---|---|
| AB, JR | $(P_A-A_y)L_d/h$ |
| AC, KR | $-F_{AB}a/L_d$ |
| BC, JK | $P_C$ |
| CE, IK | $F_{AC}$ |
| BE, IJ | $-F_{AB}-(F_{BC}+Q_B)L_d/h$ |
| BD, HJ | $(F_{AB}-F_{BE})a/L_d$ |
| DE, HI | $P_E-F_{BE}h/L_d$ |
| EG, GI | $F_{CE}+F_{BE}a/L_d$ |
| DG, GH | $-(F_{DE}+Q_D)L_d/h$ |
| DF, FH | $F_{BD}-F_{DG}a/L_d$ |
| FG | $-Q_F$ |

At G, the symmetric vertical equilibrium check is $2F_{DG}h/L_d+F_{FG}-P_G=0$.

![Original handwritten member-force derivations and summary table]({{ "/assets/images/notes-2.png" | relative_url }})

## Material and cross-section selection

![Figure C — W-flange cross-section sketch]({{ "/assets/images/section.png" | relative_url }})

*Figure C — W-flange cross-section sketch*

For an idealized W section, $A=2b_ft_f+(d-2t_f)t_w$. Using the tables provided in the textbook, W150 x 13.5 was tested to see if it fit all the design criteria. The baseline steel has density 7860 kg/m³, yield strength 345 MPa and elastic modulus 200 GPa. The W150 × 13.5 area is 1730 mm².

$$\sigma_i=\frac{F_i}{A_i},\qquad FS_i=\frac{\sigma_{Y,i}}{|\sigma_i|}$$

### Baseline member results

| Member | Force (kN) | Stress (MPa) | Yield FS | Axial change (mm) |
|---|---:|---:|---:|---:|
| AB | -11.602 | -6.706 | 51.44 | -0.1209 |
| AC | 6.436 | 3.720 | 92.74 | 0.0372 |
| BC | 2.967 | 1.715 | 201.17 | 0.0257 |
| CE | 6.436 | 3.720 | 92.74 | 0.0372 |
| BE | 7.057 | 4.079 | 84.57 | 0.0735 |
| BD | -10.350 | -5.983 | 57.66 | -0.0598 |
| DE | -2.665 | -1.540 | 223.98 | -0.0231 |
| EG | 10.350 | 5.983 | 57.66 | 0.0598 |
| DG | 2.352 | 1.360 | 253.71 | 0.0245 |
| DF | -11.655 | -6.737 | 51.21 | -0.0674 |
| FG | -0.467 | -0.270 | 1278.38 | -0.0040 |
| JR | -11.602 | -6.706 | 51.44 | -0.1209 |
| KR | 6.436 | 3.720 | 92.74 | 0.0372 |
| JK | 2.967 | 1.715 | 201.17 | 0.0257 |
| IK | 6.436 | 3.720 | 92.74 | 0.0372 |
| IJ | 7.057 | 4.079 | 84.57 | 0.0735 |
| HJ | -10.350 | -5.983 | 57.66 | -0.0598 |
| HI | -2.665 | -1.540 | 223.98 | -0.0231 |
| GI | 10.350 | 5.983 | 57.66 | 0.0598 |
| GH | 2.352 | 1.360 | 253.71 | 0.0245 |
| FH | -11.655 | -6.737 | 51.21 | -0.0674 |

## Vertical deflection by virtual work

![Original unit-load global FBD at G]({{ "/assets/images/virtual-fbd.png" | relative_url }})

*unit-load global FBD at G*
![Original virtual-system joint FBDs]({{ "/assets/images/virtual-joints.png" | relative_url }})

*virtual-system joint FBDs*

Remove the actual loads and apply a downward unit load at G. The virtual reactions are each $1/2$ and the horizontal reaction is zero. Using the same method of joints yields the dimensionless coefficients below.

| Members | Virtual coefficient $n_i$ |
|---|---|
| AB, JR | $-L_d/(2h)$ |
| AC, KR | $a/(2h)$ |
| BC, JK | 0 |
| CE, IK | $a/(2h)$ |
| BE, IJ | $L_d/(2h)$ |
| BD, HJ | $-a/h$ |
| DE, HI | $-1/2$ |
| EG, GI | $a/h$ |
| DG, GH | $L_d/(2h)$ |
| DF, FH | $-3a/(2h)$ |
| FG | 0 |

The actual axial deformation and overall displacement are

$$\Delta L_i=\frac{F_iL_i}{E_iA_i},\qquad \delta_G=\sum_{i=1}^{21}n_i\Delta L_i.$$

For example, member AB contributes $-F_{AB}L_d^2/(2hE_{AB}A_{AB})$. Signed contributions must be retained. This analysis is repreated at C, E, G, I and K to check the maximum lower-joint displacement.

![Original virtual-work derivation and coefficients]({{ "/assets/images/bridge/notes-3.png" | relative_url }})

*derivation and coefficients*
![Original axial deformation, virtual-work summation and section sizing notes]({{ "/assets/images/bridge/notes-4.png" | relative_url }})

## Structural mass and design evaluation

$$m_{trusses}=2\sum_{i=1}^{21}\rho_i A_i L_i.$$

| Baseline metric | Result | Criterion |
|---|---:|---|
| Minimum yield factor of safety | 51.21 | ≥ 2.0 |
| Maximum lower-joint deflection | 0.630 mm | ≤ 25 mm |
| Two-truss mass | 1540.18 kg | Minimize |

The test design of W150 x 13.5 passes the checks. Its large strength and stiffness margins imply testing lighter sections, particularly for lightly loaded vertical members. 


## Parameter Analysis and Cross-Section Optimization

### Motivation for Redesign

The initial design utilized ASTM A992 Grade 345 steel with standard W150 × 13.5 sections for all 21 members of each longitudinal truss. Although this design satisfied both the factor of safety and vertical deflection requirements, its minimum factor of safety of 51.21 was substantially greater than the bare minimum required value of 2.0.

To reduce material consumption, structural mass, and theoretical material cost, an analysis was conducted using ASTM A36 steel and a custom W-shaped cross section. The objective was to obtain a minimum yielding factor of safety between 2.1 and 2.5 while maintaining a maximum vertical deflection below 25 mm.

### Material Selection

ASTM A36 steel was selected as a candidate material due to its relatively low cost, availability, and comparable elastic modulus to ASTM A992 steel.

| Material Property | ASTM A992 | ASTM A36 |
|---|---:|---:|
| Yield Strength (MPa) | 345 | 250 |
| Young's Modulus (GPa) | 200 | 200 |
| Density (kg/m³) | 7860 | 7860 |

Although ASTM A36 has a lower yield strength, both materials have the same elastic modulus in the model. Therefore, for identical cross-sectional areas and loading conditions, changing between these materials does not affect the axial stiffness.

### Cross-Sectional Geometry

The cross-sectional area of an idealized W-flange member is given by:

$$
A=2b_ft_f+(d-2t_f)t_w
$$

The following dimensions were selected for the reduced cross section.

| Parameter | Symbol | Dimension (mm) |
|---|---|---:|
| Overall Depth | $d$ | 34 |
| Flange Width | $b_f$ | 20 |
| Flange Thickness | $t_f$ | 1 |
| Web Thickness | $t_w$ | 1 |

Substituting these dimensions into the cross-sectional area equation:

$$
A=2(20)(1)+(34-2(1))(1)
$$

$$
\boxed{A=72\ \mathrm{mm}^2}
$$

The mass per unit length of the proposed section is:

$$
\frac{m}{L}=\rho A
$$

$$
\frac{m}{L}=7860(72\times10^{-6})
$$

$$
\boxed{\frac{m}{L}=0.56592\ \mathrm{kg/m}}
$$

This cross section represents a theoretical custom W-shaped member rather than a commercially available rolled steel section.

### Cross-Sectional Area Sensitivity Analysis

Several cross-sectional areas were evaluated to determine the relationship between material usage, factor of safety, and vertical deflection.

For each different area design, the minimum FOS was prioritized and calculated for design. The maximum deflection was then calculated for an area of 72mm to balance FOS with an increasing weight

| Iteration | Area (mm²) | Minimum FOS | Maximum Deflection (mm) | Total Truss Mass (kg) |
|---|---:|---:|---:|---:|
| 1 | 70 | 2.280 | - | 62.32 |
| 2 | 72 | 2.343 | 9.882 | 64.10 |
| 3 | 74 | 2.407 |- | 65.88 |

Increasing the cross-sectional area increased the minimum factor of safety and would also decrease the maximum vertical deflection. However, increasing the area also increased the structural mass.

An area of 72 mm² was selected as a compromise between material consumption and the margin above the required yielding factor of safety.

### Updated Self-Weight and Support Reactions

The self-weight of each member was recalculated using the reduced cross-sectional area.

$$
W_i=\rho A_i L_i g
$$

Half of each member's self-weight was applied to each of its connecting joints.

The combined mass of both longitudinal trusses was calculated to be:

$$
m_{\mathrm{trusses}}=2\sum_{i=1}^{21}\rho A_iL_i
$$

$$
\boxed{m_{\mathrm{trusses}}=64.10\ \mathrm{kg}}
$$

The combined self-weight of both trusses is therefore:

$$
W_{\mathrm{trusses}}=64.10(9.81)
$$

$$
W_{\mathrm{trusses}}=628.82\ \mathrm{N}
$$

Since the geometry, pedestrian loading, and member sizing are symmetric, the vertical support reactions for one longitudinal truss are equal.

$$
A_y=R_y=\frac{15000+628.82/2}{2}
$$

$$
\boxed{A_y=R_y=7657.20\ \mathrm{N}}
$$

The horizontal support reaction remains zero.

### Updated Member Force and Stress Analysis

The method of joints was repeated using the updated nodal loads and support reactions.

The axial stress, yielding factor of safety, and axial deformation of each member were calculated using:

$$
\sigma_i=\frac{F_i}{A_i}
$$

$$
FS_i=\frac{\sigma_Y A_i}{|F_i|}
$$

$$
\Delta L_i=\frac{F_iL_i}{E_iA_i}
$$

The resulting member forces and mechanical properties are presented below. Positive values indicate tension or elongation, while negative values indicate compression or shortening.

| Member | Axial Force (kN) | Axial Stress (MPa) | Yield FOS | Axial Deformation (mm) |
|---|---:|---:|---:|---:|
| AB | -7.682 | -106.692 | 2.343 | -1.9234 |
| AC | 4.261 | 59.182 | 4.224 | 0.5918 |
| BC | 2.519 | 34.992 | 7.144 | 0.5249 |
| CE | 4.261 | 59.182 | 4.224 | 0.5918 |
| BE | 4.613 | 64.071 | 3.902 | 1.1550 |
| BD | -6.820 | -94.722 | 2.639 | -0.9472 |
| DE | -1.309 | -18.179 | 13.752 | -0.2727 |
| EG | 6.820 | 94.722 | 2.639 | 0.9472 |
| DG | 1.538 | 21.357 | 11.706 | 0.3850 |
| DF | -7.673 | -106.569 | 2.346 | -1.0657 |
| FG | -0.019 | -0.270 | 926.361 | -0.0040 |
| JR | -7.682 | -106.692 | 2.343 | -1.9234 |
| KR | 4.261 | 59.182 | 4.224 | 0.5918 |
| JK | 2.519 | 34.992 | 7.144 | 0.5249 |
| IK | 4.261 | 59.182 | 4.224 | 0.5918 |
| IJ | 4.613 | 64.071 | 3.902 | 1.1550 |
| HJ | -6.820 | -94.722 | 2.639 | -0.9472 |
| HI | -1.309 | -18.179 | 13.752 | -0.2727 |
| GI | 6.820 | 94.722 | 2.639 | 0.9472 |
| GH | 1.538 | 21.357 | 11.706 | 0.3850 |
| FH | -7.673 | -106.569 | 2.346 | -1.0657 |

The critical members were identified as AB and JR, which experience the greatest magnitude of axial stress.

$$
|\sigma_{\max}|=106.692\ \mathrm{MPa}
$$

The minimum factor of safety is therefore:

$$
FS_{\min}=\frac{250}{106.692}
$$

$$
\boxed{FS_{\min}=2.343>2.0}
$$

All 21 members satisfy the required yielding factor of safety.

### Updated Vertical Deflection Analysis

Since the truss geometry and support configuration remained unchanged, the previously calculated virtual member force coefficients could be reused.

The updated axial deformations were substituted into the virtual work equation:

$$
\delta_j=\sum_{i=1}^{21}n_{i,j}\Delta L_i
$$

Equivalently,

$$
\delta_j=\sum_{i=1}^{21}
\frac{F_i n_{i,j}L_i}{E_iA_i}
$$

The vertical displacement was evaluated at every lower joint of the truss.

| Joint | Downward Deflection (mm) |
|---|---:|
| A | 0.000 |
| C | 5.599 |
| E | 8.436 |
| G | 9.882 |
| I | 8.436 |
| K | 5.599 |
| R | 0.000 |

The maximum vertical deflection occurs at the midpoint of the bridge, joint G.

$$
\boxed{\delta_{\max}=9.882\ \mathrm{mm}}
$$

Comparing this value with the maximum allowable deflection:

$$
9.882\ \mathrm{mm}<25\ \mathrm{mm}
$$

The proposed cross section satisfies the vertical deflection requirement.

### Comparison of Design Iterations

| Design Parameter | Original Design | Reduced-Area Design |
|---|---:|---:|
| Material | ASTM A992 | ASTM A36 |
| Cross Section | W150 × 13.5 | Custom W-shape |
| Cross-Sectional Area (mm²) | 1730 | 72 |
| Yield Strength (MPa) | 345 | 250 |
| Young's Modulus (GPa) | 200 | 200 |
| Minimum Factor of Safety | 51.21 | 2.343 |
| Maximum Deflection (mm) | 0.630 | 9.882 |
| Total Truss Mass (kg) | 1540.18 | 64.10 |
| Yield Requirement | Pass | Pass |
| Deflection Requirement | Pass | Pass |

The percentage reduction in structural mass was calculated as:

$$
\%\,\mathrm{Reduction}
=\frac{m_{\mathrm{original}}-m_{\mathrm{reduced}}}
{m_{\mathrm{original}}}\times100
$$

$$
\%\,\mathrm{Reduction}
=\frac{1540.18-64.10}{1540.18}\times100
$$

$$
\boxed{\%\,\mathrm{Reduction}=95.84\%}
$$

### Economic Considerations

The raw material cost of the longitudinal trusses can be estimated using:

$$
C_{\mathrm{material}}=
2\sum_{i=1}^{21}\rho_i A_iL_i c_i
$$

where $c_i$ represents the purchase price per kilogram of the selected material.

The reduced-area design requires approximately 4.16% of the original structural steel mass. Assuming equal material prices per kilogram, this corresponds to a theoretical raw material cost reduction of 95.84%.

### Design Evaluation and Limitations

The parameter analysis demonstrates that the original W150 × 13.5 design was substantially overdesigned with respect to the specified yielding and deflection requirements.

Reducing the cross-sectional area and changing the material to ASTM A36 produced a theoretical design with a minimum yielding factor of safety of 2.343 and a maximum vertical deflection of 9.882 mm.

Although the reduced-area design satisfies both requirements, it does not represent a realistic pedestrian bridge.

The analysis assumes ideal pin connections, axial-only loading, linear elastic behavior, and small displacements. Buckling was excluded 

In real life, the slender compression members and thin cross-sectional areas would be  susceptible to global and local buckling.

## Engineering recommendations and limitations

The dimensioned concept above is the proposed geometry, not a fabrication drawing. The model assumes ideal pin joints, axial-only members, linear elasticity and small displacements. The reported mass excludes the deck, transverse framing and connections. A real bridge would additionally require buckling, connection design, lateral stability, local deck deflection and other applicable code checks. The course-level result is not a construction approval.
