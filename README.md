# Juniper Ridge — Dual-WAN SOHO Network Design

A complete network **design** (with virtual-lab OPNsense demonstration) for a fictional two-person rural consulting practice: a house plus a detached workshop 60 m apart, with no cable/fiber ISP available. Final project for CYBR 2500 Data Communications and Networking, Southern Utah University, Fall 2026.

> Honesty note: this is a design document for a fictional client, demonstrated in a virtual lab. It was **not deployed or installed** for a real client.

![Logical diagram](assets/logical-diagram.png)

![Physical diagram](assets/physical-diagram.png)

## Design at a glance

- **Dual WAN:** Starlink primary + Teltonika LTE failover, with a metered-data policy — WORK and MGMT traffic fail over to LTE; HOME, GUEST, and backup traffic pause instead of burning metered data.
- **Firewall:** Protectli VP2420 running OPNsense; **default-deny ACLs** per VLAN, ~40 documented rules, no inbound port forwards.
- **7 VLANs** on 10.20.0.0/16 subnetted into /24s (third octet = VLAN ID): HOME (10), WORK (20), SERVERS (30), PRINT (40), IOT (50), GUEST (60), MGMT (99). Cameras have no internet; guests are internet-only with client isolation and rate caps; the printer is isolated (IPP/RAW in, scan-to-NAS only).
- **Remote admin around CGNAT:** Starlink's CGNAT blocks inbound connections, so WireGuard remote administration relays outbound through a cloud VPS.
- **DNS:** Unbound filtering + DNS-over-TLS to Quad9; bypassing local DNS is blocked.
- **House↔workshop link:** single-mode OS2 fiber (1000BASE-LX) — distance headroom plus lightning/electrical isolation between buildings.
- **Backup (3-2-1):** NAS snapshots, encrypted Backblaze B2 copy, rotated offline USB drive. RPO 1 h local / 24 h offsite, RTO 4 h for key business files.
- **Operations:** UPS runtime calculation, syslog + Uptime Kuma monitoring, endpoint hardening across Windows/macOS/Linux/iOS.
- **Scale:** 25 numbered devices, 18 documented physical links, 49 tables, physical + logical diagrams, a 12-test verification plan, and a formula-linked costing workbook — **$22,875 first-year budget** ($3,548 recurring).

## Design decisions (why)

- **Failover policy over blanket failover:** LTE is metered, so only revenue/management traffic earns it. A design that fails everything over would work technically and fail financially.
- **Default-deny, allow by exception:** every VLAN starts with no access; each rule documents a business need (e.g., NAS pulls RTSP from cameras — cameras never initiate).
- **VLAN ID = third octet:** addressing you can read at a glance (10.20.20.x is always WORK) reduces config errors.
- **Fiber, not copper, between buildings:** 60 m is within copper limits, but fiber removes ground-potential/lightning paths between structures.
- **Outbound WireGuard relay:** with CGNAT there is no inbound path to forward; the firewall dials out to the VPS, and the admin peer meets it there.
- **Offline rotated USB in the 3-2-1:** ransomware that reaches the NAS and cloud sync still can't reach a drive sitting in a drawer.

## Repository structure

```
assets/physical-diagram.png   # devices, links, cabling
assets/logical-diagram.png    # WAN policy, VLANs, access rules
README.md                     # this case study
```

The full project report is withheld pending course sharing policy (future students could reuse it); this README + diagrams are the public case study.
