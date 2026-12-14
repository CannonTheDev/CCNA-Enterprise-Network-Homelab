# CCNA Enterprise Network Homelab

[Download the Packet Tracer project](./CCNA-Enterprise-Network-Lab.pkt) and open it in Cisco Packet Tracer 9.0.1.

**Phase 1 · In progress** — I placed a Cisco 2911 router and two Catalyst 2960-24TT switches. The goal is to route traffic between IT and HR using two directly connected networks. Connectivity tests are pending.

## Planned connections and IPv4 addresses

Use copper straight-through cables and a /24 mask (255.255.255.0) on both networks.

| Device | Switch port | IPv4 address | Default gateway |
|---|---|---|---|
| R1 G0/0 | SW1 Gi0/1 | 192.168.10.1 | — |
| IT-PC1 | SW1 Fa0/1 | 192.168.10.10 | 192.168.10.1 |
| IT-PC2 | SW1 Fa0/2 | 192.168.10.11 | 192.168.10.1 |
| R1 G0/1 | SW2 Gi0/1 | 192.168.20.1 | — |
| HR-PC1 | SW2 Fa0/1 | 192.168.20.10 | 192.168.20.1 |
| HR-PC2 | SW2 Fa0/2 | 192.168.20.11 | 192.168.20.1 |

## Validation checklist

- [ ] Confirm the four PC labels, cable all six links and assign addresses.
- [ ] Enable both router interfaces. Verify that each shows `up/up` in `show ip interface brief`.
- [ ] Check `show ip route` for both directly connected /24 networks.
- [ ] From IT-PC1, ping IT-PC2, then 192.168.10.1, then HR-PC1. This sequence checks local switching, gateway access and routing in turn.
- [ ] Repeat from HR-PC1 toward IT-PC1 and record the results.
