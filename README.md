# Al-Yasmin Hotel — Wireless Network Security

> Academic wireless-network security simulation built with **Cisco Packet Tracer 9** for **ISSE 5320 – Wireless Network Security**.

![Network segmentation overview](diagrams/01-network-segmentation.png)

## Project status

This repository contains the English project documentation, architecture notes, test matrix, security-review checklist, and explanatory diagrams.

**The original Cisco Packet Tracer `.pkt` file and raw Packet Tracer screenshots are not included yet.** They were not available in the project files used to prepare this repository package. The `packet-tracer/` and `screenshots/` folders explain what should be added after the original files have been checked and sanitized. Do not upload an unreviewed `.pkt` file or unredacted screenshots.

## Overview

Al-Yasmin Hotel is a simulated small-hotel environment with separate connectivity requirements for front-desk staff, hotel employees, a legacy key-card encoder, and guests.

The design demonstrates how to separate user groups, apply different wireless authentication methods, centralize staff authentication with RADIUS, and test common wireless-security weaknesses in an isolated lab.

### Main objectives

- Separate the hotel into distinct IP networks for Staff, Legacy, Guests, and Office users.
- Authenticate staff users individually through **WPA2-Enterprise / 802.1X / RADIUS**.
- Use **WPA2-Personal / AES** for the Office and Guest wireless networks.
- Keep a legacy WEP-only device working while limiting its exposure through a separate network.
- Demonstrate why a MAC allow-list can be bypassed through MAC spoofing.
- Verify that Guest clients can reach the simulated web destination but cannot reach the Staff router or RADIUS server.
- Simulate an Evil Twin access point and compare the behaviour of an open client with a WPA2-configured client.
- Change default router administration credentials as part of device hardening.

## Network design

The four hotel LANs are derived from the `10.89.28.0/22` address block and use separate `/24` subnets.

| Zone | Network | Gateway | Main security model |
|---|---|---|---|
| Staff | `10.89.28.0/24` | `10.89.28.1` | WPA2-Enterprise / 802.1X / RADIUS |
| Legacy | `10.89.29.0/24` | `10.89.29.1` | WEP compatibility, hidden SSID, MAC allow-list; isolated |
| Guests | `10.89.30.0/24` | `10.89.30.1` | WPA2-Personal / AES; restricted reachability |
| Office | `10.89.31.0/24` | `10.89.31.1` | WPA2-Personal / AES |
| Rogue / Evil Twin test | `172.16.241.0/24` | `172.16.241.1` | Deliberately open, standalone test network |

Additional simulation endpoints:

- RADIUS server: `10.89.28.10`
- Staff secondary access point: `10.89.28.2`
- Simulated web destination: `203.0.113.56` (within the documentation-only TEST-NET-3 range)

The simulated upstream network uses documentation IP space. These addresses are lab values, not production service endpoints.

See [Architecture and addressing](docs/ARCHITECTURE.md) for the logical topology and design notes.

## Security controls demonstrated

| Control | Where it is used | Purpose |
|---|---|---|
| WPA2-Enterprise / 802.1X / RADIUS | Staff | Individual employee authentication |
| WPA2-Personal / AES | Office and Guests | Shared-passphrase wireless access in the simulation |
| Separate subnet / router | Staff, Legacy, Guests, Office | Limit direct reachability between groups |
| WEP + hidden SSID + MAC allow-list | Legacy only | Compatibility with the simulated old device; not considered strong security |
| MAC spoofing test | Legacy | Demonstrate that a MAC allow-list is not strong authentication |
| Guest isolation test | Guests | Verify access to the web destination while blocking Staff and RADIUS reachability |
| Evil Twin simulation | Rogue test zone | Demonstrate the risk of a look-alike open access point |
| Router administration hardening | Routers and secondary AP | Replace default management credentials |

![Wireless security policy](diagrams/02-security-policy.png)

## Implementation stages

1. **Level 1 — Basic WLAN and addressing:** device placement, topology, IP plan, SSIDs, DHCP, and basic web reachability.
2. **Level 2 — Legacy device and WPA2-Personal:** legacy isolation, WEP compatibility, MAC filtering/spoofing demonstration, and wrong-passphrase test.
3. **Level 3 — Staff authentication:** RADIUS service, staff accounts, WPA2-Enterprise, and the secondary staff access point.
4. **Level 4 — Guest isolation and Evil Twin:** guest reachability tests, rogue access-point simulation, and router administration hardening.

![Implementation roadmap](diagrams/03-implementation-roadmap.png)

## Test coverage

The project documentation describes nine test files. Their purpose and expected outcomes are summarized in [the test matrix](docs/TEST-MATRIX.md).

