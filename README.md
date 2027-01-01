# 64/16 differential swerve module

**Two fixed motors drive and steer one wheel.** Explore the mechanism built by **Mars Attacks!** for the French Robotics Cup (*Coupe de France de Robotique*).

[![Watch the 10-second film showing the assembled module, its 22 printed pieces, the differential in motion and three robot layouts](docs/interactive/media/preview.jpg)](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/index.html#film)

**[Watch on YouTube](https://www.youtube.com/shorts/lIf1Bk99o6s)** · [Video with sound · MP4](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/media/differential-swerve.mp4)

**[Open the interactive guide](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/)** · [Explore in 3D](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/index.html#module-3d) · [Try the simulator](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/index.html#motion) · [38 workshop photos](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/index.html#photos)

**Build files** · [Browse individual parts](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/index.html#files) · [Assembly STEP](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/cad/Module-Swerve-64-16.step) · [Parts + BOM ZIP](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/cad/Swerve-64-16-parts.zip) · [Bill of materials CSV](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/cad/parts/BOM.csv)

**Module design** by Pat92fr and Mike 118 · **Wheel design** by Pat92fr

[How it works](#how-it-works) · [Integration examples](#integration-examples) · [Key figures](#key-figures) · [Workshop photos](#workshop-photos) · [Open offline](#start-here)

## Project status

| Built | Tested | Endurance |
| --- | --- | --- |
| 64/16 module with its cast wheel | Driven under power on a robot | Endurance testing is ongoing. |

## Why a differential swerve?

**What is a differential swerve module?**
A swerve module is a wheel that can both roll and point in any direction. In a *differential* swerve, two fixed motors share both jobs through a differential. Turn the two outputs at equal speeds in opposite directions and the wheel rolls. Turn them the same way and the wheel steers. Any other combination does both at once.

**Compared with a classic differential base** (two fixed wheels), a robot on swerve modules can move in any direction without turning its body first. It can drive sideways, or rotate while it travels.

**Compared with a holonomic base on omni or mecanum wheels**, each module keeps a plain wheel with a continuous tread. That gives more grip, less slip and cleaner odometry. The tread also rolls smoothly, with none of the vibration that rollers produce.

**Compared with a conventional swerve** (one drive motor, one steering motor), both motors stay fixed to the chassis and both contribute to traction. No cable has to follow the steering, so the wheel can turn without limit.

**The price** is more mechanical parts and a more demanding control loop: the two motors must be coordinated at all times.

## How it works

Each gearbox drives a 21-tooth pinion. The **64/16** refers to the 64 teeth on each crown gear and the 16 teeth on each bevel pinion. The average speed of the crown gears turns the fork. Their speed difference turns the wheel through a pinned bevel pinion and a square aluminium tube.

The two gearbox outputs are labelled **H** for the upper crown gear (French *haut*) and **B** for the lower one (*bas*). Try the [three worked examples](docs/kinematics.md#try-three-input-pairs) or [explore the module in 3D](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/index.html#module-3d).

## Integration examples

Duo, Triangle and Square are illustrative CAD examples drawn for this guide. Each open MakerBeam frame shows two traction motors per module. The layouts omit the battery, control electronics and game mechanisms.

| [Duo · Explore in 3D](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/examples/duo.html) | [Triangle · Explore in 3D](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/examples/triangle.html) | [Square · Explore in 3D](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/examples/square.html) |
| --- | --- | --- |
| [![Duo with two back-to-back modules and four ball castor arms](docs/interactive/examples/renders/duo.jpg)](docs/interactive/examples/renders/duo.jpg) | [![Triangle with three modules on a star-shaped frame](docs/interactive/examples/renders/triangle.jpg)](docs/interactive/examples/renders/triangle.jpg) | [![Square with four modules beneath a square top frame](docs/interactive/examples/renders/square.jpg)](docs/interactive/examples/renders/square.jpg) |
| **Two modules** sit back to back on a 230 × 80 mm frame. The four ball castors sit 0.5 mm above the floor, so the frame can tip slightly before they steady it. | **Three modules** sit 120° apart on the rectangular arms of a three-pointed star. The base stands on its three wheels without castors. | **Four modules** form two side-by-side pairs, one at the front and one at the rear. A cross and a square top frame tie the twelve uprights together. |
| 244 × 204 × 430 mm including castor arms | 260 × 300 × 430 mm | 230 × 230 × 430 mm |
| Perimeter ≈875 mm | Perimeter ≈899 mm | Perimeter 920 mm |
| [![Duo frame and drive modules in detail](docs/interactive/examples/renders/duo-detail.jpg)](docs/interactive/examples/renders/duo-detail.jpg) | [![Triangle frame and drive modules in detail](docs/interactive/examples/renders/triangle-detail.jpg)](docs/interactive/examples/renders/triangle-detail.jpg) | [![Underside of Square with four white treads and red guide rings around the central cross](docs/interactive/examples/renders/square-detail.jpg)](docs/interactive/examples/renders/square-detail.jpg) |

Select a render for the full-size image. We used **RM Next**, the CAD application in which we modelled these layouts. Colours are illustrative. Dimensions are overall sizes and the perimeters follow the convex outline of each model seen from above in its saved pose.

Square has four uprights at the front, four at the rear and four shared in the centre. The two 80 mm groups leave 70 mm between them. Each pair of modules shares one 10 mm central extrusion.

The turquoise cylinder is the beacon support, Ø80 mm on Duo and Triangle and Ø90 mm on Square. Its top sits 430 mm above the floor. [Eurobot 2027 General Rules v1.4, § F.6, p. 14 (PDF p. 15)](https://www.eurobot.org/wp-content/uploads/2026/10/Eurobot_General_Rules_SR_FR.pdf#page=15) specify a horizontal top at 430 ± 5 mm with a footprint containing a Ø70 mm disc and fitting inside a 100 mm square. These example layouts have no certification.

In the [interactive guide](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/index.html#integration-examples), choose **Modules** for a close-up or **Underside** to see how the wheels are spaced. You can also open each HTML file directly in `docs/interactive/examples/`.

## Key figures

| One 64/16 module | Value |
| --- | --- |
| Drive | 2 × DJI RoboMaster M2006 P36 gearmotors, each with a C610 controller |
| Mass including both C610 controllers | Approximately 500 g |
| Overall dimensions in the saved CAD pose | 112.9 × 80 × 88.3 mm |
| Unloaded wheel diameter in CAD | Ø49.625 mm |
| Gearbox output speed measured by the team | 450 rpm, used as the simulator limit of ±450 rpm |
| [DJI M2006 P36 specifications](https://www.robomaster.com/en-US/products/components/detail/1277) | 36:1 reduction, 500 rpm at no load, 416 rpm at 1 N·m, maximum continuous output torque of 1 N·m |

The [calculations](docs/kinematics.md#speed-and-torque-limits) use 450 rpm per output for speeds and 1 N·m per output for torques. These are separate operating conditions.

| Quantity | Theoretical, no losses |
| --- | ---: |
| Wheel speed relative to gearbox output in pure rolling | 21/16 (× 1.3125) |
| Maximum wheel speed | 590.6 rpm |
| Maximum travel speed at the unloaded diameter | 1.53 m/s |
| Maximum steering speed | 147.7 rpm or 886°/s |
| Wheel torque in pure rolling | 1.52 N·m |
| Tractive force per module | 61 N |
| Steering torque in pure steering | 6.1 N·m |

At maximum travel speed there is no speed margin left for steering. The traction figure is an upper bound because grip and the load on the wheel limit the usable force. Use the [rolling check](docs/assembly.md#rolling-check) to measure the distance per turn under load.

## Start here

**Open offline.** Clone the repository or extract the full download, keeping its folders together. In your browser, open `index.html` at the root or `docs/interactive/index.html` directly. The guide and its interactive WebGL views run via `file://` without a server.

| If you want to… | Start with… |
| --- | --- |
| Explore the mechanism | [Module in 3D](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/index.html#module-3d) · [Mould in 3D](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/index.html#mould-3d) · [CAD renders](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/rm-next/gallery.html#module) |
| Inspect or extract a component | [CAD files, units and orientations](cad/README.md) |
| Identify parts for one module and its mould | [Complete BOM CSV](cad/parts/BOM.csv) · [Parts guide](docs/parts.md) · [Parts summary CSV](docs/parts.csv) · [Illustrated glossary](docs/parts.md#illustrated-glossary) |
| See how we cast the white tread | [Material safety, mould and inspection](docs/casting.md) |
| See how the fork, bearings and gears fit | [Assembly and bench checks](docs/assembly.md) |

### Control overview

A [CAN-capable control board and two C610 controllers](docs/parts.md#electronics) drive the two motors. The [inverse calculation](docs/kinematics.md#inverse-calculation) converts wheel and steering speeds into gearbox output targets. The board requests torque current over the CAN bus and receives rotor angle, speed and actual torque current. The [control overview](docs/kinematics.md#control-overview) explains how to track wheel and fork rotation and set steering zero with the [OH49E Hall index](docs/assembly.md#5-align-the-hall-index).

### What we use

The [assembly STEP](cad/Module-Swerve-64-16.step) contains **91 occurrences** in one static pose. Download the [individual STEP and STL files](cad/Swerve-64-16-parts.zip) with the [bill of materials](cad/parts/BOM.csv). The archive includes 19 printable designs for 22 pieces, plus fabrication files, hardware references, the tube drilling jig and wheel mould tooling. The CSV lists quantities and sourcing for one module, with tooling listed separately.

We recommend toughened PLA, sold as **PLA+, PLA Pro or Tough PLA**. We use **5 walls (perimeters)** and **50% infill** for the crown gears, pinions and hub, with **20% infill** for the other printed module parts. Choose layer height and orientation for your printer.

A single pour of VytaFlex 50 forms the running surface and fills twelve anchors in the red hub. [Check the hub on the drive sleeve](docs/assembly.md#1-check-the-hub-and-axle-before-casting) before casting. The square and pilot have zero nominal clearance.

## Workshop photos

Follow the build from the cast wheel to the assembled differential in [38 workshop photos](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/index.html#photos). Select a preview below for the full-size image. CAD colours help identify parts. The workshop photographs show a red fork and red mould where the CAD model uses black and turquoise respectively.

| First view | Second view |
| --- | --- |
| [![The cast wheel sits between four corner screws. The upper ring lies to the right and five nuts sit behind the base.](docs/interactive/field-photos/mould-open-thumb.jpg)](docs/interactive/field-photos/mould-open.jpg) | [![Red mould base with four corner screws and a central screw, the upper ring alongside and the wheel in front.](docs/interactive/field-photos/mould-parts-thumb.jpg)](docs/interactive/field-photos/mould-parts.jpg) |
| With the upper ring removed, the wheel rests on the red mould base. The central screw still passes through the hub. | Removing the wheel reveals the raised locator at the centre of the mould base. |
| [![Close-up of the square drive socket and the twelve white tread keys around the red hub.](docs/interactive/field-photos/wheel-socket-thumb.jpg)](docs/interactive/field-photos/wheel-socket.jpg) | [![Wheel lying flat between the two red mould parts, with the circular bore facing up.](docs/interactive/field-photos/wheel-bore-thumb.jpg)](docs/interactive/field-photos/wheel-bore.jpg) |
| The white tread keys into twelve rounded pockets around the red hub. The square drive socket is visible at the centre. | The hub has a round bore on the face opposite the square drive socket. |
| [![A silver bearing separates the hub from the red drive bevel pinion. The hollow square end of the aluminium tube faces the camera.](docs/interactive/field-photos/wheel-pinion-thumb.jpg)](docs/interactive/field-photos/wheel-pinion.jpg) | [![Edge-on view of the white tread, with a silver bearing and a red bevel pinion on each side.](docs/interactive/field-photos/wheel-profile-thumb.jpg)](docs/interactive/field-photos/wheel-profile.jpg) |
| A bearing sits between the wheel and the red bevel pinion. The open end of the 6 × 6 mm aluminium tube is visible at the tip of the pinion. | This dry fit shows both pinions. Fitting both now would prevent installation of the fork. |
| [![Two wheels in open forks](docs/interactive/field-photos/wheel-in-fork-thumb.jpg)](docs/interactive/field-photos/wheel-in-fork.jpg) | [![Retaining screws on the idler pinions](docs/interactive/field-photos/idler-retainer-thumb.jpg)](docs/interactive/field-photos/idler-retainer.jpg) |
| The wheel sits in the first half of the fork with the square tube through the hub. | A screw and washer retain the idler pinion while allowing it to turn freely. |
| [![Tilted red fork with the tread projecting through the guide ring and a bevel pinion beside the crown gear.](docs/interactive/field-photos/carrier-pinion-thumb.jpg)](docs/interactive/field-photos/carrier-pinion.jpg) | [![Silver pivot bearing on the red fork, with a bevel pinion on the left and a crown gear below.](docs/interactive/field-photos/carrier-bearing-thumb.jpg)](docs/interactive/field-photos/carrier-bearing.jpg) |
| The bevel pinion meshes with the red crown gear. The black guide ring sits on the opposite face of the crown gear. | The upper pivot bearing fits around the top of the fork. The tread is visible through the side opening. |
| [![Side view of the two red crown gears, with the open end of the square aluminium tube visible in the gap.](docs/interactive/field-photos/gear-stack-thumb.jpg)](docs/interactive/field-photos/gear-stack.jpg) | [![Underside of the lower plate with the tread inside the red guide ring, two circular openings to the left and a crown gear below.](docs/interactive/field-photos/wheel-opening-thumb.jpg)](docs/interactive/field-photos/wheel-opening.jpg) |
| The two crown gears sit one above the other in the black frame. The square aluminium tube is visible between them. | Viewed from the underside, the tread projects through the fork. The red guide ring sits in the black lower plate. |

## Our CDR 2027 robot in motion

[Watch our four 64/16 modules from below](https://pat92fr.github.io/CDR2027_Differential_Swerve_Drive/docs/interactive/index.html#cdr2027) during a simulated match for the 2027 French Robotics Cup. Pause at **0:04** to compare the wheels as the robot makes a U-turn. [Watch on YouTube · 15 s](https://www.youtube.com/shorts/yguMRWowImQ)

## Credits and terms of use

> You are welcome to study this design, adapt it and use it in your own robot, including commercially. Please credit the authors.

This summary is for guidance. The full licences govern the original [mechanical designs and tooling](LICENSES/CERN-OHL-P-2.0.txt) and [text and illustrations](LICENSES/CC-BY-4.0.txt). See [Credits and terms of use](RIGHTS.md) for attribution, supplier models and other exclusions.
