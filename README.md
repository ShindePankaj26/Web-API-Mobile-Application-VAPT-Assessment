# Web, API & Mobile Application VAPT Assessment

## Project Overview

This project demonstrates practical Vulnerability Assessment and Penetration Testing (VAPT) across intentionally vulnerable web applications, REST APIs, Android applications, and local infrastructure.

The objective is to identify, validate, document, classify, and recommend remediation for application security vulnerabilities using industry-standard security testing tools.

## Assessment Targets

| Application | Assessment Type |
|---|---|
| OWASP Juice Shop | Web Application VAPT |
| OWASP crAPI | API Security Testing |
| DIVA Android | Mobile Application Security Testing |
| Local Docker Lab | Infrastructure Assessment |

## Tools & Technologies

- Burp Suite Community Edition
- OWASP ZAP
- Postman
- MobSF
- JADX
- Nmap
- Docker
- CVSS
- Git and GitHub

## Testing Methodology

1. Define scope and testing authorization.
2. Deploy vulnerable applications in an isolated lab.
3. Perform application reconnaissance.
4. Identify potential vulnerabilities.
5. Validate findings manually.
6. Assess security impact and severity.
7. Capture proof-of-concept evidence.
8. Prepare remediation recommendations.
9. Perform retesting where possible.
10. Generate final VAPT reports.

## Security Testing Areas

### Web Application Security
- SQL Injection
- Cross-Site Scripting
- Broken Access Control
- Authentication and Session Management
- Security Misconfiguration

### API Security
- Broken Object Level Authorization (BOLA)
- Broken Authentication
- Broken Function Level Authorization
- Excessive Data Exposure
- Input Validation
- Resource Consumption

### Mobile Application Security
- Insecure Data Storage
- Hardcoded Secrets
- Insecure Communication
- Android Manifest Misconfiguration
- Cryptographic Weaknesses

### Infrastructure Security
- Port and Service Discovery
- Service Version Identification
- Exposed Services
- Configuration Weaknesses

## Vulnerability Reporting

Each confirmed finding includes:

- Vulnerability ID
- Vulnerability description
- Affected endpoint or component
- Severity and CVSS score
- Proof-of-concept evidence
- Business impact
- Recommended remediation
- Retest status

## Evidence

Screenshots, sanitized requests, testing notes, and final reports are maintained in their respective folders.

## Important Disclaimer

All testing is conducted exclusively against intentionally vulnerable applications deployed in an isolated local environment.

This project is intended for cybersecurity education and authorized security assessment only.

## Project Status

In Progress – Findings and assessment results will be updated as testing is completed.

## References

- OWASP Juice Shop: https://owasp.org/www-project-juice-shop/
- OWASP crAPI: https://github.com/OWASP/crAPI
- OWASP API Security Top 10: https://owasp.org/API-Security/
- MobSF: https://github.com/MobSF/Mobile-Security-Framework-MobSF
- CVSS: https://www.first.org/cvss/
