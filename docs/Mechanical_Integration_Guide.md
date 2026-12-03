# IEM100 - Mechanical Integration Guide

**Item number:** FSH04941  
**Scope:** 20-pin castellated SMT integration  
**Status:** Preliminary mechanical integration guidance

## 1. Mounting Concept

The IEM100 module has components on both PCB surfaces. In the castellated mounting configuration, its edge terminations solder to matching lands on the top of the host PCB. A routed through-cutout in the host provides space for the components on the bottom of the IEM100, including its board-to-board connector.

The module is supported at the perimeter; the cutout is not intended to accept the entire 8 mm × 8 mm module body. The separate board-to-board connector is not used as a mating interface in this mounting configuration. The supplied model includes its physical envelope for clearance checking.

![Illustrative mechanical cross-section](images/iem100_mounting_section.svg)

## 2. Nominal Geometry And Clearance Recommendations

All values are in millimeters.

| Parameter | Value | Basis / interpretation |
| --- | ---: | --- |
| Module body | 8.00 × 8.00 | Nominal plan-view envelope |
| Castellated terminal count | 20 | Five on each side |
| Castellated terminal pitch | 1.333 | Nominal center-to-center spacing |
| Host PCB through-cutout | 7.239 × 7.239 | Nominal opening, centered under module |
| Cutout inside corner radius | 0.9365 | Nominal rounded-corner geometry |
| Upper clearance | 2.10 min. | Recommended unobstructed region above host PCB top surface |
| Lower clearance | 1.00 min. | Recommended unobstructed region below host PCB top surface, in the cutout area |
| Host PCB thickness | Application-dependent | Select based on host PCB design and mechanical requirements |

These integration dimensions are preliminary. They describe the CAD footprint and proposed clearance reservations; they are not a complete toleranced fabrication or assembly specification. Confirm the actual tolerances before releasing the host board. Use the current FUTEK datasheet for product dimensions and specifications.

The nominal straight-edge perimeter support width implied by the body and cutout dimensions is `(8.00 − 7.239) / 2 = 0.3805 mm` per side. This is a geometrical difference, **not** the finished solder-joint overlap or guaranteed minimum bearing width. Routed corner geometry, copper placement, solder joints and manufacturing variation must be evaluated separately.

## 3. Vertical Reference And Host Board Thickness

Use the **top surface of the host PCB** as the integration reference plane (`Z = 0` in the diagram). Positive Z is above that surface; negative Z is below it.

The preliminary minimum reservations are 2.10 mm above and 1.00 mm below the host top reference, for a combined 3.10 mm reserved vertical envelope. The 3.10 mm value is a planning envelope, not the nominal physical height of the IEM100. It does not include any additional enclosure safety margin required by the application.

The host board does not need to have a particular layer count or stackup for the model to be placed. Its thickness affects the position of the host bottom surface relative to the underside components. A thinner host may allow components to extend past that surface. Protrusion alone is not a defect if sufficient mechanical clearance is provided.

For a simplified planning calculation, if the reserved lower depth is `D = 1.00 mm` and the minimum finished host PCB thickness is `T`, the portion of the reserved depth extending below the host PCB is:

```text
Reserved protrusion below host PCB = max(0, D − T)
```

| Illustrative host thickness | Reserved depth extending below host PCB |
| ---: | ---: |
| 0.40 mm | 0.60 mm |
| 0.80 mm | 0.20 mm |
| 1.00 mm | 0.00 mm |
| 1.60 mm | 0.00 mm |

This table uses nominal example values only. Use minimum finished thickness, worst-case installed dimensions and additional required enclosure clearance in the final design. Even if the reserved depth fits inside the host thickness, the routed opening remains necessary. Do not interpret the zero entries as a guaranteed non-protrusion condition or as approval of the assembly process.

## 4. Mechanical CAD Model

File: [`FUTEK_IEM100_MECHANICAL_V0.step`](../hardware/mechanical/FUTEK_IEM100_MECHANICAL_V0.step)

The STEP file is a nominal representation intended to assist placement, mechanical packaging and interference assessment. It contains representative exterior component geometry and castellated terminations. It is not intended to reproduce the IEM100 electrical design, PCB routing, layer stackup or manufacturing details.

When importing the standalone STEP model into MCAD, establish the mounting reference using the module's actual soldering interface and the intended assembled standoff. Do not assume the STEP file's native Z origin is identical to the host PCB top reference in every CAD tool. If using the Altium integrated library, retain the supplied model placement settings unless a reviewed correction is required.

Use exact CAD face/edge measurements and an orthographic view for dimensional checks. A perspective view, rendering artifact, nominal component shape or apparent small gap in the 3D display is not evidence by itself of a mechanical interference, acceptable solder joint or tolerance compliance.

## 5. PCB Fabrication And Assembly Considerations

Review the complete assembly with the host PCB fabricator and contract manufacturer before release:

- Confirm the routed cutout width, length, corner radius, position and dimensional tolerance. Consider router diameter, tool compensation and cutout registration to copper.
- Confirm the host copper-land dimensions, copper-to-routed-edge spacing, solder mask openings and stencil/paste design. The nominal cutout geometry is not a guarantee of finished land overlap.
- Include PCB dimensional variation, module component tolerances, placement accuracy, solder-joint standoff, warpage and assembly-process variation in the tolerance analysis. Allow for enclosure tolerances and electrical isolation from nearby conductive parts.
- Establish a suitable SMT assembly and reflow process with the assembly provider and current FUTEK handling/assembly requirements. Do not infer a qualified reflow profile, stencil specification or assembly yield from the CAD footprint. Inspect the physical joints and confirm that the bottom components do not contact the routed edges or adjacent structures.

## 6. Physical Validation Before Production

1. Compare the supplied CAD geometry with the current FUTEK datasheet and a representative physical module.
2. Confirm that the bottom-side component envelopes, including the connector, clear the actual routed opening with manufacturing and placement tolerances applied.
3. Check copper land overlap, solder mask, stencil geometry and minimum finished copper-to-edge distance with the fabrication and assembly providers.
4. Assemble a representative host-board prototype. Inspect castellated solder joints and check for bridging, insufficient wetting, component interference and board seating issues.
5. Verify installed heights and mechanical clearance on the actual assembly. Perform electrical and functional testing under representative application conditions.

CAD-level validation is useful for finding design errors but does not replace physical verification or production qualification.

## Disclaimer

The supplied 3D model represents nominal mechanical geometry and is intended for design integration purposes. Manufacturing, component, and assembly tolerances are not fully represented. Customers shall account for these tolerances when designing their host PCB and mechanical enclosure.

The customer is responsible for verifying the mechanical integration, PCB fabrication, assembly process and application-specific requirements using the current FUTEK documentation and representative physical hardware. Contact FUTEK for clarification before changing the recommended mounting geometry.

## Related Resources

- [IEM100 product page](https://www.futek.com/store/instruments/embedded-module/compact-strain-gauge-signal-conditioning-iem100)
- [Altium Integration Guide](Altium_Integration_Guide.md)
