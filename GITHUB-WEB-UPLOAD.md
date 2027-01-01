# Uploading This Project Through the GitHub Website

This package is prepared for a **Public** repository and manual upload through the GitHub website.

## 1. Create the repository

1. Sign in to GitHub.
2. Select **New repository**.
3. Enter the repository name: `Al-Yasmin-Hotel-Wireless-Network-Security`.
4. Choose **Public** only after reviewing `docs/SECURITY-REVIEW.md`.
5. Leave the options to add a README, `.gitignore`, and license unchecked. This package already includes a README and `.gitignore`.
6. Create the repository.

## 2. Extract the package

Download and extract `Al-Yasmin-Hotel-Wireless-Network-Security-GitHub.zip` on your computer.

The ZIP contains the repository folder. Upload the contents of that folder, not the ZIP file alone.

## 3. Upload files

Use **Add file → Upload files** in the new repository. Upload the root files and the contents of each subfolder. If the browser uploader does not preserve a folder, open/create the corresponding folder in GitHub and upload its files there.

The six diagrams must remain inside `diagrams/` so the image links in `README.md` work.

## 4. Verify the repository

After committing:

- Open `README.md` and confirm the network diagram appears.
- Open each Markdown document under `docs/`.
- Confirm the six diagrams open.
- Confirm there are no passwords, student identifiers, or unredacted screenshots.

## 5. Add the Packet Tracer file later

The original `.pkt` file is not in this package because it has not yet been inspected. Add it to `packet-tracer/` only after it has been sanitized and reopened successfully in Cisco Packet Tracer 9.

If the `.pkt` file is too large for GitHub's browser upload limit, use Git LFS or another supported method. Do not split the `.pkt` file into arbitrary pieces.
