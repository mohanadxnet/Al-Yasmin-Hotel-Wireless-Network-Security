# Public Repository Security Review

## Review outcome

**The original uploaded Packet Tracer file was not safe to publish as-is.** A separate public copy was created and sanitized. The original file was not modified.

The supplied file identifies itself as Cisco Packet Tracer `9.0.1.0858`. Its `.pkt` container was decoded, the authenticated file tag was verified, and the inner XML was inspected for device configuration, wireless profiles, server accounts, saved notes, recent-file paths, and embedded evidence files.

Packet Tracer save files are encrypted containers that wrap structured XML; the format is not a secure vault for secrets. Independent reverse-engineered format documentation describes how the container can be decoded into the underlying XML. See the [unofficial Packet Tracer file-format documentation](https://aacanadaa.github.io/packet-tracer-pkt-format/) and its [read-only decode guide](https://aacanadaa.github.io/packet-tracer-pkt-format/open-pkt-without-packet-tracer/).

## Findings in the original file

The original file contained:

1. **Personal identifiers**
   - Student name and student number in a topology note.
   - Student-number suffixes in device names and RADIUS client descriptions.
   - A local Windows path revealing the Windows account name and coursework folder.

2. **Wireless and authentication secrets**
   - Office and Guest WPA2 passphrases.
   - A WEP key.
   - RADIUS shared secret values on both staff access points and the RADIUS server.
   - Six employee RADIUS usernames and passwords.
   - Saved wireless credentials in staff client profiles.

3. **Device and service credentials**
   - Router HTTP administration usernames/passwords.
   - A default `admin` password on the Rogue test router.
   - Default `cisco` credentials in FTP accounts, inactive cellular client fields, and the Packet Tracer multiuser setting.
   - FTP service enabled on the RADIUS and WEB servers.

4. **Service exposure**
   - HTTP management was enabled on the routers.
   - HTTP service was enabled on the RADIUS server, although the project requires RADIUS rather than a web service there.
   - FTP was enabled on both the RADIUS and WEB servers.

5. **Test evidence**
   - All nine requested test-output files were embedded in Packet Tracer device File Managers.
   - The test outputs contain simulated addressing and command results; no original wireless or RADIUS passwords were found in those nine text outputs.

## Changes made to the public copy

The file `packet-tracer/Al-Yasmin-Hotel-Wireless-Security-Public.pkt` is a separate public demonstration copy.

- Removed the student-number suffix from device names and corresponding workspace labels.
- Replaced the student-identifying topology note with a generic project note.
- Removed the saved recent-file path containing the Windows username and coursework directory.
- Replaced the SSIDs with generic Al-Yasmin labels.
- Replaced the six personal employee usernames with `staff01` through `staff06`.
- Replaced the Office and Guest passphrases, WEP key, RADIUS shared secret, staff passwords, router administration passwords, FTP account passwords, inactive cellular client passwords, and multiuser password with intentionally public demonstration values.
- Kept the required client/server credential pairs consistent so the simulation remains internally configured.
- Changed the Rogue router's default administration password.
- Disabled FTP on the RADIUS and WEB servers.
- Disabled the unused HTTP service on the RADIUS server while retaining HTTP on the simulated WEB server.
- Exported the nine embedded command-output files into `evidence/`.

**Important:** The public demonstration credentials are intentionally recoverable from the `.pkt` file. They are not secrets and must never be reused outside this isolated simulation.

## Verification performed

- [x] Original file decoded and its authenticated container tag verified.
- [x] Public copy re-encoded and decoded again successfully.
- [x] Packet Tracer version remains `9.0.1.0858`.
- [x] Device and link counts retained: 17 devices including the power-distribution device; 7 links.
- [x] Student number, Windows username, personal note, and original SSID suffix removed from the public copy.
- [x] Original staff usernames and the original credentials checked for residual occurrences.
- [x] Six generic RADIUS accounts retained.
- [x] Staff client passwords match their corresponding RADIUS accounts.
- [x] RADIUS shared secret values match across both staff access points and the RADIUS server.
- [x] Office, Guest, and Legacy wireless keys match their respective client profiles.
- [x] Default `cisco` and `admin` values removed from password-bearing fields.
- [x] Unused FTP services disabled.
- [x] Nine test outputs extracted and retained.

## Remaining manual validation

The public `.pkt` has not been opened in the Cisco Packet Tracer graphical application in this environment. Before publishing:

1. Open the sanitized public `.pkt` in Cisco Packet Tracer 9.
2. Confirm the topology and device labels render correctly.
3. Confirm the RADIUS service and staff authentication still work with the public demo configuration.
4. Re-run a quick Office, Staff, Guest, and Legacy test if the file is to be used for a live demonstration.

If any original credential was reused outside this isolated lab, treat it as exposed and change it wherever else it was used.
