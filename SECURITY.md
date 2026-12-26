## Security Policy

#### Scope & Approach

Security in µSystems is built into the design rather than bolted on afterward, though no software is free of bugs or unforeseen seams. External code contributions are not accepted, but reproducible security research and vulnerability disclosures are encouraged and credited publicly.

#### Supported Versions

Only the latest commit on the `main` branch of each repository is maintained for security fixes.

#### Reporting a Vulnerability

Do **not** report security vulnerabilities through public GitHub Issues or Pull Requests.

1. Open the **Security** tab of the affected repository.
2. Click **Report a vulnerability** to start a private advisory draft.
3. Include:
   - **Description:** What breaks and what impact it has.
   - **Proof of Concept:** Minimal code, inputs, or steps to reproduce reliably.
   - **Affected Component:** Relevant syscalls, kernel paths, memory structures, or modules.

If Private Vulnerability Reporting is unavailable, send a GPG-encrypted email:
- **Email:** `tralsesec@gmail.com`
- **PGP Key ID:** `0x6356373DAFD25E17` (on `keys.openpgp.org`)

#### What to Expect

- **Initial Response:** Typically within 72 hours.
- **Triage & Verification:** The issue is analyzed and reproduced.
- **Fix & Release:** Valid vulnerabilities are patched in-house as quickly as the fix can be verified.
- **Credit & CVE Attribution:** Verified reports receive public credit in release notes and commit logs, co-authorship on the GitHub Security Advisory, and CVE assignment via GitHub Advisory where impact warrants it.
