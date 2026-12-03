# IEM100 Integration Resources

The FUTEK IEM100 is an ultra-miniature mV/V to SPI/UART digital interface module for strain-gauge-based sensors, providing sensor excitation, signal conditioning, and digital communication with a host system.

This repository provides CAD resources and integration guidance for engineers designing the IEM100 into a host PCB using its 20-pin castellated surface-mount interface.

---

## Features

- Altium integrated library with schematic symbol, PCB footprint, and embedded 3D model
- Standalone STEP model for mechanical integration and enclosure design
- Integrated host PCB cutout geometry
- Pin assignments and orientation reference
- Host PCB clearance and design-rule guidance
- Mechanical clearance, tolerance, and assembly considerations

---

## Supported Devices

### IEM100

- IEM100 / FSH04941

The supplied footprint supports the 20-pin castellated mounting configuration only. The board-to-board connector is represented in the mechanical model for clearance checking; its mating interface is not covered by this footprint.

---

## Integration Resources

| Resource | Description |
| --- | --- |
| [Altium Integrated Library](hardware/altium/FUTEK_IEM100.IntLib) | Schematic symbol, castellated PCB footprint, and embedded 3D model |
| [STEP Model](hardware/mechanical/FUTEK_IEM100_MECHANICAL_V0.step) | Nominal mechanical model for MCAD integration |
| [Altium Integration Guide](docs/Altium_Integration_Guide.md) | Library installation, pin assignments, and host PCB design rules |
| [Mechanical Integration Guide](docs/Mechanical_Integration_Guide.md) | Cutout geometry, clearance requirements, tolerances, and assembly considerations |
| [Release Notes](https://github.com/futekast/IEM100_INTEGRATION/releases) | Release history and revision information |

---

## Mechanical Integration

![IEM100 castellated pin orientation (top view)](docs/images/iem100_pin_orientation.svg)

| Parameter | Value |
| --- | ---: |
| Module body (nominal) | 8.00 × 8.00 mm |
| Pin count | 20 (5 per side) |
| Pin pitch (nominal) | 1.333 mm |
| Host PCB cutout (nominal) | 7.239 × 7.239 mm |
| Cutout inside corner radius (nominal) | 0.9365 mm |
| Recommended minimum upper clearance | 2.10 mm |
| Recommended minimum lower clearance | 1.00 mm |

Upper and lower clearance values are preliminary design reservations measured from the top surface of the host PCB. They do not represent the physical module thickness or a guaranteed maximum assembled height.

Host PCB thickness is application-dependent. Allow for bottom-side component protrusion when using thin host PCBs. Refer to the [Mechanical Integration Guide](docs/Mechanical_Integration_Guide.md) for mounting details.

---

## Usage

1. Download the integration resources from [Releases](https://github.com/futekast/IEM100_INTEGRATION/releases), or obtain the approved files from FUTEK
2. Install `FUTEK_IEM100.IntLib` in Altium Designer under **Preferences > Data Management > File-based Libraries**
3. Select `IEM100` from the installed library and place it on your schematic
4. Transfer the component to the host PCB using the schematic-to-PCB update process
5. Verify the pin assignments, host PCB cutout, clearance rules, and mechanical envelope
6. Review the design with your PCB fabricator and assembly provider, and validate a physical prototype before production

---

## Notes

- The integration resources are preliminary and have undergone CAD-level verification in Altium Designer 26.12.2 and 26.11.1
- Physical assembly, solder-joint quality, assembly yield, and application-specific performance must be verified before production
- For UART communication, connect module RX to host TX and module TX to host RX
- Verify SPI logic levels and host input thresholds independently of the module supply voltage
- Refer to the current IEM100 datasheet and applicable FUTEK communication documentation for electrical limits and interface requirements
- The supplied model is intended for mechanical integration and does not represent the internal electrical construction of the IEM100

### Mechanical Model Disclaimer

The supplied 3D model represents nominal mechanical geometry and is intended for design integration purposes. Manufacturing, component, and assembly tolerances are not fully represented. Customers shall account for these tolerances when designing their host PCB and mechanical enclosure.

The CAD resources and integration guidance do not replace the current product datasheet, applicable interface documentation, a fabricator-approved PCB design, or physical assembly validation.

---

## Product Information And Support

- [IEM100 Product Page](https://www.futek.com/store/instruments/embedded-module/compact-strain-gauge-signal-conditioning-iem100)
- [FUTEK Website](https://www.futek.com)


---

## License

The integration resources made available under the MIT License are provided as described in the [LICENSE](LICENSE) file.

This repository contains customer-facing CAD resources and integration documentation only. The underlying electrical design, internal schematics, PCB routing, firmware, and manufacturing data of the IEM100 are proprietary and are not distributed in this repository. The MIT License does not grant rights to those undistributed materials or to FUTEK trademarks.

Copyright (c) 2026 FUTEK Advanced Sensor Technology, Inc.
