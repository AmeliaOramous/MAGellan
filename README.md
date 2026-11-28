# MAGellan

A modular, parametric HF magnetic loop antenna built using PVC, copper tape and 3D-printed components.

**Status:** Experimental prototype, November 2026. Target coverage 40–10 m and 25 W transmit power; neither is verified.

## Documentation
- [Design specification](docs/design-specification.md)
- [Design decisions](docs/design-decisions.md)
- [Bill of materials](docs/bill-of-materials.csv)
- [Fusion parameters](cad/parameters.csv)
- [Build checklist](docs/build-checklist.md)
- [Test plan and log](testing/test-log.md)

## Roadmap
V1: manual tuning, portable loop and optional stand. V2: motorized azimuth, heading sensing, grid-based aiming and remote tuning.

## Safety
High RF voltage can occur at the tuning capacitor even at modest power. Verify capacitor ratings, insulation, RF exposure and mechanical stability before transmitting. Keep people away from energized components. Begin with receive and NanoVNA tests.

CAD and printable files will be added as they are exported. License selection is pending.
