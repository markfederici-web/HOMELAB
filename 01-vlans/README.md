# Lab 01: VLANs and Inter-VLAN Routing

**Date:** December 31, 2026
**Tool:** Cisco Packet Tracer (virtual home lab)

## Summary

I built a small network with two departments, Sales and IT, on separate VLANs across two switches. A single router carries traffic between them using a "router-on-a-stick" design. I tested that the two networks could reach each other, then broke the connection on purpose and restored it.

## Topology

![Network topology](topology.png)

| From | To | Link type |
|---|---|---|
| R1 G0/0 | SW1 G0/1 | 802.1Q trunk |
| SW1 G0/2 | SW2 G0/1 | 802.1Q trunk |
| PC1 | SW1 F0/1 | Access, VLAN 10 |
| PC2 | SW2 F0/1 | Access, VLAN 20 |

**Devices:** one Cisco 2911 router, two Cisco 2960 switches, two PCs

## Addressing

| Device | VLAN | IP address | Gateway |
|---|---|---|---|
| R1 G0/0.10 | 10 (SALES) | 192.168.10.1/24 | n/a |
| R1 G0/0.20 | 20 (IT) | 192.168.20.1/24 | n/a |
| PC1 | 10 (SALES) | 192.168.10.10/24 | 192.168.10.1 |
| PC2 | 20 (IT) | 192.168.20.10/24 | 192.168.20.1 |

## What I configured

- Created and named VLANs 10 and 20 on both switches
- Assigned the PC ports to their VLANs as access ports
- Set up trunk links between the switches and up to the router
- Created a router subinterface for each VLAN with 802.1Q tagging, to act as that VLAN's gateway

## Testing

From PC1, I ran `ping 192.168.20.10` and received replies from PC2. The PCs are on different VLANs, so this traffic had to pass through the router.

## Break and fix

- **Break:** I shut down G0/0 on the router. Both VLAN gateways depend on that one interface, so PC1 could no longer reach PC2.
- **Check:** `show ip interface brief` on the router shows the state of the interface and its subinterfaces.
- **Fix:** I ran `no shutdown` on G0/0, and the connection came back.

## What I learned

- Devices on different VLANs can't communicate without something to route between them, even when they share the same switches.
- A trunk carries traffic for several VLANs over one cable by tagging it.
- With this design, one router link is a single point of failure for all traffic between VLANs.

## Skills

VLANs, 802.1Q trunking, inter-VLAN routing, IPv4 addressing, Cisco IOS command line, troubleshooting

## Files

| File | Contents |
|---|---|
| `vlan-lab.pkt` | Packet Tracer lab |
| `topology.png` | Screenshot of the network |
| `R1.txt`, `SW1.txt`, `SW2.txt` | Device configurations |
