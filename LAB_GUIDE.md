# Lab Guide: Phishing Investigation PHX-0427

**Time:** 1-2 hours | **Role:** Tier 1 SOC analyst | **Company:** Lakeshore Analytics (fictional)

## Scenario
On 22 Dec 2026 at 16:58 CST, Jordan Lee (Finance) reported a suspicious "MFA expiry" email.
Determine whether it is malicious, who was affected, how severe it is, and what should happen next.

## Safety rules
- Do not visit, "refang" or resolve any URL, domain or IP in `evidence/`.
- There is no real attachment. Only its metadata is provided.
- Never upload real emails or private files to VirusTotal; submissions can be shared with others.

## Free tools (browser only)
- Google Admin Toolbox Messageheader: https://toolbox.googleapps.com/apps/messageheader/
- VirusTotal: https://www.virustotal.com/
- MITRE ATT&CK: https://attack.mitre.org/
- Excel, Google Sheets or any text editor for the logs

## Tasks
| # | Task | Time | Save your work in |
|---|------|------|-------------------|
| 1 | Triage the email and sender | 10 min | report/investigation-report.md |
| 2 | Analyze headers, SPF, DKIM, DMARC | 20 min | report/investigation-report.md |
| 3 | Identify social engineering | 10 min | report/investigation-report.md |
| 4 | Analyze URL and attachment metadata; practice VirusTotal | 20 min | report/ioc-table.csv |
| 5 | Correlate mail, proxy and sign-in logs; build a UTC timeline | 25 min | report/investigation-report.md |
| 6 | Map to MITRE ATT&CK and assess severity | 15 min | report/mitre-mapping.md, severity-assessment.md |
| 7 | Containment, remediation, final write-up | 20 min | report/ and portfolio/ |

## VirusTotal note (Task 4)
The scenario's indicators are invented, so VirusTotal cannot tell you anything meaningful about them.
Practice the method with the harmless industry-standard EICAR antivirus test file, by SEARCHING its SHA-256:

`275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f`

Record the detection count, the names used and the date you checked. Label it as a practice lookup,
not as evidence in case PHX-0427. Do not download the EICAR file.
