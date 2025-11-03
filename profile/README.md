# AetherNet - AS215207

Welcome to the Aether!

AetherNet (AS215207) is a IPv6-only hobby network co-operated by [Violet](https://violet.sh) and [Henrik](https://henrikvt.com).

Our website which contains more information about our virtual PoPs, prefixes, BGP communities, and peering policy can be found here: https://as215207.net

## Infrastructure

Our network is powered by a series of virtualized routers that run NixOS for the base operating system and BIRDv2 to speak BGP. We also use Pathvector to simplify BIRD configuration, 
although that may be subject to change in the future.

All infrastructure code is publicly available: https://github.com/aethersh/infra

## Other projects

### [Algae](https://github.com/aethersh/algae)

Algae is a simple, self-contained looking glass application written in Go. It's designed for networks like ours that are IPv6 only and utilize BIRD.
