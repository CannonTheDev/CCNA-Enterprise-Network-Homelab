# CCNA Enterprise Network Homelab

[Open the Packet Tracer 9.0.1 project](./CCNA-Enterprise-Network-Lab.pkt) · [Rebuild commands](./configs) · [Screenshot log](#evidence-log)

I extended two departmental VLANs across two Catalyst 2960-24TT switches and configured a Cisco 2911 as their gateway. **Both departments passed same-VLAN tests across the switches.** R1's subinterfaces are up/up. Routed connectivity still needs an end-to-end test.

![Cabled topology before enabling R1](./evidence/02-topology.png)

*December 14, 2026 · Houston time. The red link shows the initial state before I enabled R1.*

## Topology and addressing

SW1 Gi0/2 connects to SW2 Gi0/1 over an 802.1Q trunk carrying VLANs 10 and 20. The router-on-a-stick design uses SW1 Gi0/1 to R1 Gi0/0. Each switch serves one PC per department. All hosts use a /24 mask (255.255.255.0).

| VLAN | Access port on each switch | SW1 host | SW2 host | R1 gateway |
|---|---|---|---|---|
| 10 · IT | Fa0/1 | IT-PC1 · 192.168.10.10 | IT-PC2 · 192.168.10.11 | Gi0/0.10 · 192.168.10.1 |
| 20 · HR | Fa0/2 | HR-PC1 · 192.168.20.10 | HR-PC2 · 192.168.20.11 | Gi0/0.20 · 192.168.20.1 |

## What changed

| Stage | Test | Replies |
|---|---|---|
| Default VLAN | IT-PC1 to IT-PC2 / HR-PC1 | 4/4 · 0/4 |
| Access VLANs assigned, before trunk | IT-PC2 to IT-PC1 | 0/4 |
| Trunk forwarding | IT-PC2 to IT-PC1 | 4/4 |
| Trunk forwarding | HR-PC2 to HR-PC1 | 4/4 |
| Before routing | IT-PC2 to HR-PC1 | 0/4 |

![IT-PC2 ping history showing the same destination before and after trunking](./evidence/13-before-routing.png)

The IT hosts kept the same addresses. Moving their ports into VLAN 10 interrupted connectivity because the inter-switch link still carried VLAN 1. Once the trunk forwarded VLAN 10, all four probes reached the other switch's IT host.

## Troubleshooting notes

- A successful ping to IT-PC2's own address tested only the local host. I repeated it against 192.168.10.10 to cross the switch link.
- CDP identified the actual uplink ports. SW1 logged a spanning-tree port inconsistency during trunk setup. Its later output showed dynamic auto with negotiated trunking and both VLANs forwarding. The rebuild commands set both ends explicitly. Confirm SW1's final mode in the simulator.
- At the SW1> prompt, use `enable` before `configure terminal`. Entering `no` at that prompt triggered a DNS lookup. At the save prompt, pressing Enter accepts the default startup-config filename.
- The [SW1](configs/SW1.txt), [SW2](configs/SW2.txt) and [R1](configs/R1.txt) command sets are reconstructed lab instructions. Verify the router-facing trunk before testing.

## Next checks

- [ ] On SW1 run `show interfaces trunk`. Check Gi0/1 and Gi0/2 for VLANs 10 and 20 in the forwarding list.
- [ ] On R1 run `show ip route`. Look for connected routes to 192.168.10.0/24 and 192.168.20.0/24.
- [ ] From IT-PC1 ping 192.168.10.1, 192.168.20.1, 192.168.20.10 and 192.168.20.11. Repeat from HR-PC1 to 192.168.10.10. Record replies before adding controls.
- [ ] Save device configurations and the project after verification. Define an ACL policy and test access-port security in a separate phase.

## Evidence log

1. [Device placement](./evidence/01-placement.png)
2. [Initial cabling](./evidence/02-topology.png)
3. [IPv4 baseline](./evidence/03-baseline.png)
4. [SW1 VLANs](./evidence/04-sw1-vlans.png)
5. [SW2 VLANs](./evidence/05-sw2-vlans.png)
6. [SW2 access ports](./evidence/06-sw2-access.png)
7. [SW1 access ports and save error](./evidence/07-sw1-access.png)
8. [Remote ping before trunk](./evidence/08-before-trunk.png)
9. [SW2 trunk forwarding](./evidence/09-sw2-trunk.png)
10. [SW1 CDP and negotiated trunk](./evidence/10-sw1-trunk.png)
11. [IT connectivity restored](./evidence/11-it-restored.png)
12. [HR connectivity restored](./evidence/12-hr-restored.png)
13. [Cross-subnet test before routing](./evidence/13-before-routing.png)
14. [EXEC mode error](./evidence/14-exec-mode.png)
15. [R1 subinterfaces up/up](./evidence/15-router.png)
