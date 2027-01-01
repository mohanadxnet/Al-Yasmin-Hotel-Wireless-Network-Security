# Sanitized Packet Tracer Project

The public project file is:

`Al-Yasmin-Hotel-Wireless-Security-Public.pkt`

It is a sanitized copy of the user-supplied Packet Tracer `9.0.1.0858` project. The original upload remains unchanged and is not included in this repository.

## Sanitization

- Removed student identifiers and the local recent-file path.
- Replaced original SSIDs and personal RADIUS usernames.
- Replaced all stored wireless, WEP, RADIUS, staff, router-administration, FTP, cellular, and multiuser credentials with public-only demo values.
- Disabled unused FTP services and the RADIUS server's unused HTTP service.
- Retained the network topology, core addressing, RADIUS configuration, and evidence files.

The embedded credentials are intentionally public demonstration values. They are not production secrets and must never be reused outside this isolated simulation.

## Validation

The `.pkt` container was decoded and re-encoded with its authenticated tag verified, and the XML structure was re-read successfully. This is a structural verification, not a substitute for opening the file in the Cisco Packet Tracer GUI. Open it in Packet Tracer 9 before publishing and confirm that the topology renders and the required tests still run.
