# Security Policy

## Responsible disclosure
Please do **not** disclose exploitable security issues in a public issue or pull request. If GitHub's Security tab offers **Report a vulnerability**, use that private channel. Otherwise, arrange a private contact channel with the repository owner before sharing exploit details. Include affected version or commit, reproduction steps, impact, and mitigations where possible.

No response-time or remediation SLA is claimed.

## Security principles
- Store credentials outside version control; use environment variables or approved secret storage.
- Give agents, CI, and integration accounts the least privilege they need.
- Treat prompt inputs, external content, and tool results as untrusted.
- Require human review for sensitive changes, publication, permissions, and production releases.
- Never treat an LLM response, passing test suite, or this document as a security certification.
- Avoid publishing logs containing secrets, personal information, or confidential data.

## Status
This repository documents an evolving experimental implementation. Security capabilities described in the code or README have not been independently certified here.
