# How the 64/16 module goes together

[Project overview](../README.md) · [Parts and fasteners](parts.md) · [Section views](interactive/rm-next/gallery.html#sections) · [Module STEP](../cad/Module-Swerve-64-16.step)

**Field tested. Endurance test ongoing.** We built the module with its cast wheel and drove it under power on a robot. These notes describe our assembly order and the checks to repeat on your own parts.

For a dry fit, isolate the motor supply, support the module securely and keep fingers clear of the gears. Check access to each fastener before closing a subassembly.

In the STEP, X follows the axle and Z follows the steering pivot. The pinned drive bevel pinion is on +X and the idler is on −X. The two axes meet at the wheel centre. All dimensions below are nominal millimetres.

## 1. Check the hub and axle before casting

1. Match the red hub `I001` to the drive sleeve `I042`. The sleeve's square and round pilot engage from the **same side**. The square is 12.46 across flats and the pilot is Ø9.345. Both interfaces have zero nominal clearance. Stop if the parts bind.
2. Offer the free sleeve `I004` to the opposite face. Check that the shoulders seat without rocking. Remove the sleeves and [cast and inspect the tread](casting.md) before final assembly.
3. Check the 6 × 6 × 1 aluminium tube `I002` against the actual stack. The model extends 25.10 from the wheel centre towards the idler and 32.303 towards the drive bevel, about 57.40 overall. The Ø3 transverse hole is centred 2.50 from the drive end. Mark both ends and confirm alignment with `I007` before cutting or drilling.

## 2. Build the wheel and fork

**Pin the drive bevel pinion to the tube first. Fit the idler only after closing the fork.** Each 6702-ZZ has a Ø15 bore and Ø21 outside diameter. The Ø21 seat opens towards the wheel and narrows to Ø19 on the outside of each fork half. The bearing must enter from the wheel side. The [illustrated sheet](interactive/assembly-sheet.png) shows the parts in groups for clarity.

1. Align the drive bevel pinion `I007` with the tube hole. Fit the Ø3 × 10 pin `I006`. Check that it clears the surrounding gear teeth.
2. Fit the 6702-ZZ bearings `I003` and `I005` into the drive and free fork halves from the wheel side. Pass the free end of the tube through the drive half `I011` so the pinned bevel pinion stays outside on +X.
3. Fit the sleeves to the wheel with the **square socket towards +X**. Slide the wheel and sleeves onto the tube. Bring the free half `I010` into place. The bearing centres are 14 mm either side of the wheel centre in CAD. Check that the wheel stays centred and can turn without either sleeve rubbing a bearing shield.
4. On the free side, dry-fit the square plug `I015` in the tube. Its 3.94 square shank has 10 mm of insertion for bonding. Check the 6700-ZZ and MR106-ZZ seats in the bell-shaped idler `I012`. The Ø6 plug journal locates the MR106. Fit cup `I016` and the M2.5 × 12 socket screw. The cup boss must bear on the inner race. The idler must spin independently of the axle.

## 3. Prepare the crown gears and motor drives

- Attach one guide ring to the flat back of each crown gear with eight M2 × 6 socket screws. The holes are spaced by 45° on a Ø55 circle. Keep the heads below the sliding surface. Turn both bevel faces towards the wheel.
- Fit both gearmotors to the upper plate with three countersunk M3 × 6 screws each. Match shaft flats and transverse pin holes before inserting the Ø3 × 13.2 pins. The upper-stage pinion `I020` has an integral guide. The lower-stage pinion `I031` takes the separate printed PLA bushing `I038` with its 0.6 shoulder.
- Seat the two motor-guide 6702-ZZ bearings and the Ø18.6 stepped motor support washers. Use one M2.5 × 12 socket screw per support. Verify that each outer race is supported and each rotating washer clears the Ø19 opening in the lower plate.

## 4. Close the plates and align the pivot

1. Bring both 64-tooth crown gears into mesh with the two 16-tooth bevel pinions. Align the outer teeth with their respective 21-tooth pinions. Seat the 6707-ZZ pivot and check that the fork and guide rings share the Z axis. The PLA guide rings act as plain bearings. Their smooth surfaces slide against the fork and plates. The Ø48.8 fork in the Ø49 guide ring bore and the Ø61 guide ring in the Ø61.2 plate opening each leave 0.10 mm per side when centred.
2. Fit the four Ø5 × 20 M3 standoffs on the 51 × 63 pattern. Use M3 × 18 socket screws from above and **countersunk** M3 × 20 screws from below. Check thread engagement at both ends. Close gradually across opposite corners, checking for binding after each pass.
3. Fit the fork cap with four countersunk M3 × 12 screws. Check the Ø6 × 2 magnet sits flush in its pocket. Verify magnet polarity and retention before permanent attachment.
4. Reserve the four **socket-head** M3 × 20 screws and four T-nuts for mounting to a suitable support. Confirm the slot fit and that the module is secure before testing.

## 5. Align the Hall index

Place the OH49E in the white Hall sensor slide with its sensing face towards the fork cap. Fit the slide using two countersunk M2.5 × 10 screws. Keep leads clear of moving parts.

The magnet and sensing area lie on a 14.7 mm radius. **They are a quarter-turn apart in the saved pose.** Rotate the fork by hand until the magnet passes under the sensor. The nominal face gap at alignment is 1.00 mm. Check the actual gap through a full turn and mark a repeatable mechanical reference. The [control overview](kinematics.md#control-overview) explains how the crossing sets the steering reference at start-up.

## 6. Record the dry fit

Turn the wheel several revolutions at different steering angles. Sweep the fork through its full travel. If a tight spot appears, isolate the idler, axle stack, guide rings and motor meshes in turn before closing the plates again.

| Check | Static CAD reference | Your measurements |
| --- | --- | --- |
| Build ID, date and material batch | — | |
| Tread to each fork half | 0.50 mm | |
| Tread to fork cap | 0.95 mm | |
| Full tread envelope to each crown gear | 1.08 mm | |
| Tread to upper guide ring | 3.01 mm | |
| Radial runout and lateral wobble | Measure on the finished wheel | |
| Steering play and repeatability of index | Measure from both directions | |
| Thread engagement and rotating clearances | Check all seats | |

These distances describe selected pairs in one unloaded pose. They are too limited to establish a safe running clearance. Record the smallest observed gaps, deflection under load and any witness marks.

## Rolling check

With the module secure in an appropriate manual test fixture, mark the tread and the running surface. Roll straight for several complete wheel turns without slipping. Divide the measured travel by the turn count. Repeat in reverse at the same recorded load.

| Direction | Load | Turns | Travel (mm) | mm per turn | Observations |
| --- | --- | ---: | ---: | ---: | --- |
| Forward | | | | | |
| Reverse | | | | | |

Use the measured distance per turn in the [speed calculation](kinematics.md). Before any powered work, define a separate test procedure with guarding, limits and a reliable stop. Choose limits appropriate to your hardware and fixture.
