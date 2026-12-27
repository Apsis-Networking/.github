# Apsis Networking community files

The [organization profile](profile/README.md) lists our projects.
The [contribution guide](CONTRIBUTING.md) provides defaults.

## Private projects

These projects are works in progress. Repository access is limited to collaborators.

| Project | Status | Purpose |
| --- | --- | --- |
| [Apogee](https://github.com/Apsis-Networking/Apogee) | Private · WIP | Satellite network simulation and emulation |
| [Perigee](https://github.com/Apsis-Networking/Perigee) | Private · WIP | Programmable packet forwarding with P4 on Linux |

## Reusable Rust checks

Projects with committed Cargo.lock files can call
`Apsis-Networking/.github/.github/workflows/rust.yml@<commit SHA>` at the
job level. Grant only read access to contents. Set the boolean input
`loopback` to run `python3 tests/loopback.py` after building.
