# Library of standard parts

![The library to download](images/library.jpg)

The **Library** panel on the right makes standard parts to size, each with a picture. A double click asks for the size and length. In an assembly the part goes in as a component; otherwise it opens as a part of its own. It is an ordinary part made of sketches and features, so it can be opened and changed. The files go into the folder `toolbox` next to the saved assembly.

**My parts** holds parts and bodies of your own, in categories if you like: copies in the library folder of the program's data.

| Part | ISO / EN | DIN |
| --- | --- | --- |
| Hexagon bolts, full and part thread | 4017, 4014 | 933, 931 |
| Socket head cap screw | 4762 | 912 |
| Button head and countersunk socket screws | 7380, 10642 | –, 7991 |
| Slotted cheese head screw | 1207 | 84 |
| Set screws, flat and cone point | 4026, 4027 | 913, 914 |
| Threaded rod | – | 976 |
| Hexagon nut, thin nut, lock nut | 4032, 4035, 7040 | 934, 439, 985 |
| Washers: plain, large, spring | 7089, 7093 | 125, 9021, 127 |
| Dowel pin, parallel key | 2338, 773 | 7, 6885 |
| Retaining rings for shafts and bores | – | 471, 472 |
| Ball bearings of the series 60, 62 and 63 | 15 | 625 |
| Angular contact, self-aligning, cylindrical, spherical bearings | 15 | 628, 630, 5412, 635 |
| Tapered, thrust and needle bearings | 355, 104, 3245 | – |
| Shaft nuts KM, tab washers MB, set collars, clamping elements, bellows and disc couplings | – | 981, 5406, 705 |
| Shaft seals, O-rings | 6194, 3601 | 3760, – |
| Disc springs; compression, tension and gas springs, shock absorbers | – | 2093 |
| Pneumatic cylinders with feet, clevises and rod ends (8139, 8140), grippers, suction cups | 15552, 21287, 6432 | – |
| Spring, taper and split pins | 8752, 2339, 1234 | 1481, 1, 94 |
| Index plungers, toggle clamps, clamping levers | – | – |
| Eye bolts and nuts, grease nipples, star knobs, handwheels | – | 580, 582, 71412, 6336, 950 |
| Handles, hinges, levelling feet, castors, rubber buffers | – | – |
| Insert bearings UC, units UCP, UCF, UCFL, UCT (204 to 210) | – | – |
| Steel sections | see [Steel](steel.md) | |
| Pipes, fittings, flanges, valves | see [Plant](plant.md) | |

The standard, ISO or DIN, is chosen in the settings. It changes the designation and in places the size: hexagons of DIN M10, M12 and M14 are 1 mm wider, DIN nuts are lower.

**Drives.** Stepper motors NEMA 17, 23 and 34, servo motors with 40, 60 and 80 mm flanges, IEC motors, planetary gearboxes 40 to 120 with ratios 3 to 100, couplings. Torques, speeds and powers are typical of the size, not of one maker.

**Linear motion.** Profile rails 15 to 45 with carriages, ball screws 12 to 40 mm with nuts, support units; a whole linear axis in one command, with life (ISO 14728-1, ISO 3408-5), critical speed and buckling.

**Sensors.** Inductive, capacitive, limit switches, optical, cylinder sensors and encoders. See [Motion](motion.md).

**Robots.** See [Robots](robots.md).

## Library to download

