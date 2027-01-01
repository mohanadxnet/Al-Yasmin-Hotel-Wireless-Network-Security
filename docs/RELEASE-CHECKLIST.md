# Release Checklist

Complete this checklist before publishing the repository as Public.

## Files and repository

- [x] Add the sanitized public Packet Tracer file.
- [x] Add all six explanatory diagrams.
- [x] Export the nine genuine Packet Tracer test-output files.
- [x] Exclude the personal scenario PDF and unredacted study guide.
- [x] Exclude the original unredacted `.pkt` file.
- [ ] Open the sanitized `.pkt` in Cisco Packet Tracer 9 and confirm it loads.
- [ ] Confirm the topology and labels render correctly after opening.
- [ ] Re-run the critical authentication and connectivity tests if the project will be demonstrated live.
- [ ] Review the final GitHub file list before switching visibility to Public.

## Secrets and personal information

- [x] Remove the student number and personal name from the public `.pkt`.
- [x] Remove the local Windows recent-file path.
- [x] Replace original wireless passphrases and WEP key.
- [x] Replace the RADIUS shared secret and staff account passwords.
- [x] Replace router administration passwords, including the Rogue router's default password.
- [x] Replace default FTP, cellular, and multiuser credentials.
- [x] Disable unused FTP services and RADIUS-server HTTP service.
- [x] Check evidence outputs for credentials and personal identifiers.
- [ ] Do not reuse any public demo credential outside the isolated simulation.

## Technical accuracy

- [x] Keep the WEP segment clearly labelled as insecure and compatibility-only.
- [x] Do not claim that MAC filtering prevents spoofing.
- [x] Do not claim that WPA2-Personal defeats all Evil Twin attacks.
- [x] Explain that the guest-isolation result is a Packet Tracer simulation.
- [x] Distinguish implemented features from theoretical topics and simulator limitations.
- [x] Document the saved-state difference for the MAC spoofing demonstration.

## GitHub Web upload

1. Sign in to GitHub and select **New repository**.
2. Enter `Al-Yasmin-Hotel-Wireless-Network-Security`.
3. Choose **Public** only after reviewing this checklist.
4. Leave the options to add a README, `.gitignore`, and license unchecked because this package already includes a README and `.gitignore`.
5. Extract the ZIP file on your computer.
6. Use **Add file → Upload files** and upload the contents of the extracted repository folder, not the ZIP alone.
7. Confirm that the six diagram links, nine evidence links, and Packet Tracer file are present.
8. Open `README.md` on GitHub and verify that it renders correctly.
9. Commit the upload.

The sanitized `.pkt` file is small enough for GitHub's browser upload limit. If you later add a larger binary, use Git LFS or another supported upload method rather than splitting the file.
