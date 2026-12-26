Wazuh SOC Investigation — Evidence Index

This document provides an organised index of supporting evidence collected during the Windows endpoint vulnerability assessment and SOC investigation.

1. Agent Deployment

Folder: "Evidence/Agent-Deployment/"

Evidence to include:

- Wazuh agent installation and configuration.  <img width="1594" height="574" alt="first time in wazuh" src="https://github.com/user-attachments/assets/d6bca1c9-c6d4-4a04-ad16-66be735e63be" />

- Agent dashboard showing active status.   <img width="1589" height="462" alt="agent connected" src="https://github.com/user-attachments/assets/bd02722f-1d1b-477d-9396-c655d865f04d" />

- Endpoint identification showing agent name and ID.   <img width="1589" height="462" alt="agent connected" src="https://github.com/user-attachments/assets/bd02722f-1d1b-477d-9396-c655d865f04d" />


2. Vulnerability Assessment

Folder: "Evidence/Vulnerability-Assessment/"

Evidence to include:

- Wazuh vulnerability dashboard showing severity distribution.   <img width="1574" height="711" alt="threat dashboard" src="https://github.com/user-attachments/assets/a6822ba0-fcb7-4453-b5aa-886d8efaca28" />

- Critical IIS vulnerability finding. <img width="317" height="66" alt="wazuh project iis" src="https://github.com/user-attachments/assets/80378e94-88da-4b22-85fc-fc04982b5e5a" />
- Medium Chrome vulnerability finding. <img width="1276" height="166" alt="wazuh medium severity" src="https://github.com/user-attachments/assets/7567abde-d1a1-4255-a70e-a64c61330ade" />

3. File Integrity Monitoring

Folder: "Evidence/FIM-Events/"

Evidence to include:

- FIM monitored directory configuration. <img width="1236" height="277" alt="wazuh fim" src="https://github.com/user-attachments/assets/4896da69-69e4-4a8d-9f24-d11bba82c2a8" />


4. Remediation

Folder: "Evidence/Remediation/"

Evidence to include:

- Updated Chrome version: "159.0.8154.113".  <img width="724" height="142" alt="updated chrome" src="https://github.com/user-attachments/assets/39b70d8c-efdf-4321-9839-a419882c0a2c" />
- Follow-up Wazuh vulnerability scan, once completed.

5. Evidence Handling

All evidence should be collected from the actual lab environment.

Screenshots should retain relevant timestamps, event details, and system information where possible. Sensitive information should be redacted before public sharing.

6. Investigation Documentation

Detailed investigation reports are available in the "Investigations/" directory.

The main technical report is available in "Documentation/Technical-Report.md".
