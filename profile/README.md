# Apsis Networking

We build Rust tools for experiments with satellite and terrestrial networks.
Use the propagation library to model a link, a routing daemon to exchange
reachability, or a transport runner to measure what reaches the receiver.

| Project | Start here |
| --- | --- |
| [ITU-Rust](https://github.com/Apsis-Networking/ITU-Rust) | Compute atmospheric attenuation with ITU-R propagation models. |
| [ospf-rust](https://github.com/Apsis-Networking/ospf-rust) | Run OSPF and inspect routing state. |
| [isis-rust](https://github.com/Apsis-Networking/isis-rust) | Experiment with IS-IS routing. |
| [bgp-rust](https://github.com/Apsis-Networking/bgp-rust) | Announce and withdraw IPv4 prefixes between lab peers. |
| [transport-rust](https://github.com/Apsis-Networking/transport-rust) | Measure a transfer across a change of network path. |

For a first experiment, run the loopback example in transport-rust. It uses
a temporary certificate and requires no administrator privileges.

[Contribute to a project](https://github.com/Apsis-Networking/.github/blob/develop/CONTRIBUTING.md)
