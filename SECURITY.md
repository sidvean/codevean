# Security Policy

## Reporting a Vulnerability

Please report suspected security vulnerabilities privately by emailing **[sidvean@gmail.com](mailto:sidvean@gmail.com)**.

Include the affected Codevean version, Android version and device model, the impact you observed, and clear reproduction steps. Please do not publish an unpatched vulnerability in a public issue.

We will review the report, work to reproduce the issue, and coordinate a fix and disclosure with the reporter.

## Security Model

Codevean includes several safeguards:

- **Verified downloads:** release APKs and Veanter rootfs downloads are checked using SHA-256 hashes.
- **Core approval gates:** file and shell tool actions performed by the Core coding agent require explicit approval at designated action gates.
- **WebView previews:** previews run in isolated WebView contexts.
- **No root required:** Veanter provides its embedded `arm64` Debian Linux environment without requiring root access on the Android device.

## Scope

Please report vulnerabilities that could affect Codevean users, their projects, local files, credentials, update integrity, or the embedded terminal environment.
