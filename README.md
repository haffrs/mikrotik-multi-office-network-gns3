# Multi-Office Network Simulation with GNS3 and MikroTik

Individual final project, Informatics Engineering, Universitas Negeri Surabaya (Semester 4, 2026).

A simulated company network with a head office and two branch offices, built in GNS3 with MikroTik RouterOS virtual machines. The core routers exchange routes with OSPF, one router acts as the internet gateway and DNS server, and the offices are connected with NAT, port forwarding, VPN, and firewall rules.

## Topology

![GNS3 topology](images/01-gns3-topology.jpg)

| Group | Nodes |
|---|---|
| OSPF core (light-blue circle) | R-1, R-2, R-3 |
| Head office | R-Pusat, PC-Pusat, Windows 10 node (server) |
| Branch 1 | R-Cabang1, PC-Cabang1 |
| Branch 2 | R-Cabang2, PC-Cabang2 |
| Outside the company | PC-Public |

R-3 is the gateway to the internet and the DNS server for all offices.

## Requirements

The assignment asks for the following. The last column lists the evidence currently in this repository.

| # | Requirement | Evidence |
|---|---|---|
| 1 | Dynamic routing with OSPF between R-1, R-2, R-3 and the office routers | [OSPF instance](images/04-ospf-instance.jpg) |
| 2 | Internet access for all offices via default route distribution (OSPF) and NAT | To add |
| 3 | R-3 as internet gateway and DNS server; domain `kantorpusat.co.id` points to R-Pusat | To add |
| 4 | Office-to-office VPN between R-Cabang1 and R-Pusat | To add |
| 5 | Client-to-office VPN from a PC to R-Pusat | To add |
| 6 | Web server in the head office, reachable from the public PC through port forwarding (dst-nat) | To add |
| 7 | Firewall filter on R-Pusat: ping allowed from branch PCs, blocked from PC-Public | To add |
| 8 | Web server published outside GNS3 through a Cloudflare Tunnel | To add |

## Addressing

The scheme follows the assignment. `X` and `Y` are student-specific digits. In this build the R-3 address list shows `XY = 70`.

| Link | Subnet | Source |
|---|---|---|
| R-3 to PC-Public | 4.4.XY.0/24 | Assignment, R-3 ether1 = 4.4.70.3/24 |
| R-3 to R-Pusat | 3.3.XY.0/24 | Assignment, R-3 ether2 = 3.3.70.3/24 |
| R-3 to R-1 | 13.13.13.0/24 | Assignment, R-3 ether3 = 13.13.13.3/24 |
| R-3 to R-2 | 23.23.23.0/24 | Assignment, R-3 ether4 = 23.23.23.3/24 |
| R-1 to R-2 | 12.12.12.0/24 | Assignment |
| R-1 to R-Cabang1 | 1.1.X.0/24 | Assignment |
| R-2 to R-Cabang2 | 2.2.Y.0/24 | Assignment |

See [R-3 address list](images/03-r3-address-list.jpg).

## Tools

- GNS3 2.2.54 on Windows
- VirtualBox VM templates for each node (see [templates](images/02-gns3-virtualbox-templates.jpg)): PC, PC-Cabang1, PC-Cabang2, PC-Public, PC-Pusat, R-1, R-2, R-3, R-Cabang1, R-Cabang2, R-Pusat, RouterOS, Windows 10
- MikroTik RouterOS, configured with WinBox v5.20
- Cloudflare Tunnel (publishing the web server)

## Screenshots

| Image | What it shows |
|---|---|
| [01 Topology](images/01-gns3-topology.jpg) | The full GNS3 project with all nodes and links |
| [02 Templates](images/02-gns3-virtualbox-templates.jpg) | VirtualBox VM templates used as nodes |
| [03 R-3 addresses](images/03-r3-address-list.jpg) | Four interface addresses on R-3 |
| [04 OSPF instance](images/04-ospf-instance.jpg) | Default OSPF instance: connected routes redistributed as type 1, `ospf-in` and `ospf-out` filters |
| [05 Address](images/05-address-192-168-100-1.jpg) | Address `192.168.100.1/24` on ether2 of one router, with a DHCP client on ether1 |

## Test results

Planned tests and their status are in [docs/test-results.md](docs/test-results.md).

## Repository structure

```
.
├── README.md
├── images/      screenshots
├── docs/        test plan and results
└── configs/     exported router configurations
```
