# Test Matrix and Observed Evidence

All nine evidence files were found in the Packet Tracer device File Managers and exported into this repository's `evidence/` directory. The text outputs are genuine simulator output extracted from the supplied project file.

| Evidence file | Test device | Procedure | Observed result |
|---|---|---|---|
| [L1_basic.txt](../evidence/L1_basic.txt) | Office-Laptop-1 | `ipconfig /all`, ping the simulated web destination, `tracert`, `arp -a` | Address `10.89.31.100`; web destination reachable with 3/4 replies; trace completes in two hops; gateway appears in ARP. |
| [Legacy_spoof.txt](../evidence/Legacy_spoof.txt) | Attacker-Laptop | Renew with original MAC, then clone the allowed legacy-device MAC, then restore the original MAC | DHCP fails with the original MAC; the client receives `10.89.29.101` when using the allowed Scanner MAC; DHCP fails again after restoring its own MAC. This demonstrates the MAC-filter bypass. |
| [L2_wrongpass.txt](../evidence/L2_wrongpass.txt) | Office-Laptop-1 | Attempt connection / renewal with an incorrect WPA2-Personal passphrase | The initial valid profile has an Office address; after release and wrong-passphrase attempt, DHCP renewal fails. |
| [Staff_AP1.txt](../evidence/Staff_AP1.txt) | Staff-Laptop-1 | `ipconfig /all`, ping, `tracert`, `arp -a` | Address `10.89.28.101`; web destination reachable with 3/4 replies; trace completes in two hops. |
| [Staff_AP2.txt](../evidence/Staff_AP2.txt) | Staff-Laptop-2 | Repeat Staff connectivity tests through the secondary access point | Address `10.89.28.102`; web destination reachable with 4/4 replies; trace completes in two hops. |
| [Staff_wrongpass.txt](../evidence/Staff_wrongpass.txt) | Staff-Laptop-1 | Attempt connection with an incorrect RADIUS user password | After release, DHCP renewal fails, consistent with rejected authentication. |
| [Isolation.txt](../evidence/Isolation.txt) | Guest-Laptop-1 | Ping web destination, Staff gateway, and RADIUS server | Guest address `10.89.30.100`; web destination receives 3/4 replies; Staff gateway and RADIUS server each receive 0/4 replies. |
| [EvilTwin_victim.txt](../evidence/EvilTwin_victim.txt) | Victim-Laptop | Join the open rogue SSID and inspect IP configuration | Client receives `172.16.241.100` with gateway `172.16.241.1`. |
| [EvilTwin_safe.txt](../evidence/EvilTwin_safe.txt) | Office-Laptop-1 | Keep the WPA2 profile while the open rogue AP is active | Client remains on `10.89.31.100`; web ping is 3/4 in one check and 4/4 in the later check. |

## Commands used

Typical Packet Tracer PC command set:

```text
ipconfig /all
ipconfig /renew
ipconfig /release
ping 203.0.113.56
tracert 203.0.113.56
arp -a
```

Guest isolation checks:

```text
ping 203.0.113.56
ping 10.89.28.1
ping 10.89.28.10
```

## Evidence interpretation

- A first-packet timeout appears in several ping tests, followed by successful replies. The repository reports the actual packet counts instead of presenting every ping as loss-free.
- The MAC spoofing evidence contains both stages: denial with the attacker's own MAC and successful DHCP after copying the allow-listed Scanner MAC. The final saved topology state later restores the attacker's own MAC; see `IMPLEMENTATION-AUDIT.md`.
- The Evil Twin victim result demonstrates that an open client can join the standalone open network. The WPA2 client result only shows that the tested client did not switch to an open network with the same SSID; it does not prove resistance to every Evil Twin configuration.
- The Guest test demonstrates the reachability behaviour of this specific simulated topology. It is not a substitute for testing production firewall and VLAN rules.

## Evidence handling

- Preserve the original simulator outputs; do not rewrite results to make a test appear successful.
- The exported files contain simulated IP and MAC addressing. They do not contain the original user identity or the wireless/RADIUS credentials found in the original `.pkt`.
- Keep the original unredacted coursework submission private.
