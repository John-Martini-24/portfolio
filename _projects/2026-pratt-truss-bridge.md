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

*Figure F — Original individual joint free-body diagrams*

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

*Original handwritten member-force derivations and summary table*

## Material and cross-section selection

![Figure C — W-flange cross-section sketch]({{ "/assets/images/section.png" | relative_url }})

*Figure C — W-flange cross-section sketch*

For an idealized W section, $A=2b_ft_f+(d-2t_f)t_w$. The spreadsheet uses the tabulated area for standard rolled sections rather than the simplified rectangular approximation. The baseline steel has density 7860 kg/m³, yield strength 345 MPa and elastic modulus 200 GPa. The W150 × 13.5 area is 1730 mm².

$$\sigma_i=\frac{F_i}{A_i},\qquad FS_i=\frac{\sigma_{Y,i}}{|\sigma_i|},\qquad A_{i,min}=\frac{2|F_i|}{\sigma_{Y,i}}.$$

The minimum-area expression is a trial sizing estimate: changing area changes self-weight and therefore the actual forces. Yield strength governs the course strength check; elastic modulus governs axial stiffness. Buckling is excluded per the instructor's clarification.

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

*Original unit-load global FBD at G*
![Original virtual-system joint FBDs]({{ "/assets/images/virtual-joints.png" | relative_url }})

*Original virtual-system joint FBDs*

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

For example, member AB contributes $-F_{AB}L_d^2/(2hE_{AB}A_{AB})$. Signed contributions must be retained. The workbook repeats the virtual analysis at C, E, G, I and K to check the maximum lower-joint displacement.

![Original virtual-work derivation and coefficients]({{ "/assets/images/bridge/notes-3.png" | relative_url }})

*Original virtual-work derivation and coefficients*
![Original axial deformation, virtual-work summation and section sizing notes]({{ "/assets/images/bridge/notes-4.png" | relative_url }})

*Original axial deformation, virtual-work summation and section sizing notes*

## Structural mass and design evaluation

$$m_{trusses}=2\sum_{i=1}^{21}\rho_i A_i L_i.$$

| Baseline metric | Result | Criterion |
|---|---:|---|
| Minimum yield factor of safety | 51.21 | ≥ 2.0 |
| Maximum lower-joint deflection | 0.630 mm | ≤ 25 mm |
| Two-truss mass | 1540.18 kg | Minimize |

The baseline passes the modeled checks. Its large strength and stiffness margins motivate testing lighter sections, particularly for lightly loaded vertical members. Each iteration must recompute self-weight, reactions, axial forces, yield safety factors and deflections. No optimized section schedule has been established in the supplied work; the baseline is not claimed to be optimal.

## Spreadsheet and next design iteration

[Download the editable Excel design workbook]({{ "/assets/files/Bridge_Design.xlsx" | relative_url }})

The workbook contains the design inputs, member calculations, joint loads, material and section libraries, and virtual-work calculations. To finish the comparison, record the mass, minimum safety factor and maximum deflection for each tested section schedule and select the lightest feasible candidate. Retain symmetric member sizing for the proposed symmetric design.

## Engineering recommendations and limitations

The dimensioned concept above is the proposed geometry, not a fabrication drawing. The model assumes ideal pin joints, axial-only members, linear elasticity and small displacements. The reported mass excludes the deck, transverse framing and connections. A real bridge would additionally require buckling, connection design, lateral stability, local deck deflection and other applicable code checks. The course-level result is not a construction approval.

## Supporting documentation

![Complete original geometry, loading and FBD worksheet]({{ "/assets/images/bridge/notes-1.png" | relative_url }})

*Complete original geometry, loading and FBD worksheet*

Material and section data: ENGRD 2020 tables, pp. 1–5. Project requirements: ENGRD 2020 Fall 2026 Portfolio Problem. Instructor clarification: distribute pedestrian load by tributary panel length and omit buckling for this assignment.

