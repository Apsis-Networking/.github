# Apsis Networking community files

The [organization profile](profile/README.md) lists public projects.
The [contribution guide](CONTRIBUTING.md) provides defaults.

Projects with committed Cargo.lock files can call
`Apsis-Networking/.github/.github/workflows/rust.yml@<commit SHA>` at the
job level. Grant only read access to contents. Set the boolean input
`loopback` to run `python3 tests/loopback.py` after building.
