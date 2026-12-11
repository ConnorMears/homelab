# Homelab

A small home lab I'm building for hands-on security and networking practice:
Proxmox virtualization, segmented networking, and exercises that support my
CCDC team prep and coursework at Missouri State University.

**Status:** In progress. Proxmox VE install underway.

## Goals
- Practice building and hardening Linux and Windows systems
- Run AD domain and attack/defend labs
- Add monitoring (Wazuh or Security Onion) and a dedicated firewall (OPNsense/pfSense)
- Document everything so each build is reproducible

## Hardware
| Device | Role | Specs |
|---|---|---|
| Dell OptiPlex 3060 Micro | Proxmox host | i3-8100T, 8 GB RAM, 128 GB SSD |
| Dell OptiPlex 5040 | Spare / future node | |
| Cisco WS-C2960-24TT-L | Managed switch | 24x 10/100, 2x uplink |
| Netgear Nighthawk XR500 | Lab router | |
| Tecmojo 12U open-frame rack | Housing | 2 shelves |

## Network (overview)
Brightspeed ISP router → Netgear XR500 → Cisco 2960 → OptiPlex

See [network design](docs/02-network.md) for the diagram and IP plan.

## Docs
1. [Hardware](docs/01-hardware.md)
2. [Network](docs/02-network.md)
3. [Proxmox install](docs/03-proxmox-install.md)
4. [VM builds](docs/04-vm-builds.md)
5. [Security](docs/05-security.md)
6. [Troubleshooting](docs/troubleshooting.md)

## Changelog
See [CHANGELOG.md](CHANGELOG.md).