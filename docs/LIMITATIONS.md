# Simulation Scope and Limitations

## What the project demonstrates

- Four separate hotel LANs with distinct IP subnets.
- Staff authentication using WPA2-Enterprise / 802.1X concepts and a Packet Tracer RADIUS service.
- WPA2-Personal for the Office and Guest networks.
- A compatibility-only legacy WEP segment.
- A MAC allow-list bypass demonstration through MAC spoofing.
- Guest reachability checks against a simulated web destination, Staff gateway, and RADIUS server.
- An isolated open Evil Twin access point and client behaviour comparison.
- Router administration hardening and reduction of unused server services in the public copy.

## What the simulation does not prove

1. **WEP is not safe.** Hiding the SSID and filtering MAC addresses do not repair WEP's cryptographic weaknesses. Isolation only limits exposure; replacement is the recommended solution.
2. **MAC addresses are not credentials.** A MAC allow-list can be bypassed when an attacker can observe and copy an allowed address.
3. **A separate router is not a complete guest-security design.** Production networks should use explicit VLAN segmentation, firewall/ACL rules, management-plane protection, and client isolation where appropriate.
4. **Rejecting an open Evil Twin is a limited result.** It only shows that a client configured for WPA2 does not join an open network with the same SSID. It does not show resistance to a rogue AP configured with matching security settings or a stolen passphrase.
5. **Enterprise certificate validation matters.** WPA2-Enterprise/EAP deployments must validate the authentication server certificate and use a secure EAP method; otherwise, users may disclose credentials to a rogue authentication endpoint.
6. **Packet Tracer is an educational simulator.** It does not fully reproduce real radio behaviour, WIPS detection, WPA3-SAE, 802.11w Protected Management Frames, complete certificate-validation flows, or offline handshake cracking.
7. **RADIUS port is lab-specific.** The Packet Tracer scenario used UDP `1645`. Real deployments commonly use UDP `1812` for authentication and `1813` for accounting, subject to the server and client implementation.
8. **Public demo credentials are not security controls.** The sanitized public `.pkt` uses intentionally public credentials to preserve the lab workflow. Never reuse them on real equipment.

## Production recommendations

- Replace WEP-only hardware.
- Prefer WPA3-Enterprise where supported, or a correctly configured WPA2-Enterprise deployment with certificate validation.
- Use unique credentials and rotate any values that were exposed in the original file if they were reused elsewhere.
- Segment guests, staff, management, and legacy devices using VLANs and firewall policy.
- Enable client isolation on guest WLANs where appropriate.
- Monitor for rogue access points with an appropriate WIDS/WIPS solution.
- Secure router administration with unique strong credentials and management access restrictions.
- Disable unused management and file-transfer services.
