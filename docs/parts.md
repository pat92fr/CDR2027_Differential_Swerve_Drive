# Bill of materials

[Project overview](../README.md) · [Parts spreadsheet (CSV)](parts.csv) · [Assembly STEP](../cad/Module-Swerve-64-16.step) · [Mould files](../cad/README.md)

This list describes our 64/16 module, the electronics that drive it and the separate mould for the tread. The [CAD guide](../cad/README.md#module) explains how to extract individual parts from the assembly STEP. Download the [individual STEP and STL files](../cad/Swerve-64-16-parts.zip) with the [bill of materials](../cad/parts/BOM.csv). The archive includes 19 printable designs for 22 pieces, plus fabrication, hardware reference and tooling files.

## What we use

We recommend toughened PLA, sold as **PLA+, PLA Pro or Tough PLA**. We use **5 walls (perimeters)** with **50% infill** for crown gears, pinions and the wheel hub, and **20% infill** for the other printed module parts, including the fork, plates, sleeves and guide rings. Layer height and print orientation depend on your printer and workshop. The material names below follow the CAD model.

Colours distinguish parts in the illustrations. The workshop photographs show a red mould, while the CAD views use turquoise. The fork colour in the table describes the model.

## Reading the counts

One module contains **91 CAD occurrences**, including **43 screws** and **seven bearings**. The quantity column counts placed parts. It excludes spare parts and pack sizes. All dimensions are in millimetres. Bearing sizes are bore × outside diameter × width.

- Start with **two complete gearmotors**. Confirm which shafts and pins are included before ordering extras.
- Make the hub once. It goes into the mould and stays in the finished wheel. Buy the two-part material for the tread separately.
- The mould has its own five screws. Keep them separate from the module fasteners.
- Use the `I` numbers to find components in the STEP. The CSV lists every module occurrence explicitly. Its **Additional quantity** column counts electronics outside the CAD model.

## Wheel and axle

| Qty | Item | Supply | STEP IDs | Details |
| ---: | --- | --- | --- | --- |
| 1 | Red PLA hub | Make | I001 | T61 wheel design with twelve anchors. The hub stays in the wheel. |
| 1 | White polyurethane tread | Cast | I091 | VytaFlex 50, cast directly around I001. |
| 1 | Aluminium square tube | Cut | I002 | 6 × 6 × 1 wall section, about 57.40 long. Check pin position before cutting. |
| 1 | Drive sleeve | Make | I042 | PLA, 12.46 square and Ø9.345 pilot. |
| 1 | Free-side sleeve | Make | I004 | PLA, 4.38 shoulder. |
| 1 | Ø3 × 10 pin | Source | I006 | Locks the drive bevel pinion to the tube. |
| 1 | 16-tooth drive bevel pinion | Make | I007 | Module 1, pinned to the axle. |
| 1 | 16-tooth idler bevel pinion | Make | I012 | Module 1, bell-shaped body on two bearings. |
| 1 | Square end plug | Make | I015 | 3.94 square shank, Ø6 journal, M2.5 thread. |
| 1 | Idler retaining cup | Make | I016 | Ø9.7 × 3.3, stepped for the MR106 inner race. |

## Gears and motors

| Qty | Item | Supply | STEP IDs | Details |
| ---: | --- | --- | --- | --- |
| 2 | DJI M2006 P36 gearmotor | Source | I021, I026 | One drives each crown gear. Confirm the supplied shaft and pin arrangement. |
| 2 | Ø6 gearbox output shaft | Check kit | I022, I027 | Two shafts shown separately. Count once with the gearmotors if supplied. |
| 2 | Ø3 × 13.2 pin | Source | I032, I033 | One per gearbox output. Check kit contents first. |
| 1 | Upper 21-tooth pinion | Make | I020 | PLA with integral guide journal, 8 mm tooth face. |
| 1 | Lower 21-tooth pinion | Make | I031 | PLA with separate guide I038, 8 mm tooth face. |
| 1 | Lower motor guide bushing | Make | I038 | Printed PLA, Ø15 journal and 0.6 shoulder. |
| 2 | Stepped motor support washer | Make | I036, I039 | Ø18.6, recessed for the M2.5 screw head. |
| 2 | 64-tooth compound crown gear | Make | I008, I009 | PLA, helical outer teeth and bevel face on one part. |
| 2 | Guide ring | Make | I057, I066 | PLA, Ø49 bore × Ø61 outside × 6 thick. One per crown gear. |

## Bearings

| Qty | Item | Supply | STEP IDs | Details |
| ---: | --- | --- | --- | --- |
| 4 | 6702-ZZ | Source | I003, I005, I034, I035 | 15 × 21 × 4. Two on the axle, two under the motor pinions. |
| 1 | 6700-ZZ | Source | I013 | 10 × 15 × 4, idler. |
| 1 | MR106-ZZ | Source | I014 | 6 × 10 × 3, idler. |
| 1 | 6707-ZZ | Source | I041 | 35 × 44 × 5, upper fork pivot. |

## Structure and index

| Qty | Item | Supply | STEP IDs | Details |
| ---: | --- | --- | --- | --- |
| 2 | Fork halves | Make | I010, I011 | One free side and one drive side, shown in black PLA in CAD. |
| 1 | Lower plate | Make | I018 | Includes the 3 mm floor and lower guide opening. |
| 1 | Upper plate | Make | I019 | Carries the motors and pivot. |
| 4 | M3 female–female standoff | Source | I079–I082 | Aluminium Ø5 × 20. Check thread depth at both ends. |
| 1 | Fork cap | Make | I043 | Ø38 × 2.425, with magnet pocket. |
| 1 | Neodymium disc magnet | Source | I044 | Ø6 × 2, steering index. |
| 1 | Hall sensor slide | Make | I045 | White PLA. |
| 1 | OH49E Hall sensor | Source | I046 | Sensitive face towards the fork cap. |
| 4 | MakerBeam M3 T-nut | Source | I084, I086, I088, I090 | Reference 106096, CAD model 101619. Check the mating slot. |

## Screws

| Qty | Item | Supply | STEP IDs | Details |
| ---: | --- | --- | --- | --- |
| 16 | ISO 4762 socket head M2 × 6 | Source | I058–I065, I067–I074 | Eight per guide ring. |
| 3 | ISO 4762 socket head M2.5 × 12 | Source | I017, I037, I040 | One idler retainer and two motor supports. |
| 4 | ISO 4762 socket head M3 × 18 | Source | I049–I052 | Standoffs from above. |
| 4 | ISO 4762 socket head M3 × 20 | Source | I083, I085, I087, I089 | Mounting screws into the T-nuts. |
| 2 | ISO 10642 countersunk M2.5 × 10 | Source | I047, I048 | Hall sensor slide. |
| 6 | ISO 10642 countersunk M3 × 6 | Source | I023–I025, I028–I030 | Three per motor. |
| 4 | ISO 10642 countersunk M3 × 12 | Source | I053–I056 | Fork cap. |
| 4 | ISO 10642 countersunk M3 × 20 | Source | I075–I078 | Standoffs from below. |

## Electronics

Allow for the following in addition to the **91 module occurrences**. The gearmotors and OH49E sensor are already counted above. The two C610 controllers are included in the team's approximate 500 g mass for one module.

| Qty | Item | Use |
| ---: | --- | --- |
| 2 | DJI RoboMaster C610 motor controller | One per M2006 P36 gearmotor. |
| 1 | CAN-capable control board | For the two controllers. A board can be shared across modules. |

See the [control overview](kinematics.md#control-overview) for CAN feedback and steering zero, and [DJI’s M2006 P36 specifications](https://www.robomaster.com/en-US/products/components/detail/1277) for the motor and controller pairing.

## One open mould

The saved tooling layout contains **18 occurrences**. There are 13 pieces of reusable tooling, the hub and tread already counted above, and three vessels. The vessel sizes describe the CAD layout. See [casting and safety](casting.md) before selecting containers or measuring a batch.

| Qty | Item | Supply | Details |
| ---: | --- | --- | --- |
| 1 | Base with integral locator | Make | PolySmooth smoothed with isopropyl alcohol or waxed PLA. Five Ø2.7 bores. |
| 1 | Upper ring | Make | PolySmooth smoothed with isopropyl alcohol or waxed PLA. Four Ø3.3 corner holes. |
| 1 | Clamping washer | Make or source | Ø20 outside × Ø3.4 bore × 3 thick, under the central nut. |
| 5 | ISO 4762 socket head M3 × 25 | Source | Four corners and one central screw, inserted from below. |
| 5 | M3 knurled nut | Source | Ø8 × 4 in the model. |
| 1 | Red hub | Shared | Use module I001 for this pour. |
| 1 | Tread | Shared | The output of this pour is module I091. |
| 2 | Measuring cups | Workshop | Separate A and B. Modelled marks at 12.405 mL each. Use verified measuring equipment. |
| 1 | Mixing cup | Workshop | Ø50 with pouring lip in the model. Use a clean, dry and compatible vessel. |

**Optional locator gauge.** Make one [locator gauge](../cad/wheel/Locator-gauge.stl) if needed. It sits outside the mould count.

## Illustrated glossary

| Wheel | Transmission | Tooling |
| --- | --- | --- |
| [![Square socket and twelve anchors in the red hub](interactive/field-photos/wheel-socket-thumb.jpg)](interactive/field-photos/wheel-socket.jpg) | [![Bevel pinion between the upper and lower crown gears](interactive/field-photos/gear-stack-thumb.jpg)](interactive/field-photos/gear-stack.jpg) | [![Mould base and upper ring beside the finished wheel](interactive/field-photos/mould-parts-thumb.jpg)](interactive/field-photos/mould-parts.jpg) |
| The **hub** is the rigid wheel centre. The **tread** is the cast polyurethane running surface. | Each **crown gear** carries outer and bevel teeth. Its **guide ring** acts as a plain bearing. | The base centres the hub. The **locator gauge** is a separate piece for checking this fit. |

Use the [section views](interactive/rm-next/gallery.html#sections) and STEP IDs to locate the other parts.

| Part | Function |
| --- | --- |
| Upper and lower plates · I019, I018 | The upper plate supports the motors. The lower plate guides the lower crown gear. |
| Standoffs · I079–I082 | Threaded supports that set the distance between the plates. |
| Fork cap · I043 | Closes the fork pivot and carries the steering magnet. |
| Hall sensor slide · I045 | Positions the OH49E over the magnet’s path. |
| Stepped motor support washer · I036, I039 | Seats against the inner race of a motor guide bearing and recesses the screw head. |

## Workshop supplies

Allow for a suitable support and matching extrusion, wiring, sensor mounting material, a compatible retention method for the plug and magnet, and measuring tools. For casting, add the chemical protective equipment, compatible mould preparation products, clean mixing tools and waste containers specified for the process. Quantities depend on your setup.

Confirm the [assembly fits](assembly.md) before committing to a batch. Screw lengths describe the saved design. Check actual head seats, thread engagement and blind-hole depths on the parts in hand.
