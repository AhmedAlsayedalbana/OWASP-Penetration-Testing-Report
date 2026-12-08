# OWASP Top 10 Penetration Testing Report

Black-box penetration test of a Damn Vulnerable Node.js Application, assessed against the OWASP Top 10 (2021) standard with OWASP ZAP, Postman, and manual browser-based testing.

## Executive summary
Phase 1 (Initial Discovery) identified **10 exploitable vulnerabilities** demonstrating systemic weaknesses in authentication, authorization, input validation, and error handling — including paths to administrator takeover, remote command execution, database compromise, sensitive file disclosure, and denial of service. Overall security posture: **CRITICAL**.

## Selected findings
- **Broken Access Control — vertical privilege escalation** (A01, Critical): any authenticated user can promote arbitrary users to administrator via `/v1/admin/promote/{user_id}`
- **Broken Access Control — IDOR** (A01, High): profile access without ownership verification exposes other users' personal data
- **SQL Injection** (A03, Critical): unsanitized input concatenated into SQL queries in `/v1/search/name/{input}`
- **Command Injection / RCE** (A03, Critical): system commands executed with unsanitized input in `/v1/status/{host}`

Each finding in the full report includes the endpoint, attack payload, full request, impact, OWASP category, severity, and risk metrics.

## Full report
The complete assessment report is included in this repository: `Ahmed_Penetration_Testing_Report_OWASP.pdf.pdf`

## Tools & standard
OWASP ZAP, Postman, manual testing — OWASP Top 10 (2021).
