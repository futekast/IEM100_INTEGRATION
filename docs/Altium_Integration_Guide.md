# IEM100 - Altium Integration Guide

**Item number:** FSH04941  
**Scope:** 20-pin castellated SMT integration  
**Status:** Preliminary integration guidance

## 1. Library Contents

| Item | Identifier |
| --- | --- |
| Integrated library | `FUTEK_IEM100.IntLib` |
| Schematic component | `IEM100` |
| PCB footprint | `IEM100_CASTELLATED_20P` |
| 3D body identifier | `IEM100_MECHANICAL_V0` |
| Pin count | 20 |

The integrated library contains the schematic symbol, associated footprint and embedded nominal mechanical model. A separate STEP model is provided for MCAD use; it is not required for ordinary Altium component placement from the integrated library.

CAD-level installation and placement were checked with Altium Designer 26.12.2 and a separate Altium Designer 26.11.1 installation. This is not a guarantee of compatibility with every software version or configuration.

## 2. Install The Integrated Library

1. Download `FUTEK_IEM100.IntLib` from the approved release. Save it in a permanent local library directory.
2. Open Altium Designer and select **Preferences > Data Management > File-based Libraries**.
3. Select **Install**, browse to `FUTEK_IEM100.IntLib` and confirm the file selection.
4. Ensure the library is activated and select **OK**.
5. Open your schematic and the **Components** panel. Select `FUTEK_IEM100.IntLib` in the library selector.
6. Search for `IEM100`, place the component and assign an appropriate reference designator (for example, `U1`).

For a library update, remove or deactivate the obsolete installed copy before installing the new file. Review schematic/PCB updates before applying them to an existing design. Keep the same approved library release available when reopening the project.

## 3. Transfer The Component To The PCB

1. Add the schematic and PCB documents to your PCB project. Connect the IEM100 pins using the applicable FUTEK documentation.
2. From the schematic editor, select **Design > Update PCB Document** and review the Engineering Change Order (ECO).
3. Validate and execute the ECO. Confirm that the correct footprint transfers to the PCB and that each numbered pad receives the intended net.
4. Place the module at the required location and orientation. Verify the board cutout moves and rotates together with the footprint.
5. Inspect the 2D pad geometry, pin-one indicator, component outline and cutout. In 3D, inspect both sides and the mechanical envelope. A 3D rendering is a visual aid, not proof of solderability or dimensional compliance.
6. Define the actual host board stackup and board shape for your application.

If Altium reports a missing footprint, verify that the installed integrated library is activated and that the schematic component points to `IEM100_CASTELLATED_20P`. Do not substitute the footprint of a different module or library release.

## 4. Castellated Pin Assignment

![Top-view castellated pin assignment](images/iem100_pin_orientation.svg)

The drawing is viewed from the **top of the mounted module**. The first pad on the left edge nearest the marked corner is pin 1. Pin numbering proceeds down the left edge, across the bottom edge, up the right edge and across the top edge from right to left.

| Pin | Signal | Direction / function |
| ---: | --- | --- |
| 1 | RESET (active low) | Reset input |
| 2 | TMS | JTAG mode select input |
| 3 | RX | UART receive input; connect to host TX |
| 4 | TX | UART transmit output; connect to host RX |
| 5 | GND | Ground |
| 6 | −EXC | Sensor excitation return; internally connected to GND |
| 7 | −SIG | Negative sensor signal input |
| 8 | +EXC | Positive sensor excitation output (2.5 V nominal) |
| 9 | +SIG | Positive sensor signal input |
| 10 | VIN | Module supply input, 3–5 VDC |
| 11 | CS (active low) | SPI client select input |
| 12 | SCLK | SPI clock input from host |
| 13 | HICO | SPI Host-In Client-Out (MISO equivalent) |
| 14 | HOCI | SPI Host-Out Client-In (MOSI equivalent) |
| 15 | DRDY (active low) | Data-ready output |
| 16 | VDD | Digital supply rail, 2.5 V; consult FUTEK before loading or driving |
| 17 | NTRST (active low) | JTAG reset / boot-mode control input for debug and firmware download only |
| 18 | TDO | JTAG data output |
| 19 | TDI | JTAG data input |
| 20 | TCK | JTAG clock input |

