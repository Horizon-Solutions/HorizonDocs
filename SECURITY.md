# Security Policy

## Overview

Horizon Solutions is committed to ensuring the security of our systems and the protection of data entrusted to us by our customers and partners. This policy outlines our vulnerability disclosure process, incident response approach, and security contacts — in alignment with our ISO 27001 Information Security Management System (ISMS) and SOC 2 Trust Services Criteria.

---

## Supported Versions

The following versions of our products and services currently receive security updates:

| Product / Service        | Supported |
|--------------------------|-----------|
| Latest stable release    | ✅ Yes    |
| Previous major release   | ✅ Yes (critical fixes only) |
| Older releases           | ❌ No     |

---

## Reporting a Vulnerability

**Do not report security vulnerabilities through public GitHub issues.**

If you discover a security vulnerability, please disclose it responsibly by emailing:

📧 **security@horizonsolutions.ai**

Please include the following in your report:
- Description of the vulnerability and its potential impact
- Steps to reproduce (proof of concept, if available)
- Affected product/service and version
- Any suggested remediation

We treat all reports in strict confidence. Your personal information will not be shared without your explicit consent.

---

## Response Timeline

| Stage                              | Target Timeframe |
|------------------------------------|------------------|
| Acknowledgement of report          | Within 48 hours  |
| Initial severity assessment        | Within 5 business days |
| Remediation plan communicated      | Within 10 business days |
| Critical vulnerability patched     | Within 30 days   |
| Non-critical vulnerability patched | Within 90 days   |

These timelines align with Horizon Solutions' Incident Response Procedure (IRP-001) under our ISO 27001 ISMS and SOC 2 CC7.3 commitments.

---

## Security Incident Response

Horizon Solutions maintains a formal Incident Response Plan. Upon confirmed security incidents:

1. **Detection & Triage** — Incidents are classified by severity (Critical / High / Medium / Low).
2. **Containment** — Affected systems are isolated to limit impact.
3. **Eradication & Recovery** — Root cause is addressed; systems are restored from verified clean state.
4. **Post-Incident Review** — A lessons-learned review is conducted within 14 days.
5. **Notification** — Affected customers are notified in accordance with contractual and regulatory obligations.

---

## Scope

This policy applies to:
- All Horizon Solutions production systems and APIs
- Customer-facing web applications and portals
- Internal tools and infrastructure

**Out of scope:**
- Third-party services and integrations not operated by Horizon Solutions
- Social engineering attacks
- Denial-of-service attacks

---

## Security Controls

Horizon Solutions maintains the following controls relevant to this policy:

- **ISO/IEC 27001:2022** certification (or in-scope for certification)
- **SOC 2 Type II** audit compliance
- Vulnerability scanning and penetration testing performed at least annually
- Access controls enforced on a least-privilege basis
- Encryption of data in transit (TLS 1.2+) and at rest (AES-256)
- Security awareness training for all employees

---

## Contact

| Role                          | Contact                          |
|-------------------------------|----------------------------------|
| Security Team                 | info@horizonsolutions.ai     |
| Data Protection Officer (DPO) | info@horizonsolutions.ai          |
| General Enquiries             | info@horizonsolutions.ai         |

For urgent security matters, please mark your email subject line: `[URGENT SECURITY]`

---

## Policy Review

This Security Policy is reviewed at least annually as part of Horizon Solutions' ISMS management review cycle, and updated when significant changes occur to our systems or risk posture.

*Last reviewed: December 2026*  
*Policy owner: Information Security Team, Horizon Solutions*