| Test evidence file | What it checks |
|---|---|
| `L1_basic.txt` | Office DHCP, web reachability, route trace, and ARP table |
| `Legacy_spoof.txt` | Attacker blocked with its own MAC, then admitted after cloning the legacy device MAC |
| `L2_wrongpass.txt` | Wrong WPA2-Personal passphrase is rejected |
| `Staff_AP1.txt` | Staff authentication and connectivity through the primary staff router |
| `Staff_AP2.txt` | Staff connectivity through the secondary access point |
| `Staff_wrongpass.txt` | RADIUS rejects an incorrect employee password |
| `Isolation.txt` | Guest can reach the web destination but not the Staff router or RADIUS server |
| `EvilTwin_victim.txt` | Open victim client joins the standalone rogue network |
| `EvilTwin_safe.txt` | WPA2-configured Office client remains on the legitimate Office network |

**Evidence note:** These test descriptions and outcomes are summarized from the project study guide. The original raw `.txt` outputs and `.pkt` file have not been independently inspected in this packaging step.

## Diagrams

- [Network segmentation](diagrams/01-network-segmentation.png)
- [Wireless security policy](diagrams/02-security-policy.png)
- [Implementation roadmap](diagrams/03-implementation-roadmap.png)
- [802.1X / RADIUS authentication flow](diagrams/04-radius-authentication-flow.png)
- [MAC spoofing test](diagrams/05-mac-spoofing-test.png)
- [Guest isolation and Evil Twin test](diagrams/06-guest-isolation-evil-twin.png)

## Tools and technologies

- Cisco Packet Tracer 9
- WRT300N Wireless-N Broadband Router (simulation device)
- Cisco 2960-24TT switch (simulated upstream network)
- Packet Tracer Server-PT AAA / RADIUS service
- DHCP
- WLAN / SSID / channel planning in the 2.4 GHz band
- WPA2-Personal, WPA2-Enterprise, 802.1X, EAP, and RADIUS concepts
- MAC filtering, MAC spoofing, Guest isolation, and Evil Twin simulation

## Important limitations

This is a **teaching simulation**, not a production-ready hotel network.

- WEP is cryptographically weak. It is retained only to represent the legacy-device constraint; the correct long-term action is to replace the device or connect it by a safer supported method.
- Hidden SSIDs and MAC filtering do not provide strong authentication. MAC addresses can be copied.
- The Guest separation in this simulation is represented by separate routers/subnets. A real deployment should enforce segmentation with VLANs, firewall/ACL policy, and wireless client isolation as appropriate.
- The Evil Twin test uses an open rogue access point. A WPA2-Personal client rejecting an open network does **not** prove that WPA2-Personal defeats every Evil Twin attack. Enterprise deployments need proper server-certificate validation for 802.1X/EAP.
- Packet Tracer does not fully model several real-world protections, including WIPS detection, 802.11w Protected Management Frames, WPA3-SAE, and complete certificate-validation workflows.
- The lab configuration shows RADIUS UDP port `1645`. This is a simulation-specific setting; real deployments should use the configured and supported RADIUS ports consistently (commonly UDP `1812` for authentication and `1813` for accounting).

See [Limitations](docs/LIMITATIONS.md) and [Security review](docs/SECURITY-REVIEW.md).

## Repository contents

```text
.
├── README.md
├── GITHUB-WEB-UPLOAD.md
├── .gitignore
├── diagrams/
├── docs/
│   ├── ARCHITECTURE.md
│   ├── TEST-MATRIX.md
│   ├── LIMITATIONS.md
│   ├── SECURITY-REVIEW.md
│   └── RELEASE-CHECKLIST.md
├── evidence/
│   └── README.md
├── packet-tracer/
│   └── README.md
└── screenshots/
    └── README.md
```

## Course topics represented

The project applies or discusses topics from the ISSE 5320 course materials, including WLAN fundamentals, legacy wireless security, 802.1X/EAP, RADIUS and WPA2-Enterprise, wireless attacks and defences, and secure guest-network design.

Course lecture PDFs and the personal scenario handout are not redistributed in this repository. Refer to the official course materials for those sources.

## Ethical use

All attacks in this project are demonstrations inside a self-contained Cisco Packet Tracer lab. Do not reproduce wireless attacks against networks or devices without explicit authorization.

## Publication status

Before making this repository public, complete the [release checklist](docs/RELEASE-CHECKLIST.md). In particular, add the original `.pkt` only after checking it for stored passphrases, WEP keys, RADIUS secrets, user credentials, management passwords, and identifying information.
