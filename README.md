# Phishing Email Analysis and Incident Response

## Project Overview

This hands-on cybersecurity project involved investigating a simulated phishing email impersonating Northwind Bank.

The investigation focused on email authentication, social engineering, suspicious hyperlinks, threat intelligence and cybersecurity risk assessment within a controlled Windows 10 virtual environment.

## Project Objectives

- Verify email evidence integrity using SHA-256 hashing.
- Investigate email headers and authentication results.
- Identify social engineering techniques and suspicious hyperlinks.
- Analyse potential indicators of compromise (IOCs).
- Assess security risks and recommend mitigation measures.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Oracle VirtualBox | Controlled virtual environment |
| Windows 10 | Investigation environment |
| PowerShell | SHA-256 hash verification |
| Notepad | Raw email and header analysis |
| VirusTotal | IP reputation and WHOIS investigation |
| MXToolbox | Sender domain investigation |

## Investigation Methodology

1. Downloaded a synthetic phishing email sample.
2. Created a working copy and verified evidence integrity using SHA-256 hashing.
3. Manually examined the email headers and message body.
4. Analysed SPF, DKIM and DMARC authentication results.
5. Identified social engineering techniques and misleading hyperlinks.
6. Investigated the source IP address using VirusTotal.
7. Investigated the sender domain using MXToolbox.
8. Documented simulated indicators of compromise.
9. Conducted a risk assessment and developed security recommendations.

## Key Findings

| Indicator | Result |
|---|---|
| Impersonated organization | Northwind Bank |
| Evidence integrity | SHA-256 hashes matched |
| SPF | Fail |
| DKIM | None |
| DMARC | Fail |
| Source IP address | 203.0.113.45 |
| VirusTotal detections | 0/92 |
| IP classification | Reserved TEST-NET-3 address |
| Sender domain | Reserved .example domain |
| MXToolbox results | No name servers found |
| Suspected objective | Credential theft |

The simulated email used impersonation, fear and urgency to pressure the recipient into verifying their password.

The displayed hyperlink differed from its actual IP-based HTTP destination, indicating a simulated credential phishing attempt.

The absence of VirusTotal detections does not establish that an email is safe.

## Incident Classification and Risk Assessment

| Category | Assessment |
|---|---|
| Incident ID | PHISH-001 |
| Incident type | Credential phishing |
| Potential likelihood | High |
| Potential impact | High |
| Potential risk rating | High |
| Analyst confidence | High |
| Actual impact | None |
| Investigation status | Closed |

The potential risk rating represents a qualitative assessment of a comparable real-world phishing attack, rather than the actual risk posed by the synthetic sample.

Potential business impacts include unauthorized account access, financial loss and exposure of sensitive information.

## Security Recommendations

- Quarantine identified phishing emails.
- Block confirmed malicious indicators.
- Implement multifactor authentication (MFA).
- Strengthen SPF, DKIM and DMARC configurations.
- Conduct regular phishing awareness training.
- Establish suspicious email reporting procedures.
- Monitor accounts for unauthorized activity.

## Project Files

| File | Description |
|---|---|
| [Incident Report](Phishing-Email-Incident-Report.pdf) | Complete investigation report containing findings, IOC documentation, risk assessment, recommendations and supporting screenshots |

## Skills Demonstrated

- Phishing email analysis
- Email authentication analysis
- Threat intelligence
- Evidence integrity verification
- Social engineering identification
- Risk assessment
- Security control recommendations
- Incident response and technical reporting

## Investigation Limitations

Google Messageheader was unable to parse the training sample, so manual header analysis was performed instead.

The authentication results were simulated, and the sample used reserved domains and IP addresses. These indicators do not represent confirmed malicious infrastructure.

## References

- [Phishing Email Training Sample](https://github.com/Ash86-cpu/phishing-email-analyzer/blob/main/samples/credential_phish.eml)
- [VirusTotal](https://www.virustotal.com/)
- [MXToolbox](https://mxtoolbox.com/)
- [Google Messageheader](https://toolbox.googleapps.com/apps/messageheader/)

## Disclaimer

This project was conducted using a synthetic phishing email within a controlled virtual environment for educational and professional development purposes. No actual security compromise occurred.
