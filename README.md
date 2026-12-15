# CCNA Enterprise Network Homelab

[Open the Packet Tracer 9.0.1 project](./CCNA-Enterprise-Network-Lab.pkt) · [Rebuild commands](./configs) · [Screenshot log](#evidence-log)

I built a two-switch network with a Cisco 2911 routing between IT and HR. I verified inter-VLAN connectivity, filtered HR-initiated pings and tested how a Catalyst 2960 responds when a different laptop uses a protected port.

**Latest test:** SW1 disabled Fa0/1 after one MAC address violation. Recovery remains unverified. [See the incident evidence](#port-security-incident).

The Packet Tracer file is the December 15 save. The command files describe how to rebuild the lab. The screenshots record the observed test results.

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

## Routing and ACL validation

On December 15, R1 showed connected routes for both /24 networks. IT-PC1 reached both gateways and both HR hosts, with four replies from each HR host on retry. [Routing table](evidence/16-routes.png) · [Ping tests](evidence/17-routed-pings.png) · [HR-PC2 retry](evidence/18-hr-retry.png)

I applied `HR-RESTRICTIONS` inbound on Gi0/0.20. The first entry denies ICMP echo requests from HR to IT. The second permits all other IPv4 traffic, including echo replies, TCP and UDP. This policy restricts ping initiation only.

| Test | Result | Evidence |
|---|---|---|
| HR-PC1 → IT-PC1 | 0/4 replies from target | [Gateway rejection](evidence/19-hr-denied.webp) |
| IT-PC1 → HR-PC1 | 4/4 replies | [Allowed](evidence/21-it-allowed.png) |
| HR-PC2 → IT-PC2 | 0/4 replies from target | [Gateway rejection](evidence/22-hr2-denied.png) |
| HR-PC1 → HR-PC2 | 4/4 replies within VLAN 20 | [Local switching](evidence/23-hr-local.png) |

The deny counter rose from [four](evidence/20-acl-four.png) to [eight](evidence/24-acl-eight.png). The permit counter reached four. The permit rule covers multiple protocols, so its count alone cannot identify the packets.

## Port security incident

Both switches learned one sticky MAC per access port on Fa0/1 and Fa0/2. All four ports started with zero violations. I used shutdown mode and a one-address limit. [SW1 baseline](evidence/25-sw1-sticky.png) · [SW2 baseline](evidence/26-sw2-sticky.png)

I replaced IT-PC1 with a test laptop on SW1 Fa0/1. The switch logged a new source MAC on VLAN 10, recorded one violation and placed the port in `err-disabled`. Fa0/2 remained connected with zero violations. The last source field identifies the triggering device. The baseline table identifies the original endpoint.

![SW1 showing Secure-shutdown, one violation and the disabled interface](evidence/29-secure-shutdown.png)

### Remaining checks

- [ ] Disconnect the test laptop and reconnect IT-PC1 to SW1 Fa0/1. Run `shutdown` followed by `no shutdown` under that interface.
- [ ] Confirm `Secure-up` with `show port-security interface fa0/1`. Compare `show port-security address` with the original sticky MAC, then ping 192.168.10.1 from IT-PC1.
- [ ] Identify unused ports, exclude active uplinks and endpoints, disable unused ports and repeat connectivity tests.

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


### December 15 · Routing and security

16. [R1 connected and local routes](evidence/16-routes.png)
17. [IT to both gateways and HR hosts](evidence/17-routed-pings.png)
18. [HR-PC2 retry, four replies](evidence/18-hr-retry.png)
19. [HR-PC1 denied](evidence/19-hr-denied.webp)
20. [First four deny matches](evidence/20-acl-four.png)
21. [IT-PC1 reaches HR-PC1](evidence/21-it-allowed.png)
22. [HR-PC2 denied](evidence/22-hr2-denied.png)
23. [HR-PC1 reaches HR-PC2](evidence/23-hr-local.png)
24. [ACL configuration, save and final counters](evidence/24-acl-eight.png)
25. [SW1 sticky addresses](evidence/25-sw1-sticky.png)
26. [SW2 sticky addresses](evidence/26-sw2-sticky.png)
27. [Violation log](evidence/27-violation.png)
28. [Interface status](evidence/28-err-disabled.png)
29. [Secure-shutdown details](evidence/29-secure-shutdown.png)