**Tools > Library to Download**, or the button under the library, lists the packages of [ctrl3CAD-library](https://github.com/ctrl3CAD/ctrl3CAD-library): robots, motors and gearboxes with their makers' values, and aluminium profiles. You download what you need; it then works without a network.

Every product is shown with a **3D model** you can turn and zoom, a **drawing** with its main dimensions, and its values:

| Product | Model | Drawing |
| --- | --- | --- |
| Motor with feet (B3) or a round flange (B5) | a part with its ribs, terminal box, feet or flange, shaft and key | from the side and from the shaft: length, height of the axis, the feet's or the flange's holes, shaft, terminal box |
| Geared motor | a part with the housing of its gears on feet or behind a flange, the motor behind it, its terminal box at the side, shaft and key | from the side and from the shaft: length, the housing of the gears, the motor, the feet or the flange, shaft, terminal box |
| Geared motor with parallel shafts, bevel or worm gears | a part with its housing, the motor beside the output or square to it, a solid or a hollow shaft with its keyway, a flange, feet under it or at its sides, threads in its side or the eye that holds it; also with a shrink disc and with further gears between it and the motor | along the output and from the side: the housing, where the motor stands, the shaft, the flange, the feet or the eye; bore, key and threads in a note |
| Servo motor, gearbox | a part made by the maker's dimension sheet, with the flange, centring, holes, shaft and key | from the side and from the shaft: lengths, flange, centring, bolt circle, holes, shaft, key |
| Aluminium profile | a piece of the length you choose | its section with the outside, the slot and the module, and the maker's values |
| Robot | an assembly with its links and joints | from the side with the space it reaches, and from above with its reach |

Motors, gearboxes, profiles and the robots that come with the program are shown at once; other robots after you download them. The reach of a robot is measured to the middle of its wrist or to its flange, as its maker gives it; for Universal Robots it is the ball about the shoulder. Connectors, brakes and adapters are not drawn, except where the package has the maker's own model: that one is shown as the maker drew it, with its connectors, and its STEP file is laid beside the part. **3D model** in the values says which it is, *original* or *generated*; the part keeps it in its property *3D model*. **With original 3D models** in the list on the right shows only packages that have some.

- Search by a name, a type (`1FK7042`), a maker or a value, and choose a category, a maker, what is on this computer or what has a newer version.
- Each package shows its values, its licence and where its values come from.
- **Download**, **Update**, **Update All** and **Remove**. Every file is checked by its SHA-256, and a package comes whole or not at all. Assemblies keep a removed robot, for its files were copied beside them.
- **Place in the Assembly** puts the product straight into the open assembly, a robot with its joints; **Open the Model** opens it by itself. Downloaded packages are also in the library panel under **Downloaded**.
- **Evaluate > Drive Sizing** chooses from the downloaded motors and gearboxes: the rated torque carries the load, the peak torque speeds it up. A geared motor is taken by the torque and the speed at its output, with its own ratio and no further gearbox. Without them it works with typical sizes.

**Aluminium profiles.** 65 profiles with T-slots: item lines 5, 6 and 8, Bosch Rexroth with slots 6, 8 and 10, MiniTec 30 and 45, OpenBuilds V-Slot. The outside, the slot, the area, the second moments and the mass are the makers'. They do not publish every wall of the inside, so the inside is drawn to give their values: mostly within 3 %, at worst 11 % of a second moment. The program calculates with the maker's numbers. Do not use the drawn section to check whether a nut or a connector fits. Downloaded profiles are used in two places on the **Weldments** tab: [Structural Member and Aluminium Frame](steel.md#aluminium-frames).

Check the values against the maker's current data sheet before you order.

A company can keep a library of its own: a copy of the repository on a server or in a folder. Its address goes into the environment variable `CTRL3D_LIBRARY`.

Over MCP: `library` lists, installs and removes packages from a folder with the library, `drive_sizing` sizes a drive with them, `library_product` saves a product's model and its drawing, `profile_list` lists the profiles.

## Gears

**Features > Gear**, or the library, makes spur, helical, internal, bevel (straight and spiral) and worm gears, racks and planetary sets, cut as by a hob: an exact involute, the root from the tool, profile shift and backlash.

- The pair is calculated together: centre distance, contact ratio, undercut, and strength to ISO 6336.
- The body gets a keyway (DIN 6885), splines (ISO 14, DIN 5480), flats, a square or hexagon, hubs, a set screw, chamfers and lightening holes.
- Gears in mesh come as an assembly that turns. DXF for cutting; the gear table goes on the drawing in one click. Over MCP: `gear`, `gear_table`.

## Chains, belts and cable carriers

**Features > Chains and Belts**, also under Motion and under *Chains and belts* in the library, designs a whole drive and shows it before you place it.

![Roller chain, belts, conveyor chain and lifting chain](images/chains.jpg)

| Page | Sizes | What is worked out |
|---|---|---|
| Roller chain | ISO 606, series A and B, up to three strands | power by speed and teeth, exact centre distance, pull, safety, pressure in the joints, life, lubrication |
| Timing belt | T, AT, HTD, GT and the inch sizes | teeth in mesh, power for the width, tension at rest, load on the shafts |
| V-belt | SPZ to SPC (DIN 7753), Z to E (DIN 2215) | number of belts, life, tension at rest |
| Conveyor chain | ISO 1977, 20 to 900 kN, rollers B, S, P, F, attachments K1 and K2 | pull, safety, torque and power at the shaft |
| Lifting chain | leaf chains ISO 4347, LH and LL, over a sheave; Gall chains DIN 8150, GK-15 to GK-120, over a sprocket | safety against breaking |
| Cable carrier | C10 to C80 | size by the cables, links by the stroke, the room it takes, the free span |

- **Wheels.** Sprockets have the tooth form of ISO 606. Pulleys and sprockets take a hub, a bore H7 with a keyway, a taper bush, a set screw and lightening holes. Each one is a part whose teeth and sizes can be changed in its properties; its drawing comes with a section, the dimensions and a data table, and its outline as DXF.
- **More wheels.** Tensioners and idlers can stand anywhere, inside or on the back. One wheel gives way until the chain or belt closes.
- **In an assembly.** Create a new one, insert it into the open one, or select wheels that already stand there and lead the chain round them. Every link follows when the driving wheel turns, by hand, in a motion or behind a motor. One light body can stand in for the links.
- **Cable carrier on an axis.** Choose a sliding joint; the carrier takes its travel as the stroke and rolls with it.

![A cable carrier on an axis](images/cable-carrier.jpg)

Over MCP: `chain`, `belt`, `lift_chain`, `cable_carrier`.

**Check with the maker before ordering.** The power of roller chains follows the usual formulas and agrees with published tables. Values of timing belts are fitted to makers' tables or estimated, the life of V-belts is scaled for the narrow sizes, conveyor chains are partly from the 1971 standard, and the free spans of cable carriers are for guidance. The sizes of Gall chains are compared across three makers' catalogues. For their sprockets we have no standard at hand: they take the seat of ISO 606 for the pin, with low teeth.

## Where the sizes come from

Compared with public tables and catalogues: ISO 4762, 4017, 4032, 4035, 7040, 7089, 7380 and 10642, DIN 912, 933, 934, 985, 7991, 127 B, 471, 472 and 6885, bearings 60 and 62 with their balls, UCF and UCFL, UCP and UCT 204 to 210, and the areas of the steel sections.

**Written without comparison; check them before production:** ISO 4014 (shortest length with a part thread), ISO 1207 below M10, set screws ISO 4026 and 4027 / DIN 913 and 914, large washers above M10, dowel pins.

Catalogues differ in places: UCT 208 has a 16 mm groove by one maker and 18 mm by others, UCP 209 a height of 106 or 108 mm.

Housings of bearing units are simplified: their connecting sizes are right, the casting is not detailed. UC inserts have no set screws or seals. The spring washer is drawn flat. Threads end without a run-out. There are no inch fasteners.
