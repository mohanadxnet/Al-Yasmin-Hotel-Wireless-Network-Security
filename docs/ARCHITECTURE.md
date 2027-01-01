# Architecture and Addressing

## Logical topology

The simulation uses a central upstream switch and a web destination. Four hotel networks connect to the simulated upstream network through their own routers. The Staff LAN contains the RADIUS server and a secondary access point. The Rogue / Evil Twin test router is standalone and has no wired uplink to the simulated Internet switch.

```mermaid
flowchart TB
    CORE["INET-SW / simulated upstream"]
    WEB["WEB-SRV<br/>203.0.113.56"]
    CORE --- WEB

    CORE --- OFFICE["OFFICE-RTR<br/>Office gateway"]
    CORE --- STAFF["STAFF-RTR<br/>Staff gateway"]
    CORE --- LEGACY["LEGACY-RTR<br/>Legacy gateway"]
    CORE --- GUEST["GUEST-RTR<br/>Guest gateway"]

    OFFICE --- OCLIENT["Office-Laptop-1"]
    STAFF --- RADIUS["RADIUS-SRV<br/>10.89.28.10"]
    STAFF --- AP2["STAFF-AP2<br/>10.89.28.2<br/>DHCP disabled"]
    STAFF --- SCLIENTS["Staff laptops"]
    LEGACY --- LCLIENT["Scanner-Laptop"]
    GUEST --- GCLIENT["Guest-Laptop-1"]

    ROGUE["ROGUE-RTR<br/>172.16.241.1<br/>No upstream cable"] --- VICTIM["Victim-Laptop<br/>172.16.241.100"]
```

The diagram is logical and simplified; refer to the Packet Tracer file for physical placement and port-level connections.

## Addressing plan

The four hotel LANs are carved from `10.89.28.0/22` into four non-overlapping `/24` networks.

| Network | Subnet | Default gateway | Fixed infrastructure |
|---|---|---|---|
| Staff | `10.89.28.0/24` | `10.89.28.1` | RADIUS `10.89.28.10`; STAFF-AP2 `10.89.28.2` |
| Legacy | `10.89.29.0/24` | `10.89.29.1` | DHCP pool starts at `.100` |
| Guests | `10.89.30.0/24` | `10.89.30.1` | DHCP pool starts at `.100` |
| Office | `10.89.31.0/24` | `10.89.31.1` | DHCP pool starts at `.100` |

Subnet mask for each LAN: `255.255.255.0`.

The Rogue / Evil Twin test uses a separate `172.16.241.0/24` network with gateway `172.16.241.1`; the victim test client receives `172.16.241.100`.

## Device roles and topology

| Device | Role |
|---|---|
| `OFFICE-RTR` | Office/front-desk wireless router and gateway |
| `STAFF-RTR` | Primary Staff router and DHCP source |
| `STAFF-AP2` | Extends the Staff WLAN; DHCP is disabled |
| `LEGACY-RTR` | Separate wireless segment for the WEP-only device simulator |
| `GUEST-RTR` | Guest wireless router and gateway |
| `ROGUE-RTR` | Standalone Evil Twin test access point |
| `RADIUS-SRV` | Central staff authentication service |
| `WEB-SRV` | Simulated upstream web destination |
| `INET-SW` | 2960 switch representing the upstream/Internet segment |

The saved project contains 16 functional network/end devices plus one power-distribution device and seven cable links. The links connect the web server and four hotel routers to the upstream switch, connect RADIUS to the Staff LAN, and connect STAFF-AP2 to STAFF-RTR. The Rogue router has no wired uplink.

## Wireless policy and channels

The public copy uses generic SSID names to remove the student-number suffix from the original labels.

| Network | SSID | Security mode | 2.4 GHz channel |
|---|---|---|---:|
| Office | `ALYASMIN-OFFICE` | WPA2-Personal / AES | 1 |
| Staff primary | `ALYASMIN-STAFF` | WPA2-Enterprise / AES | 11 |
| Staff secondary AP | `ALYASMIN-STAFF` | WPA2-Enterprise / AES | 1 |
| Legacy | `ALYASMIN-LEGACY` | WEP; hidden SSID; MAC allow-list | 6 |
| Guests | `ALYASMIN-GUEST` | WPA2-Personal / AES | 6 |
| Rogue test | `ALYASMIN-OFFICE` | Open | 1 |

The Rogue network is standalone and used only for the Evil Twin simulation. The channel plan reuses channels across separate areas; check physical adjacency and radio interference if translating the design to real access points.

## RADIUS authentication flow

```mermaid
sequenceDiagram
    participant C as Staff client (Supplicant)
    participant AP as STAFF-RTR / STAFF-AP2 (Authenticator)
    participant R as RADIUS-SRV (Authentication Server)
    C->>AP: 802.1X / EAPOL exchange
    AP->>R: RADIUS Access-Request
    R-->>AP: Access-Accept or Access-Reject
    AP-->>C: Authentication result
    Note over C,AP: After acceptance, WPA2 key establishment completes and the controlled port opens.
    C->>AP: DHCP request
    AP-->>C: Network configuration from Staff DHCP router
```

The RADIUS server is `10.89.28.10`. Both staff access points are configured as RADIUS clients using the same lab-only shared secret. The Packet Tracer scenario uses UDP port `1645`; this is a simulation-specific setting. Common production RADIUS authentication uses UDP `1812`, subject to the server and client configuration.

The shared secret is a confidential value shared between the RADIUS client (the AP/router) and the RADIUS server; it is not an employee password. The public Packet Tracer copy replaces it with an intentionally public demonstration value.

## Guest isolation model

The Guest client is placed on `10.89.30.0/24`, while Staff and the RADIUS server are on `10.89.28.0/24`. The evidence shows the Guest client reaching the simulated web destination while pings to the Staff gateway and RADIUS server time out.

This simulation uses separate routers/subnets to represent separation. It does not implement a complete production guest policy with explicit firewall/ACL rules and client isolation. A real deployment should use VLAN segmentation, firewall policy, management-plane restrictions, and wireless client isolation as appropriate.
