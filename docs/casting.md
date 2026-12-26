# How we cast the tread around the hub

**Wheel design by Pat92fr** · [Mould in 3D](interactive/index.html#mould-3d) · [Mould renders](interactive/rm-next/gallery.html#mould) · [Wheel renders](interactive/rm-next/gallery.html#wheel)

T61 identifies our wheel design. The red PLA hub stays inside the finished wheel. Liquid polyurethane fills the gap around the hub and flows into twelve anchor slots. The two mould halves form the rounded running surface. The **white** tread in CAD represents VytaFlex 50, which Smooth-On describes as **off-white**.

## Before opening either container

Smooth-On specifies industrial use. Read the current [VytaFlex 50 product sheet](https://www.smooth-on.com/products/vytaflex-50/), [technical bulletin](https://www.smooth-on.com/tb/files/Vytaflex_Series_TB.pdf) and [safety data sheets for both parts](https://www.smooth-on.com/sds/10007860-10010183.pdf). Check the labels and [regional documents](https://www.smooth-on.com/documents/?doc=all) for your kit.

- **Part A contains a diisocyanate.** Inhalation can cause respiratory sensitisation or asthma. Its EU safety sheet also identifies suspected cancer risk. Part B can sensitise skin and harm aquatic life.
- Confirm the required training before use. In the EU, [REACH entry 74](https://eur-lex.europa.eu/eli/reg/2020/1149/oj/eng/pdf#page=4) requires training before industrial or professional use at or above 0.1% total diisocyanates by weight. Check the current Part A composition and the training applicable to pouring.
- Use effective ventilation and exposure controls, suitable chemical-resistant gloves, protective clothing, eye and face protection, and respiratory protection selected for the task under the safety sheets. Avoid aerosols and heating. Keep material out of drains. Plan spill control, first aid and disposal before mixing. Stop if these controls are unavailable.

## Manufacturer data for VytaFlex 50

| Property | Smooth-On guidance |
| --- | --- |
| Ratio of A to B | Equal parts by weight or equal parts by volume. Choose one method for both. |
| Working conditions | 23 °C and below 50% relative humidity. Keep moisture out. |
| Mixing | Stir B first. After combining, mix for at least 3 minutes, scraping the walls and bottom. |
| Pot life | 60 minutes at room temperature |
| Cure and demoulding | The product page lists 16 hours. The bulletin gives 16–24 hours at 23 °C before demoulding and warns against curing below 18 °C. |
| Cured hardness | Shore A 50 |

These figures describe the compound. We have driven the module with this wheel under power. Our endurance test is ongoing.

## Size the trial pour

The unloaded tread solid `I091` occupies **16.54 mL**, including the anchors. This is the volume of the finished shape. The two measuring cups in the tooling layout have a nominal mark of 12.405 mL each, or 24.81 mL combined. That allows 50% over the CAD volume for a trial. Use this allowance as a starting point. The amount left in the cup, lost at the joint or trimmed as flash depends on the pour.

Use verified measuring equipment. Record the quantities dispensed and the amount left over. A printed mark alone does not establish accuracy.

## Prepare the V4 tooling

V4 identifies this set of wheel tooling. For **both the base and upper ring**, we use either PolySmooth smoothed with isopropyl alcohol or plain PLA with a coat of wax. On our build, the smoothed surface or the wax coat is enough to release the wheel. We use no separate release agent. This is our workshop experience for these two finishes. Smooth-On’s general guidance for other surfaces is in the [technical bulletin](https://www.smooth-on.com/tb/files/Vytaflex_Series_TB.pdf).

[Files and orientations](../cad/README.md#wheel-and-v4-tooling) · [Mould parts list](parts.md#one-open-mould)

[![Exploded mould showing the locator, finished wheel, upper ring, clamping washer and five knurled nuts](interactive/rm-next/cad-mould-stack.png)](interactive/index.html#mould-3d)

*The exploded view shows the finished wheel. The removable mould is turquoise in CAD and red in the workshop photographs. Start with the bare hub. Dimensions below are in millimetres.*

1. **Check both fits.** Test the hub on the [locator gauge](../cad/wheel/Locator-gauge.stl) and separately on the actual drive sleeve. The mould locator measures 11.86 across flats and Ø8.745 at the pilot. This allows 0.30 per face and radially. The drive sleeve has zero nominal clearance.
2. **Dry-fit the fasteners.** Four screws lie on a 52 × 52 mm square and the fifth runs through the centre. The base has Ø2.7 mm holes for the M3 screws. These are smaller than the screw major diameter. Verify engagement and the assembly method on a sample before applying force. The ring has Ø3.3 mm corner clearance holes.
3. **Check the tooling finish.** Follow the safety and drying instructions for the chosen finish and check release on a sample of your printed material. Keep wax and any release agent off the hub and out of all twelve anchors. Check the joint for leaks.
4. **Seat the hub.** Place the five M3 × 25 socket screws through the base from below. Turn the hub over from its STL orientation so the **square recess faces down** and the **round opening faces up**. Check it sits flat on the base.
5. **Close the joint.** Set the upper ring on the base with the wider cavity edge at the joint. The two pairs of grip tabs point at right angles. Fit the Ø20 × 3 washer under the central knurled nut. Install the four corner nuts. Tighten gradually and evenly. Keep the annulus and all twelve anchor passages open.

## Trial pour and inspection

On a level, dry work surface, prepare the material as directed above. Pour steadily into one point of the annulus and let the liquid flow around the hub. Watch the anchor slots fill. Keep the hub bore clear. Check for leakage and avoid moving the mould during cure.

After the manufacturer’s demoulding interval, check the cure before releasing the clamps. Remove the nuts and washer, lift the upper ring using its tabs and ease the wheel off the locator. Avoid pulling on the tread to release a stuck hub. Record the batch, temperature, humidity, mix time and demoulding time.

| Inspect | Nominal target or observation |
| --- | --- |
| Anchor fill | Twelve filled anchors, flush on both faces. Look for voids, tears or separation. |
| Running surface | Ø49.625 mm at the centre, Ø47.125 mm at both edges. Check for bubbles, flash and eccentricity. |
| Width | 15.24 mm, with clean faces where the sleeves seat |
| Hub interface | 12.46 mm square and Ø9.345 mm pilot. Check for contamination or distortion. |

Set aside any wheel with incomplete cure, loose tread or damaged anchors. Check runout, retention and loaded rolling distance on the finished assembly. Use the [rolling check](assembly.md#rolling-check) to record how far your wheel travels per turn.

[Continue to axle and fork assembly](assembly.md)
