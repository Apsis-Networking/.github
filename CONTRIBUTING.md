# Contributing to Apsis Networking

Open a focused pull request against `develop`. Start with the repository's
guide and specification. Describe the observable behavior, add a failing
test, then include the fix and the exact checks you ran. Keep privileged
network tests separate from ordinary unit tests.

Use the project's pinned Rust toolchain. Run formatting, Clippy with warnings
denied, and the project's test suite. For benchmark changes include the
topology, hardware, software revisions and reproducible commands. Run trials
in isolation and verify the measurements before reporting them.

## Licensing and releases

Contribute under the receiving project's existing license. Check its
manifest and license files before reusing code across projects.

Maintainers review changes on `develop`. For releases, follow the project's
release guide, use semantic versions and tag the reviewed release commit
as `vMAJOR.MINOR.PATCH`. A development push does not authorize publication.