Note: Obtain the current datasheet from the [official product page](https://www.futek.com/store/instruments/embedded-module/compact-strain-gauge-signal-conditioning-iem100) or FUTEK support. Connector pin numbers differ from castellated pin numbers; this table does not describe the board-to-board connector.

### Electrical Design Reminders

- Follow the current datasheet and communication guides for all voltage, timing, power supply and grounding requirements. VIN is not the digital logic voltage.
- The referenced datasheet specifies nominal 2.5 V UART logic and nominal 1.8 V SPI logic, with 3.3 V compatibility. Check the receiving host's input-high threshold; level translation may be necessary. Do not assume 5 V logic compatibility.
- UART RX/TX names are relative to the IEM100. Cross the signals at the host.
- For SPI, do not assert CS low until the module has completed boot, and do not assert CS low unless DRDY is low. DRDY returns high when the module enters a conversion state, not necessarily when data is read.
- Do not use the VDD pin as a general-purpose host supply without FUTEK approval.

## 5. Host PCB Cutout

The footprint includes a board cutout intended to accommodate the components mounted on the bottom side of the IEM100. A through-cutout is required for this configuration.

| Parameter | Nominal value |
| --- | ---: |
| Body size | 8.00 × 8.00 mm |
| Pitch | 1.333 mm |
| Cutout size | 7.239 × 7.239 mm |
| Cutout inside corner radius | 0.9365 mm |

Inspect the actual board cutout in the PCB editor and confirm that fabrication outputs contain the required routed opening. A mechanical layer annotation alone does not create a routed opening. The host PCB must provide the specified clearance around the underside components without removing the required copper lands or mechanical support.

See the [Mechanical Integration Guide](Mechanical_Integration_Guide.md) for the vertical clearance reference, host thickness and tolerance considerations.

## 6. PCB Clearance Rule For Castellated Pads

The host lands are close to the routed cutout by design. In a CAD test using the supplied footprint, the nominal pad-to-cutout distance was approximately **0.20 mm**. An ordinary 0.254 mm clearance rule therefore reported violations. A narrowly scoped **0.15 mm** rule was used successfully in that test. The 0.15 mm setting is a CAD integration example, not a universal fabrication capability or manufacturing tolerance. Obtain the PCB fabricator's approval for the required finished copper-to-routed-edge spacing, including process variation. If the fabricator cannot support the footprint, consult FUTEK before modifying it.

### Example: Classic PCB Rules And Constraints Editor

For a single IEM100 with reference designator `U1`:

1. Open the PCB editor and select **Design > Rules**. Under **Electrical > Clearance**, add a new clearance rule.
2. Name it `Clearance_IEM100_Cutout_U1`.
3. Set the first and second object scopes to **Custom Query** using the expressions below.

First object:

```text
IsPad And InComponent('U1')
```

Second object:

```text
IsBoardCutoutRegion And InComponent('U1')
```

4. Set the minimum clearance to **0.15 mm**, provided the fabricator supports it. The example CAD check used the simple clearance setting.
5. Use **Test Queries**. For the single-module example, the expected matches are 20 pads and one board cutout. If those counts differ, investigate before continuing.
6. In the rule priorities dialog, place the specific rule above the generic clearance rule. Leave the generic rule unchanged.
7. Inspect any enabled **Manufacturing > Board Outline Clearance** rules. Altium may apply the more restrictive of applicable electrical and board-outline clearances. Reconcile the cutout-edge setting only for the intended objects, where supported and approved; do not globally disable board-edge clearance checks.
8. Apply the rules, run a batch DRC and verify the actual measured clearance. Review all other reported violations normally.

Replace `U1` with the actual reference designator. For multiple modules, create or otherwise verify equivalent instance-specific scopes so unrelated pads or cutouts are not inadvertently exempted. Projects that use Altium's Constraint Manager instead of the classic editor must establish the equivalent scoped constraint and verify its effective behavior.

## 7. Pre-Fabrication Checks

- Verify all 20 pad/net assignments against the current IEM100 datasheet and your host schematic.
- Verify the host land pattern, copper-to-cutout distances, solder mask, stencil/paste apertures and fabrication tolerances with the PCB fabricator and assembly provider.
- Verify that the board cutout is present in the fabrication data with the required size and corner geometry. Review the generated fabrication files using an independent viewer.
- Check the space above and below the host PCB using the application's actual host thickness, worst-case dimensions and enclosure constraints.
- Run electrical, manufacturing, placement and applicable mechanical checks. A zero-violation report does not establish manufacturability or correct electrical operation.
- Build and inspect a physical assembly and validate the intended UART/SPI and sensor functions before production release.

## Disclaimer

The supplied 3D model represents nominal mechanical geometry and is intended for design integration purposes. Manufacturing, component, and assembly tolerances are not fully represented. Customers shall account for these tolerances when designing their host PCB and mechanical enclosure. Verify the CAD resources against the current FUTEK documentation and validate the completed design before production use.

## Related Resources

- [FUTEK - IEM100 product page](https://www.futek.com/store/instruments/embedded-module/compact-strain-gauge-signal-conditioning-iem100)
- [FUTEK - Mechanical Integration Guide](Mechanical_Integration_Guide.md)
- [Altium - Integrated Libraries](https://www.altium.com/documentation/altium-designer/components-libraries/file-based-libraries/integrated)
- [Altium - Defining the Board Shape](https://www.altium.com/documentation/altium-designer/pcb/defining-board-shape)
- [Altium - Copper clearance to board edges](https://www.altium.com/documentation/knowledge-base/altium-designer/set-clearance-on-copper-primitives-against-board-edges)
