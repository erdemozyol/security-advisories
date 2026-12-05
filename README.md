# Security Advisories

Security research on open-source software by **Erdem Özyol**.

I audit open-source code, reproduce my findings in a local lab, and report them privately to the maintainers. This repository lists **published** advisories only. It is not my full record: more reports are confirmed or still under coordinated disclosure, and I add them here once they are published.

## Published CVEs

| CVE | Software | Vulnerability | Severity |
|---|---|---|---|
| [CVE-2026-141091](https://www.cve.org/CVERecord?id=CVE-2026-141091) | Seamless Donations (WordPress plugin) ≤ 5.3 | Unauthenticated SQL injection (CWE-89) | Critical · 9.3 |
| [CVE-2026-129054](https://www.cve.org/CVERecord?id=CVE-2026-129054) | AcyMailing SMTP Newsletter (WordPress plugin) ≤ 11.1.0 | Sensitive data exposure (CWE-201) | High · 7.5 |

Both CVEs were assigned by Patchstack and are credited to me through the Patchstack Bug Bounty Program. Details: [CVE-2026-141091 on Patchstack](https://patchstack.com/database/wordpress/plugin/seamless-donations/vulnerability/wordpress-seamless-donations-plugin-5-3-sql-injection-vulnerability) · [CVE-2026-129054 on Patchstack](https://patchstack.com/database/wordpress/plugin/acymailing/vulnerability/wordpress-acymailing-smtp-newsletter-plugin-11-1-0-sensitive-data-exposure-vulnerability)

## Published GitHub Security Advisories

| Advisory | Software | Vulnerability | Severity |
|---|---|---|---|
| [GHSA-vwxq-54wj-9m59](https://github.com/fluidd-core/fluidd/security/advisories/GHSA-vwxq-54wj-9m59) | Fluidd ≤ 1.38.0 (fixed in 1.38.1) | Network restriction of the sandboxed evaluation worker can be bypassed (nested Worker, Cache API) | Medium · 6.1 |

Fluidd is a web interface for the Klipper 3D-printer firmware. The maintainer published the advisory with credit to me and requested a CVE from GitHub, which has not been assigned yet.

## How I work

- **Private first.** I report through GitHub private vulnerability reporting, the vendor's security contact, or a bug bounty platform. I publish nothing before a fix is released or the maintainer agrees.
- **Reproduced, not guessed.** I reproduce findings in a clean local lab, and where it applies, I add a control request that shows the normal path is blocked.
- **Useful to maintainers.** My reports give the affected versions, the root cause in the source and a minimal proof of concept. Where it helps, they also include a suggested fix.
- **AI-assisted, transparently.** My research is done with Claude (Claude Code), and I say so in my reports. Findings are reproduced in a lab before they are sent, and I take responsibility for every report.

## Contact

- Patchstack: [researcher profile](https://patchstack.com/database/researchers/6898ebd3-d0ef-44a8-bab2-4cf374d2282b)
- LinkedIn: [linkedin.com/in/erdemozyol](https://www.linkedin.com/in/erdemozyol)
