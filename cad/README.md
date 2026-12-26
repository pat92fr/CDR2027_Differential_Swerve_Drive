# CAD files

[Project overview](../README.md) · [Parts list](../docs/parts.md) · [Wheel and mould guide](../docs/casting.md)

This design reference includes one complete 64/16 module in STEP. Download the [individual STEP and STL files](Swerve-64-16-parts.zip) with the [bill of materials](parts/BOM.csv). The archive includes 19 printable designs for 22 pieces, plus fabrication, hardware reference and tooling files.

Use **millimetres** for every file. STEP carries units. Select millimetres explicitly when importing STL.

## Module

[Module-Swerve-64-16.step](Module-Swerve-64-16.step) is the dimensional reference for the complete 64/16 mechanism. Import it as an assembly and keep the component names and colours. The assembly measures 112.9 × 80 × 88.3 mm in the saved pose. The centre of the wheel is the origin. In the saved pose, the axle lies along X with the pinned bevel pinion on +X. The fork turns about Z.

Each `I` label identifies an occurrence. Each `P` label identifies a part definition. For example, `I003`, `I005`, `I034` and `I035` use the same `P003` bearing. Some viewers show only the definition name. Use the [parts list](../docs/parts.md) and [section views](../docs/interactive/rm-next/gallery.html#sections) to identify the location.

To extract a custom part, select its definition in the assembly tree and export that part alone at unit scale. Keep both fork halves, both sleeves and the two 21-tooth pinions distinct. Check the mating features against the assembly before making parts.

The STEP holds a fixed pose without joints or parameter history. Where the part names mention plain bearings, the PLA guide rings provide the sliding surfaces. The centred clearance is 0.10 mm per side at each [guide interface](../docs/assembly.md#4-close-the-plates-and-align-the-pivot). The model simplifies threads and bearing internals. Verify tapped depths, fits and the actual hardware against supplier drawings and samples.

## Wheel and V4 tooling

**T61** identifies the wheel design and **V4** identifies the tooling. The orientations here describe the supplied geometry. Choose print orientation and layer height for your process. See [what we use](../docs/parts.md#what-we-use) for the team’s material, wall and infill choices.

| File | Use | Orientation or size check |
| --- | --- | --- |
| [T61-hub.step](wheel/T61-hub.step) | Solid model of the red PLA hub | Square socket towards −Z, with the wheel centre at the origin |
| [T61-hub.stl](wheel/T61-hub.stl) | Mesh of the same hub | Square socket **up** in the mesh. Flip it **down** onto the mould locator. Width 15.24 mm |
| [Mould-base.stl](wheel/Mould-base.stl) | Lower cavity and integral locator | 86 × 62 mm footprint including tabs. Locator projects up |
| [Mould-upper-ring.stl](wheel/Mould-upper-ring.stl) | Open upper cavity | 62 × 86 mm footprint. Wider cavity opening meets the base |
| [Clamping-washer.step](wheel/Clamping-washer.step) | Holds the hub against the base | Ø20 outside, Ø3.4 bore, 3 mm thick |
| [Locator-gauge.stl](wheel/Locator-gauge.stl) | Separate fit gauge for the hub | Ø26 base. Test the square and pilot before making the full mould |

The meshes use separate bed origins. For a virtual dry fit with the joint at Z = 0, centre the files on the same axis, lower the base mesh by 13.62 mm, leave the ring at Z = 0 and use the hub STEP as supplied. Place the washer underside at Z = 7.62 mm. The gauge stays out of the assembly.

## File checks

The assembly reopened in Open CASCADE with one root, 41 distinct component definitions, 91 occurrences and 101 positioned solids. Component geometry, placements and colours were preserved during English labelling. The standalone hub uses the same geometry as `I001` after reorientation. The white tread is `I091`.

The individual base, ring and hub meshes match the parts on the V4 layout after placement. Each supplied STL is a closed mesh. Check the [hub and sleeve fit](../docs/assembly.md#1-check-the-hub-and-axle-before-casting) on your own parts before pouring the tread.
