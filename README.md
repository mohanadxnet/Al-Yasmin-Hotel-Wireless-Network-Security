[README.md](https://github.com/user-attachments/files/37086252/README.md)

# Al-Yasmin Hotel — Wireless Network Security

<p align="center">
  <img src="diagrams/00-project-cover.png" alt="Al-Yasmin Hotel — Cisco Packet Tracer network topology" width="100%">
</p>

> Academic wireless-network security simulation built with **Cisco Packet Tracer 9.0.1.0858** for **ISSE 5320 – Wireless Network Security**.

## Repository status

This public-ready package contains:

- A sanitized Cisco Packet Tracer project file.
- Six explanatory architecture and security diagrams.
- All nine command-output evidence files extracted from the Packet Tracer devices.
- English documentation, implementation audit, test matrix, limitations, and security review.

**Public-copy warning:** The Packet Tracer file contains intentionally public demonstration credentials so that the simulation remains usable. They are not production secrets and must never be reused on real networks or devices.

## Download the Packet Tracer project

[**Al-Yasmin-Hotel-Wireless-Security-Public.pkt**](packet-tracer/Al-Yasmin-Hotel-Wireless-Security-Public.pkt)

The original coursework file is not included. This separate public copy removes student-identifying information, replaces credentials with demo-only values, and disables unused services. The public copy was decoded and re-encoded with integrity verification, then opened successfully in Cisco Packet Tracer 9 for a GUI-load check.

## Project overview

Al-Yasmin Hotel is a simulated small-hotel environment with different connectivity and security requirements for front-desk staff, employees, a legacy key-card encoder, and guests.

The design demonstrates how to separate user groups, apply different wireless authentication methods, centralize staff authentication with RADIUS, and test common wireless-security weaknesses in an isolated lab.

### Main objectives

- Separate the hotel into distinct IP networks for Staff, Legacy, Guests, and Office users.
- Authenticate staff users individually through **WPA2-Enterprise / 802.1X / RADIUS**.
- Use **WPA2-Personal / AES** for the Office and Guest wireless networks.
- Keep a legacy WEP-only device working while limiting its exposure through a separate network.
- Demonstrate why a MAC allow-list can be bypassed through MAC spoofing.
- Verify that Guest clients can reach the simulated web destination but cannot reach the Staff router or RADIUS server.
- Simulate an Evil Twin access point and compare the behaviour of an open client with a WPA2-configured client.
- Harden router administration and disable unused server services in the public copy.

## Network design

The four hotel LANs are derived from `10.89.28.0/22` and use separate `/24` subnets.

| Zone | SSID in public copy | Network | Gateway | Security model |
|---|---|---|---|---|
| Staff | `ALYASMIN-STAFF` | `10.89.28.0/24` | `10.89.28.1` | WPA2-Enterprise / 802.1X / RADIUS |
| Legacy | `ALYASMIN-LEGACY` | `10.89.29.0/24` | `10.89.29.1` | WEP compatibility, hidden SSID, MAC allow-list; isolated |
| Guests | `ALYASMIN-GUEST` | `10.89.30.0/24` | `10.89.30.1` | WPA2-Personal / AES |
| Office | `ALYASMIN-OFFICE` | `10.89.31.0/24` | `10.89.31.1` | WPA2-Personal / AES |
| Rogue / Evil Twin test | `ALYASMIN-OFFICE` | `172.16.241.0/24` | `172.16.241.1` | Deliberately open, standalone test network |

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
| WEP + hidden SSID + MAC allow-list | Legacy only | Compatibility-only exception; not strong security |
| MAC spoofing test | Legacy | Demonstrate that a MAC allow-list is not strong authentication |
| Guest isolation test | Guests | Verify web access while blocking Staff and RADIUS reachability |
| Evil Twin simulation | Rogue test zone | Demonstrate the risk of a look-alike open access point |
| Router administration hardening | Routers and secondary AP | Replace default management credentials |
| Service reduction | RADIUS and WEB servers | Disable unused FTP; disable RADIUS-server HTTP service |

![Wireless security policy](diagrams/02-security-policy.png)

## Implementation stages

1. **Level 1 — Basic WLAN and addressing:** device placement, topology, IP plan, SSIDs, DHCP, and basic web reachability.
2. **Level 2 — Legacy device and WPA2-Personal:** legacy isolation, WEP compatibility, MAC filtering/spoofing demonstration, and wrong-passphrase test.
3. **Level 3 — Staff authentication:** RADIUS service, staff accounts, WPA2-Enterprise, and the secondary staff access point.
4. **Level 4 — Guest isolation and Evil Twin:** guest reachability tests, rogue access-point simulation, and router administration hardening.

![Implementation roadmap](diagrams/03-implementation-roadmap.png)

## Test evidence

All nine evidence files were found inside the original Packet Tracer device File Managers and exported into [`evidence/`](evidence/). The outputs are genuine simulator command results, not manually recreated examples.

| Evidence | Observed result |
|---|---|
| [L1_basic.txt](evidence/L1_basic.txt) | Office client receives `10.89.31.100`; two-hop trace completes; web ping receives 3/4 replies (one initial timeout). |
| [Legacy_spoof.txt](evidence/Legacy_spoof.txt) | Attacker is denied with its own MAC, receives a lease after cloning the allowed legacy MAC, then is denied again after restoring its original MAC. |
| [L2_wrongpass.txt](evidence/L2_wrongpass.txt) | Office client loses its lease and DHCP renewal fails after the wrong passphrase is applied. |
| [Staff_AP1.txt](evidence/Staff_AP1.txt) | Staff client receives `10.89.28.101`; two-hop trace completes; web ping receives 3/4 replies. |
| [Staff_AP2.txt](evidence/Staff_AP2.txt) | Second staff client receives `10.89.28.102`; two-hop trace completes; web ping receives 4/4 replies. |
| [Staff_wrongpass.txt](evidence/Staff_wrongpass.txt) | Incorrect RADIUS user password results in DHCP renewal failure. |
| [Isolation.txt](evidence/Isolation.txt) | Guest reaches the web destination (3/4 replies); pings to Staff gateway and RADIUS server receive 0/4 replies. |
| [EvilTwin_victim.txt](evidence/EvilTwin_victim.txt) | Open victim client receives `172.16.241.100` from the standalone rogue network. |
| [EvilTwin_safe.txt](evidence/EvilTwin_safe.txt) | WPA2-configured Office client remains on `10.89.31.100`; web ping succeeds (3/4, then 4/4 replies). |

Some first ping packets time out while Packet Tracer is establishing simulated connectivity. The recorded outputs are reported as they appear; they have not been edited to hide packet loss.

See [the implementation audit](docs/IMPLEMENTATION-AUDIT.md) and [the full test matrix](docs/TEST-MATRIX.md).

## Tools and technologies

- Cisco Packet Tracer 9.0.1.0858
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
- Guest separation in this simulation is represented by separate routers/subnets. A real deployment should enforce segmentation with VLANs, firewall/ACL policy, and wireless client isolation as appropriate.
- The Evil Twin test uses an open rogue access point. A WPA2-Personal client rejecting an open network does **not** prove that WPA2-Personal defeats every Evil Twin attack. Enterprise deployments need proper server-certificate validation for 802.1X/EAP.
- Packet Tracer does not fully model several real-world protections, including WIPS detection, 802.11w Protected Management Frames, WPA3-SAE, and complete certificate-validation workflows.
- The lab configuration uses RADIUS UDP port `1645`. This is a simulation-specific setting; real deployments should use the ports supported and configured by the RADIUS server and clients (commonly UDP `1812` for authentication and `1813` for accounting).
- The current saved end-state has the Attacker laptop back on its original MAC address; the successful MAC-cloning sequence is preserved in `Legacy_spoof.txt`. See the audit before a live demonstration.

See [Limitations](docs/LIMITATIONS.md) and [Security review](docs/SECURITY-REVIEW.md).

## Repository contents

```text
.
├── README.md
├── GITHUB-WEB-UPLOAD.md
├── .gitattributes
├── .gitignore
├── diagrams/
├── docs/
│   ├── ARCHITECTURE.md
│   ├── IMPLEMENTATION-AUDIT.md
│   ├── LIMITATIONS.md
│   ├── TEST-MATRIX.md
│   ├── SECURITY-REVIEW.md
│   └── RELEASE-CHECKLIST.md
├── evidence/
│   ├── L1_basic.txt
│   ├── Legacy_spoof.txt
│   ├── L2_wrongpass.txt
│   ├── Staff_AP1.txt
│   ├── Staff_AP2.txt
│   ├── Staff_wrongpass.txt
│   ├── Isolation.txt
│   ├── EvilTwin_victim.txt
│   └── EvilTwin_safe.txt
├── packet-tracer/
│   └── Al-Yasmin-Hotel-Wireless-Security-Public.pkt
└── screenshots/
```

## Course topics represented

The project applies or discusses topics from the ISSE 5320 course materials, including WLAN fundamentals, legacy wireless security, 802.1X/EAP, RADIUS and WPA2-Enterprise, wireless attacks and defences, and secure guest-network design.

Course lecture PDFs and the personal scenario handout are not redistributed in this repository.

## Ethical use

All attacks in this project are demonstrations inside a self-contained Cisco Packet Tracer lab. Do not reproduce wireless attacks against networks or devices without explicit authorization.

## Release status

The public copy has been sanitized and structurally verified. Before making the GitHub repository Public, open the `.pkt` file in Cisco Packet Tracer 9, confirm that it loads, and complete the [release checklist](docs/RELEASE-CHECKLIST.md).
