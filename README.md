Windows Endpoint Vulnerability Assessment & SOC Investigation Using Wazuh

A hands-on cybersecurity lab project demonstrating Windows endpoint monitoring, vulnerability assessment, security event triage, remediation, and File Integrity Monitoring using Wazuh Cloud.

Project Overview

This project involved deploying a Windows endpoint to Wazuh Cloud, investigating vulnerability findings, reviewing security events, testing File Integrity Monitoring, and performing software vulnerability remediation.

The objective was to develop practical SOC analysis skills through evidence-based investigation and documentation.

Lab Environment

Component| Details
SIEM/XDR Platform| Wazuh Cloud
Endpoint| Windows 10 Pro
Agent Name| CyberHoney-Windows-Endpoint
Agent ID| 001
FIM Test Directory| Windows SOC-Lab folder

Key Activities & Outcomes

1. Vulnerability Assessment

- Reviewed vulnerability findings across Critical, High, Medium, Low, and Informational severity levels.
- Investigated selected IIS, Hyper-V, and Chrome vulnerability findings.
- Checked endpoint configuration to assess component applicability.
- Documented findings requiring further verification.

2. Vulnerability Remediation

- Identified an outdated Google Chrome installation.
- Updated Chrome from version "159.0.8154.59" to "159.0.8154.113".
- Checked the Wazuh dashboard after remediation.
- Observed that the monitored endpoint's current vulnerability view displayed "No vulnerabilities found."

3. File Integrity Monitoring

- Configured a Windows directory for real-time FIM monitoring.
- Created a controlled test file.
- Modified and deleted the file.
- Successfully observed File Modified and File Deleted events in Wazuh.

4. Security Event Triage

Reviewed selected Windows events involving:

- User logoff activity.
- Windows Clipboard User Service.
- Claude application-related service activity.

Where evidence was insufficient, findings were documented as requiring further validation rather than being labelled definitively benign or malicious.

Investigation Reports

Detailed investigation documents:

- "Chrome Vulnerability Investigation" https://github.com/cyberhoney1001/Wazuh-Windows-SOC-Investigation/blob/main/Investigations/Chrome-Vulnerability-Investigation.md
- "IIS Vulnerability Investigation" https://github.com/cyberhoney1001/Wazuh-Windows-SOC-Investigation/blob/main/Investigations/IIS-Vulnerbility-Investgation.md
- "Hyper-V Vulnerability Investigation" https://github.com/cyberhoney1001/Wazuh-Windows-SOC-Investigation/blob/main/Investigations/Hyper-V-Vulnerability-Investgation.md
- "File Integrity Monitoring Investigation" https://github.com/cyberhoney1001/Wazuh-Windows-SOC-Investigation/blob/main/Investigations/File-Integrity-Monitoring-Investgation.md
- "Windows Security Event Triage" https://github.com/cyberhoney1001/Wazuh-Windows-SOC-Investigation/blob/main/Investigations/Windows-Security-Event-Triage.md

Evidence

Supporting screenshots and evidence are organised in the repository:

- Agent Deployment
- Vulnerability Assessment
- FIM Events
- Remediation

See "Evidence Index" (Evidence.md).

Skills Demonstrated

- SIEM monitoring with Wazuh
- Windows endpoint security
- Vulnerability assessment
- Security event triage
- File Integrity Monitoring
- Vulnerability remediation
- Evidence collection and technical documentation
- Security analysis and reporting

Key Takeaways

This project strengthened my ability to investigate security findings beyond dashboard alerts, validate endpoint configurations, document uncertainty, perform remediation, and verify observed outcomes.

It also reinforced the importance of evidence-based security analysis.

Disclaimer

This was a controlled personal lab project conducted for educational and portfolio purposes. Findings and conclusions are based on the available endpoint evidence and investigation scope. Preliminary assessments are distinguished from confirmed results.

Author

Akinsuru Pamela

Cybersecurity | SOC Analysis | Network Security
