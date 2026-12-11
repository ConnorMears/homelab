# Network Design

```mermaid
flowchart LR
    ISP[Brightspeed ISP router] --> NG[Netgear XR500<br/>lab router / NAT]
    NG --> SW[Cisco 2960-24TT-L]
    SW --> PVE[OptiPlex 3060 Micro<br/>Proxmox VE 9.3]
    PVE --> VMs[VMs]
```

## Why this design
Putting my own router behind the ISP router isolates lab traffic from the
rest of the house and gives me full control over firewall rules, DHCP, and
subnets.

## IP plan
| Network | Subnet | Gateway | Purpose |
|---|---|---|---|
| Lab LAN | 192.168.x.0/24 | 192.168.x.1 | Management + hosts |

| Host | IP | Role |
|---|---|---|
| Proxmox host | 192.168.x.x | Hypervisor |