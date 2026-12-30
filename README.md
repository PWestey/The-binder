# The Binder

A family continuity and emergency-finance reference. This is an early, generic prototype: **no actual household data belongs in this public repository**.

## Run the app

Open `index.html` in a trusted modern desktop browser, or serve it locally (for example, `python3 -m http.server 8000` and visit `http://localhost:8000`). HTTPS or a secure local browser context is required for Web Crypto. A public Pages deployment is appropriate for fictional demo data only until the code has been independently reviewed and a secure release process established.

1. Create a unique strong passphrase (at least 16 characters; preferably a randomly generated multiword passphrase).
2. Fill the emergency plan and family overview, then work through the sections and readiness checklist.
3. Use Backup & settings to download the encrypted backup. Store it separately and test a restore on another device with the backup passphrase.
4. Use Print binder to select sections and print or save a readable PDF. Store printed copies securely. Never place a private backup or PDF in this repository.

## Design and research

See [PLAN.md](PLAN.md) for research sources, scope, priorities and implementation decisions.

## Security model and limitations

- The passphrase derives an AES-256-GCM encryption key using PBKDF2-SHA-256 (600,000 iterations, random 16-byte salt). Every encrypted write uses a fresh random 12-byte IV. Only the ciphertext envelope is persisted locally.
- No server, telemetry, network requests, external libraries, or account integration. The app uses localStorage and requires a working secure browser context. The cleartext exists in the unlocked browser's memory and UI; manual or 10-minute idle lock clears the app's live state on a best-effort basis.
- An HTML password prompt alone is not encryption. Even encrypted local storage cannot protect against malicious app updates, compromised browser/OS, extensions, someone using an unlocked session, or a weak passphrase.
- Use a verified, trusted offline version and test exports before storing real records. This project has **not** undergone independent security review.
- Separate devices do not sync. A backup is a snapshot. Restoring replaces the local copy; always save the current copy first. Browser data can be deleted or lost. No password reset is available. Use a reputable password manager for emergency access, not this app for credentials.
- Print output is intentionally readable, not encrypted. No full account numbers, SSNs, passwords, PINs or recovery codes should be entered. Free-text fields do not automatically detect or redact private details.
- This project is a reference and checklist, not a will, trust, power of attorney, beneficiary designation or professional legal/financial advice.

## Tests

The browser smoke test is in `tests/smoke.cjs`. It requires Node.js, Playwright and a Chromium binary. Set `CHROMIUM_PATH` to its location (default: `/usr/bin/chromium`) and run `node tests/smoke.cjs`. Test only using fictional information. Browser and encryption tests should be repeated for any production release.
