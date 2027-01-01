# Implementation Audit — Supplied Packet Tracer Project

## File and topology

- Packet Tracer version: `9.0.1.0858`
- Functional devices: 16
- Additional device: one power-distribution device
- Cable links: 7
- Hotel LANs: Staff, Legacy, Guests, and Office
- Test-only LAN: standalone Rogue / Evil Twin network
- RADIUS server: `10.89.28.10`
- Simulated web destination: `203.0.113.56`

## Configuration checks

| Item | Observed configuration |
|---|---|
| Office LAN | `10.89.31.0/24`, gateway `10.89.31.1`, WPA2-Personal |
| Staff LAN | `10.89.28.0/24`, gateway `10.89.28.1`, WPA2-Enterprise |
| Legacy LAN | `10.89.29.0/24`, gateway `10.89.29.1`, WEP, hidden SSID, MAC filtering enabled |
| Guest LAN | `10.89.30.0/24`, gateway `10.89.30.1`, WPA2-Personal |
| Rogue LAN | `172.16.241.0/24`, gateway `172.16.241.1`, open SSID |
| RADIUS clients | STAFF-RTR `10.89.28.1` and STAFF-AP2 `10.89.28.2` |
| Staff secondary AP | `10.89.28.2`; DHCP disabled |
| RADIUS users | Six employee accounts in the original; generic `staff01`–`staff06` in the public copy |
| Rogue uplink | No wired connection to INET-SW |

The upstream switch connects to WEB-SRV and the four hotel routers. RADIUS-SRV connects to STAFF-RTR, and STAFF-AP2 connects to STAFF-RTR on the LAN side.

## Embedded evidence review

All nine test files were present inside the device File Managers and are included separately in `evidence/`.

### Successful or expected outcomes

- Office client obtained the expected Office address and completed a two-hop trace to the simulated web destination.
- Both Staff clients obtained Staff subnet addresses and completed two-hop traces.
- The incorrect Staff password test ended with DHCP renewal failure.
- The incorrect Office passphrase test ended with DHCP renewal failure.
- The Guest client reached the simulated web destination but did not receive ping replies from the Staff gateway or RADIUS server.
- The open Evil Twin victim received an address in `172.16.241.0/24`.
- The WPA2-configured Office client remained on the Office subnet during the open Rogue AP test.
- The MAC spoofing output shows the attacker denied with its own MAC, then admitted after copying the Scanner's allow-listed MAC, then denied again after restoring its original MAC.

### Observed packet loss

Several initial ping sequences show one timeout followed by three replies (75% received). Staff-AP2 shows four replies. The evidence has been retained as recorded; no test output has been altered.

## Saved-state issue: MAC spoofing

The evidence file `Legacy_spoof.txt` records a successful MAC-cloning sequence. However, the final saved device state has:

- Scanner-Laptop powered off.
- Attacker-Laptop powered on.
- The attacker's current wireless MAC different from the MAC in the Legacy router allow-list.
- The attacker currently holding an APIPA address rather than a Legacy DHCP lease.

This does not invalidate the recorded test output, but the final state does not leave the attacker connected with the cloned MAC. For a live demonstration, repeat the successful sequence or save a separate demonstration state after confirming the result.

## Design limitations

- The Legacy network still uses WEP for compatibility. This is intentionally weak and should be replaced in any real deployment.
- The Guest isolation result comes from the separate router/subnet design. It is not a complete VLAN + firewall + client-isolation implementation.
- The Rogue test proves the open-client behaviour only. It does not demonstrate resistance to a rogue AP configured with matching WPA2 security or a compromised passphrase.
- RADIUS authentication uses UDP `1645` in the simulation. Production deployments commonly use UDP `1812` for authentication, subject to implementation and configuration.
- Packet Tracer is a simulator and does not fully implement all real WLAN protections.

## Public-copy status

The sanitized public `.pkt` retains the original topology and evidence, while removing personal identifiers and replacing stored credentials with public-only demo values. The file's cryptographic container and XML structure were verified after re-encoding. A final GUI-open check in Cisco Packet Tracer 9 remains necessary.
