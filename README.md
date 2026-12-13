# robotics

Lathonia Robotics: sector workspace, open projects and tools.

| | |
|---|---|
| Sector | Robotics |
| Kind | sector |
| Default project type | `robotics-machine` |
| Risk tier | high |
| Physical impact | yes |

## Systems in this repository

- `robotics.vegetation-machine`: Vegetation maintenance machine
- `robotics.fleet`: Fleet and vehicles

## What every pull request here must pass

- Simulation passes (robotics-machine)
- Environmental assessment (robotics-machine)
- Energy requirements within capacity (iot-device)
- Security review (iot-device)
- CAD models open and match the drawing register (hardware)
- Fits the Digital Twin (dimensions (hardware)
- Bill of materials and cost estimate (hardware)
- Test results attached (hardware)
- Return-to-safe-state plan (hardware)
- Independent safety review (hardware)
- Management approval to merge into the official line (hardware)
- Format and lint (software)
- Tests (software)
- Build (software)
- CodeQL code scanning has no high alerts (software)
- Signed commits (any)
- Secret scanning push protection (any)
- Code owner approval (any)
- No new vulnerable or disallowed dependencies (any)
- Sector maintainer approval (any)

Sectors affected through the dependency graph add their own approvals and checks. The **Lathonia gate**
check on each pull request lists exactly what is still missing.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Security problems go to
[private vulnerability reporting](https://github.com/lathoniagroup/robotics/security/advisories/new), never to an issue.
