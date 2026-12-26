# How two motors roll and steer one wheel

[Project overview](../README.md) · [3D module](interactive/index.html#module-3d) · [Transmission renders](interactive/rm-next/gallery.html#transmission) · [Assembly checks](assembly.md)

The two gearmotors stay on the upper plate. Each drives a 21-tooth helical pinion. Each pinion meshes with the 64 outer teeth of a crown gear. The bevel teeth on the two crown gears face each other across the wheel axle.

When the crown gears move together, the fork follows them. When they counter-rotate at equal speeds, the fork stays still and the bevel pinions turn. The pinned 16-tooth pinion drives the square tube. The opposite pinion is an idler.

[![The idler bevel pinion and white tread between the two red crown gears](interactive/rm-next/cad-transmission-mesh.png)](interactive/rm-next/gallery.html#transmission)

## Choose a common sign convention

**H** comes from the French *haut* (upper) and **B** from *bas* (lower). They are the signed speeds, in rpm, of the two **gearbox outputs** driving the upper and lower crown gears. View both shafts from the same direction. If you have rotor speeds from the controllers, divide each by the [36:1 reduction](https://www.robomaster.com/en-US/products/components/detail/1277) before using these equations.

The external mesh reverses direction, so the two crown speeds measured about the same vertical axis are `Cu = −21 H / 64` and `Cl = −21 B / 64`. Define positive wheel rotation as the direction produced by positive H and negative B of equal magnitude. Steering is positive in the positive crown direction.

| Output | From the two crown gears | From the two shaft speeds |
| --- | --- | --- |
| Fork steering speed S | (Cu + Cl) / 2 | **S = −21 (H + B) / 128** |
| Wheel speed W relative to the fork | (Cl − Cu) / 2 × 64 / 16 | **W = 21 (H − B) / 32** |

The factor of four comes from the 64-tooth bevel face driving a 16-tooth pinion. Only the relative motion between the crown gears and the fork goes through that ratio.

## Try three input pairs

| Motion | H (rpm) | B (rpm) | Wheel W (rpm) | Steering S (rpm) |
| --- | ---: | ---: | ---: | ---: |
| Roll straight | +64 | −64 | +84 | 0 |
| Steer in place | +64 | +64 | 0 | −21 |
| Roll and steer | +64 | 0 | +42 | −10.5 |

These are ideal calculations. Check shaft signs and index position on the assembled module before interpreting sensor readings. Backlash, elastic deformation and slip can affect the result.

## Inverse calculation

Given desired wheel speed **W** and steering speed **S** in rpm, first find the two target gearbox output speeds.

- Upper output `H = (16 W − 64 S) / 21`
- Lower output `B = (−16 W − 64 S) / 21`

Roll and steering share both motors. At full straight-line speed the two shafts are already at opposite limits. To steer, first allow some speed margin. At a limit of ±450 rpm, for example, H = +450 and B = −450 leave no margin for steering at that wheel speed.

## From wheel speed to distance

Measure **C**, the distance travelled per wheel revolution under the intended load, in millimetres. Then `speed in mm/s = W × C / 60`. Use the [rolling check](assembly.md#rolling-check) to measure C. For a first estimate in m/s the simulator uses `W × π × 0.049625 / 60`. The 49.625 mm diameter is the unloaded CAD dimension at the tread centre.

## Speed and torque limits

The team measured **450 rpm** at the gearbox output and uses it as the simulator reference. [DJI’s M2006 P36 data](https://www.robomaster.com/en-US/products/components/detail/1277) list 500 rpm at no load, 416 rpm maximum at 1 N·m and 1 N·m maximum continuous output torque. The two sets of calculations below use **separate operating conditions**.

| Quantity | Ideal calculation for one module | Theoretical, no losses |
| --- | --- | ---: |
| Wheel speed / gearbox output speed, pure roll | 21 / 16 | × 1.3125 |
| Wheel speed at opposite 450 rpm outputs | 21 × (450 + 450) / 32 | 590.6 rpm |
| Travel speed at the unloaded diameter | 590.6 × π × 0.049625 / 60 | 1.53 m/s |
| Steering speed at equal 450 rpm outputs, magnitude | 21 × (450 + 450) / 128 | 147.7 rpm or 886°/s |
| Wheel torque, pure roll at 1 N·m per output | 2 × 16 / 21 | 1.52 N·m |
| Tractive force at the tread | Wheel torque / 0.02481 m | 61 N |
| Steering torque, pure steering at 1 N·m per output | 2 × 64 / 21 | 6.1 N·m |

The traction figure is an upper bound. Grip and the load carried by the wheel can limit the force before the gear train does. None of these calculated figures is a measured performance result.

## Control overview

**What connects to the motors?** Each M2006 P36 uses one DJI RoboMaster C610 controller. A [CAN-capable control board](parts.md#electronics) communicates with both over the Controller Area Network (CAN) bus. The [inverse calculation](#inverse-calculation) gives target shaft speeds. The control loop compares them with feedback and sends torque-current requests to the controllers.

**What comes back?** The [DJI C610 user guide, pages 8–9](https://rm-static.djicdn.com/tem/17348/RoboMaster%20C610%20Brushless%20DC%20Motor%20Speed%20Controller%20User%20Guide.pdf#page=8) describes an eight-byte feedback frame per motor.

| Bytes | Meaning |
| --- | --- |
| 0–1 | Rotor mechanical angle, 0 to 8191 counts per revolution |
| 2–3 | Rotor speed in rpm |
| 4–5 | Actual torque current |
| 6–7 | Unused, both zero |

**How do we track the wheel and fork?** Unwrap each rotor angle by counting crossings of the 8191-to-0 boundary in both directions. Convert the accumulated change to turns by dividing by 8192, then divide by 36 to obtain gearbox output turns. Use the same shaft signs as for speed. The following equations use θH and θB for changes in gearbox output angle, both in the same unit.

- Wheel rotation relative to the fork `Δwheel = 21 × (θH − θB) / 32`
- Fork rotation `Δfork = −21 × (θH + θB) / 128`

**Where is steering zero?** Encoder changes give relative travel. At start-up, the fork turns until its magnet passes the OH49E Hall sensor. This crossing establishes the absolute reference. Use the calibrated offset from that reference to track the fork angle. See [Align the Hall index](assembly.md#5-align-the-hall-index).
