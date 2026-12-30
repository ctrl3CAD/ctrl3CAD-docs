# Machine elements

Everything here is on the **Machine** tab. A window shows the list of what can be worked out on the left, its fields in the middle and the result on the right: every value with its formula and standard, every check with how much of the limit is used. Where it makes sense, **Find the Sizes** gives the smallest size that holds, **Create 3D Model and Drawing** makes the assembly, and **Calculation (PDF)** saves the report.

> The calculations follow the standards they name, but they are an aid. Values of bought parts are those usual for the size: the maker's table decides. Whoever puts a machine on the market is responsible for its safety.

## What there is

| Button | What it works out |
| --- | --- |
| **Shaft** | A stepped shaft on two bearings with forces, torque, masses and key seats: reactions, bending, stresses, fatigue and yield safety by DIN 743, deflection, slope, critical speed, the bearings' life. The model comes with a workshop drawing |
| **Bearing Life** | Rolling bearings by ISO 281 and ISO 76, with reliability, lubrication and cleanness |
| **Shaft and Hub** | Parallel keys (DIN 6892), press fits (DIN 7190), splines (ISO 14), clamping elements, jaw, bellows and disc couplings, grooves for O-rings (ISO 3601) |
| **Preloaded Bolt** | One bolt by VDI 2230: tightening torque, preload, settling, stress at work and alternating, pressure under the head, slipping |
| **Springs** | Compression springs (EN 13906), disc springs (EN 16984), gas springs of a lid, shock absorbers |
| **Pneumatics** | Cylinders (ISO 15552, 21287, 6432) by force, buckling, time and energy at the end, the air they use, valve and tube; grippers and suction cups |
| **Conveyor** | Belt, roller and chain conveyors |
| **Machine Fence** | Posts, mesh panels and doors round a machine |
| **Safety Distance** | Reaching over, through and under a fence (ISO 13857); light curtains, guards and two-hand controls (ISO 13855) |
| **Tolerance Chain** | The gap left when parts go together, worst case and statistical, and what each size adds to it |
| **Strength of the Part** | Finite elements for the open part |

## Conveyors

![Belt, roller and chain conveyors and a machine fence](images/conveyors.jpg)

Give the length, width, load, speed and slope. The program works out the pull and the power, the belt or chain, the drum, the shaft and its bearings, and puts together the frame, the legs and the drive.

The geared motor is a right-angle one with a hollow shaft. It is chosen among the makers' motors installed from **Tools > Library to Download**; without one the conveyor is worked out and modelled without its motor.

![Guards on a belt, a roller and a chain conveyor](images/conveyor-guards.jpg)

**With guards** adds what covers the points that draw in: the underside, a guard over each end of a belt or chain conveyor, an angle over the poly-V belts of the rollers. What the load itself may draw in between it and a frame, and the end of the drive shaft, has to be looked at on the machine.

## Cylinders that move

The model of a cylinder has its body and rod as parts of their own with a joint between them. **Motion** plays the stroke in the time you gave. Fix your own part to the rod and it goes along.

## Strength of a part

![The stresses in a bracket](images/strength.jpg)

Works on the open part, one body; a welded frame is one too. It takes no meshing.

1. Click **Strength of the Part**.
2. Select the faces that cannot move, Shift or Ctrl adds more, and press **Hold the Selected Faces**.
3. Select the faces with a load, press **Load the Selected Faces** and write the force along X, Y and Z in newtons or a pressure. The force is spread over all the faces of the row.
4. Choose the material and the fineness and press **Work Out the Strength**.

The picture shows the stress (von Mises) or the movement, enlarged by the slider. Drag it to turn it, the wheel comes nearer, a double click puts it back. Beside it are the largest stress and where it is, the safety against yielding, the largest movement and the mass.

**Work Out the Frequencies** finds the natural frequencies and shows how the part swings at each.

**Work Out the Buckling** tells besides the stresses how many times these loads the part carries before it gives way sideways, with the picture of how. The number is that of a straight part loaded in its middle; a real one is never quite that, so want at least 3.

![A column buckling](images/buckling.jpg)

What to know:

- It is a linear calculation: small movements, below the yield point, one material.
- The body is filled with a grid of small bricks. A wall should be at least two or three of them thick; for thin sheet take the finer settings.
- In sharp inner corners and at the edges of held faces the stress grows without end as the grid gets finer. Judge it a little beside them, or draw the fillet that is really there.

## Over MCP

`shaft`, `bearing_life`, `key_joint`, `press_fit`, `spline_joint`, `clamping_element`, `coupling`, `preloaded_bolt`, `o_ring_groove`, `compression_spring`, `disc_springs`, `gas_spring_lid`, `shock_absorber`, `pneumatic_cylinder`, `gripping`, `conveyor_design`, `machine_fence`, `safety_distance`, `tolerance_chain`, `stress_analysis`. Each answers with its checks; `design` finds the size, `model_folder` writes the model, `report` the PDF.
