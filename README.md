# Static vs dynamic routing in Cisco Packet Tracer

Two labs on the same topology: first one-way static routing, then OSPF on the
same network. The point was to see how identical hardware and addressing behave
when routes are written by hand and when a routing protocol computes them.

## Topology

Three routers in a ring, connected over multimode fiber. Each router serves
one LAN with a single laptop.

| Link | Network | Interfaces |
|---|---|---|
| R0 — R1 | 172.16.0.0/16 | 172.16.0.1 / 172.16.0.2 |
| R0 — R2 | 172.17.0.0/16 | 172.17.0.1 / 172.17.0.2 |
| R1 — R2 | 172.18.0.0/16 | 172.18.0.2 / 172.18.0.1 |

| LAN | Network | Gateway | Host |
|---|---|---|---|
| R0 | 192.168.1.0/24 | 192.168.1.1 | Laptop0 — 192.168.1.100 |
| R1 | 192.168.2.0/24 | 192.168.2.1 | Laptop1 — 192.168.2.100 |
| R2 | 192.168.3.0/24 | 192.168.3.1 | Laptop2 — 192.168.3.100 |

## Part 1 — static routing, one direction only

Six static routes, each router pointing every remote network at a single
neighbour, so traffic can only travel clockwise around the ring:
R0 → R2 → R1 → R0.
Traceroute from Laptop0 to 192.168.2.100 proves it: the packet crosses three
routers (R0 → R2 → R1) even though a direct R0–R1 link exists.

## Part 2 — OSPF

Static routes removed, OSPF (process 1, area 0) enabled on all three routers.
The same traceroute now takes the direct link: two routers instead of three.

The static routes had to be removed first, because a static route has
administrative distance 1 against OSPF's 110 — leaving them in place would make
the lab look correct while OSPF did nothing.

## Files

- `static-routing.pkt` — part 1
- `dynamic-ospf.pkt` — part 2
- `topology-static.png`, `topology-dynamic.png` — screenshots
