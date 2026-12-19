# Multi-Office Network Simulation with GNS3 and MikroTik

Individual final project, Informatics Engineering, Universitas Negeri Surabaya (Semester 4, May to June 2026).

A simulated company network with a head office and two branch offices, built in GNS3 with MikroTik RouterOS virtual machines. Three core routers exchange routes with OSPF, one of them is the internet gateway and DNS server, and the offices are connected with NAT, port forwarding, VPN, and firewall rules. The web server in the head office is also published outside GNS3 through a Cloudflare Tunnel.

## Topology

![GNS3 topology](images/01-gns3-topology.jpg)

| Group | Nodes |
|---|---|
| OSPF core (light-blue circle) | R-1, R-2, R-3 |
| Head office | R-Pusat, PC-Pusat, Windows 10 node (web server) |
| Branch 1 | R-Cabang1, PC-Cabang1 |
| Branch 2 | R-Cabang2, PC-Cabang2 |
| Outside the company | PC-Public |

R-3 is the gateway to the internet and the DNS server for all offices.

## What was built

| # | Requirement | Status |
|---|---|---|
| 1 | Dynamic routing with OSPF between R-1, R-2, R-3 and the office routers | Implemented |
| 2 | Internet access for all offices through OSPF default route distribution and NAT | Implemented |
| 3 | R-3 as internet gateway and DNS server, with `kantorpusat.co.id` pointing to R-Pusat | Implemented |
| 4 | Office-to-office VPN between R-Cabang1 and R-Pusat | Implemented |
| 5 | Client-to-office VPN from a PC to R-Pusat | Implemented |
| 6 | Web server in the head office, reachable from PC-Public through port forwarding (dst-nat) | Implemented |
| 7 | Firewall filter on R-Pusat: ping allowed from branch PCs, blocked from PC-Public | Implemented |
| 8 | Web server published outside GNS3 through a Cloudflare Tunnel | Implemented |

Screenshots of the test results were not archived. The images in this repository document the topology and parts of the configuration. The test procedure is described in [docs/test-plan.md](docs/test-plan.md).

## Challenges

While building the network I ran into incorrect IP addressing, missing components in the topology, and ping failures between nodes. I worked through them by checking the addressing of each link and the routing between the offices, until the setup matched every requirement of the assignment.

## Addressing

The scheme follows the assignment. `X` and `Y` are student-specific digits.

| Link | Subnet |
|---|---|
| R-3 to PC-Public | 4.4.XY.0/24 |
| R-3 to R-Pusat | 3.3.XY.0/24 |
| R-3 to R-1 | 13.13.13.0/24 |
| R-3 to R-2 | 23.23.23.0/24 |
| R-1 to R-2 | 12.12.12.0/24 |
| R-1 to R-Cabang1 | 1.1.X.0/24 |
| R-2 to R-Cabang2 | 2.2.Y.0/24 |

The interface addresses of R-3 are shown in [images/03-r3-address-list.jpg](images/03-r3-address-list.jpg).

## Tools

- GNS3 2.2.54 on Windows
- VirtualBox VM templates for each node ([templates](images/02-gns3-virtualbox-templates.jpg))
- MikroTik RouterOS, configured with WinBox v5.20
- Cloudflare Tunnel

## Skills demonstrated

Computer networking, OSPF dynamic routing, NAT and port forwarding, DNS, site-to-site and client VPN, firewall filtering, network troubleshooting.

## Screenshots

| Image | What it shows |
|---|---|
| [01 Topology](images/01-gns3-topology.jpg) | The full GNS3 project with all nodes and links |
| [02 Templates](images/02-gns3-virtualbox-templates.jpg) | VirtualBox VM templates used as nodes |
| [03 R-3 addresses](images/03-r3-address-list.jpg) | Four interface addresses on R-3 |
| [04 OSPF instance](images/04-ospf-instance.jpg) | Default OSPF instance configuration |
| [05 Address](images/05-address-192-168-100-1.jpg) | Address `192.168.100.1/24` on ether2 of one router, with a DHCP client on ether1 |

## Repository structure

```
.
├── README.md
├── images/      screenshots
├── docs/        test plan
└── configs/     exported router configurations (optional)
```
