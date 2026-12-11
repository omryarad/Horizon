# Security

Horizon has an accessibility service (key presses only) and can install apps you confirm, so security reports matter.

## Reporting a vulnerability
Please do **not** open a public issue. Use **Security → Report a vulnerability** in this repository. Include the Horizon version (Settings › Updates and transfer), the streamer model and Android version, and steps to reproduce.

## Verifying a download
- Download only from this repository's **Releases**.
- Each release has `SHA256SUMS.txt`:
  ```sh
  shasum -a 256 -c SHA256SUMS.txt          # macOS / Linux
  Get-FileHash Horizon.apk -Algorithm SHA256   # Windows
  ```
- Every official build is signed with the same key. Its certificate SHA-256:
  ```
  35:f6:47:d5:3a:a7:a6:69:fd:5e:cf:c9:09:b0:1c:eb:f0:9b:a0:f6:07:51:4d:f2:17:3c:61:bf:99:f4:dd:ff
  ```
  Check with `apksigner verify --print-certs Horizon.apk`.
- Horizon's own updater checks the same things before Android asks you to confirm: exact size and SHA-256 from the release's `update.json`, package `dev.horizon.tv`, the same signing key as the installed Horizon, and a newer version. Android itself refuses an update signed with another key.

## What Horizon never does
Root, change firmware, disable system apps, change network or system settings, install anything without your confirmation, read screen content, or send data about you.
