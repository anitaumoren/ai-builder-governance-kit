# Security Policy

Security reports and accidental key leaks are handled privately so risks get fixed before they spread.

## Reporting a Vulnerability

**Do not open a public GitHub Issue for security bugs.**

Submit reports privately through the **Security > Advisories > Report a vulnerability** tab on this repository. That keeps exploit details hidden until a fix is ready.

Include the affected version, steps to reproduce, and what could break. If GitHub Private Vulnerability Reporting is turned off on a fork or downstream project, reach out to the maintainers through the contact email on the organization profile before posting anything publicly.

## Accidental API Key or Secret Leaks

If someone accidentally posts an API key, access token, or `.env` file in a public issue, PR, or chat channel:

1. Delete or hide the post right away.
2. Revoke and rotate the exposed key immediately with the provider.
3. Treat any key posted in public as compromised, even if it was deleted within seconds.

Accidental leaks are treated as urgent fixes, not rule breaks.

## Response Times

*Response times apply during staffed hours. After-hours critical issues trigger temporary slow mode or thread locks until an on-call maintainer is online.*

| Severity | Examples | Initial Response | Owner |
| :--- | :--- | :--- | :--- |
| **Critical** | Active exploit, credential theft, supply-chain compromise, malicious MCP or script execution. | 15 to 30 minutes | Security Lead & Core Maintainers |
| **High** | Reproducible bug in default setups, leaked production keys. | Within 2 hours | Lead Community Manager & Security Lead |
| **Standard** | Low-impact bug, hardening idea, documentation fix. | Within 48 hours | Maintainer Triage Team |

## Supported Versions

Only the latest release and the `main` branch get active security updates.
