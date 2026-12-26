Windows Endpoint Vulnerability Assessment and SOC Investigation Using Wazuh

Analyst: Akinsuru Pamela
Project period: December 2026
Project type: Practical SOC and Endpoint Security Lab
Platform: Wazuh Cloud

---

1. Executive Summary

This project involved deploying and monitoring a Windows endpoint using Wazuh Cloud to gain practical experience in vulnerability assessment, endpoint monitoring, security event triage, and File Integrity Monitoring (FIM).

The Wazuh vulnerability dashboard reported 1,539 findings across five severity levels. Rather than investigating every finding individually, representative alerts were selected for investigation and validation.

The project also involved testing file integrity monitoring, reviewing routine Windows activity, and remediating an outdated Google Chrome installation.

The assessment focused on understanding what the alerts represented, determining whether they applied to the monitored endpoint, and documenting appropriate security recommendations.

2. Project Objectives

- Deploy and connect a Windows endpoint to Wazuh Cloud.
- Review vulnerability findings across different severity levels.
- Investigate selected CVEs and validate their applicability.
- Monitor endpoint file activity using FIM.
- Distinguish routine system activity from potentially suspicious events.
- Perform application vulnerability remediation.
- Document investigation results and recommendations.

3. Lab Environment

Component| Configuration
SIEM/XDR| Wazuh Cloud
Endpoint| Windows 10 Pro
Windows version| 21H2
OS build| 19044.1288
Wazuh agent| CyberHoney-Windows-Endpoint
Agent ID| 001
Agent status| Active
Monitored directory| C:\Users\user\Desktop\SOC-Lab

4. Vulnerability Dashboard Overview

The vulnerability dashboard displayed the following findings:

Severity| Number of findings
Critical| 20
High| 181
Medium| 888
Low| 437
Informational| 13
Total| 1,539

These figures represent vulnerability findings reported by Wazuh, not confirmed attacks or security incidents.

A representative selection was investigated to understand severity, applicability, and remediation requirements.

5. Vulnerability Investigations

5.1 Critical Finding — CVE-2026-128142

Affected technology: Windows Internet Information Services (IIS)
Wazuh severity: Critical

The vulnerability is described as a heap-based buffer overflow in Windows IIS that could allow remote code execution.

Endpoint validation:

- Windows version: Windows 10 21H2.
- OS build: 19044.1288.
- IIS optional feature: Unchecked.
- Service validation command: "sc query W3SVC".
- Result: "FAILED 1060".

Analysis:

The operating system build matched the affected build range reported for this vulnerability. However, the IIS optional feature was not enabled, and the IIS World Wide Web Publishing Service was not registered on the endpoint.

This suggested that the IIS-specific component might not be applicable in the endpoint's current configuration.

Assessment: Potentially not applicable in the current configuration. Further component-level validation is required before formally closing the finding.

Recommendation: Verify the affected component requirements and maintain Windows security updates. Reassess if IIS is installed in the future.

Reference: "NVD — CVE-2026-128142" (https://nvd.nist.gov/vuln/detail/CVE-2026-128142)

5.2 High Finding — CVE-2026-118284

Affected technology: Windows Hyper-V
Wazuh severity: High

The vulnerability involves a use-after-free condition in Windows Hyper-V that could allow an authorised attacker to execute code locally.

Endpoint validation:

Component| Result
Hyper-V| Unchecked
Virtual Machine Platform| Checked
Windows Hypervisor Platform| Unchecked
VMMS service| Not found
"sc query vmms"| FAILED 1060
System information| Hypervisor detected

Analysis:

The full Hyper-V optional feature was not enabled, and the VMMS service was not registered.

However, Virtual Machine Platform was enabled, and Windows reported that a hypervisor had been detected.

The Windows 10 21H2 build number, 19044.1288, falls within the affected version range published in the CVE record.

The feature checks alone were insufficient to establish whether the vulnerable component was present or absent.

Assessment: Potentially applicable based on the operating system build. Component-level applicability requires further confirmation.

Recommendation: Verify the affected Windows component and apply the appropriate vendor security update.

Reference: "CVE.org — CVE-2026-118284" (https://www.cve.org/CVERecord?id=2026-118284)

5.3 Medium Finding — CVE-2026-153257

Affected application: Google Chrome
Wazuh severity: Medium

The vulnerability involves incomplete cleanup in Google Chrome's PDF functionality, potentially allowing a remote attacker to bypass web origin policy through a crafted HTML page.

Initial application version: 159.0.8154.59

Reported fixed version threshold: 159.0.8154.107

Endpoint validation:

The installed Chrome version was below the reported fixed version threshold.

Remediation performed:

1. Opened Chrome settings.
2. Checked for available updates.
3. Installed the available update.
4. Relaunched the browser.
5. Verified the updated version.

Updated application version: 159.0.8154.113

The updated version was above the reported fixed version threshold.

Assessment: Application update successfully performed. A subsequent Wazuh vulnerability scan is required to confirm that the finding has cleared.

Security significance: This investigation demonstrated practical vulnerability identification, version validation, application updating, and post-remediation verification planning.

References:

- "CVE.org — CVE-2026-153257" (https://www.cve.org/CVERecord?id=2026-153257)
- "Google Chrome security release" (https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_0515809033.html)

6. File Integrity Monitoring Investigation

One of the main practical outcomes of this project was successfully observing File Integrity Monitoring events in Wazuh.

A test directory was created on the Windows endpoint:

"C:\Users\user\Desktop\SOC-Lab"

A test company record file was created in the monitored location.

During testing, Wazuh displayed two relevant events:

- File Modified
- File Deleted

Analysis:

The File Modified event demonstrated that Wazuh detected a change to the monitored file.

The File Deleted event demonstrated that Wazuh detected the removal of the file.

These events confirmed that File Integrity Monitoring was functioning for the tested file.

Security relevance:

FIM helps security analysts identify changes to important files, including sensitive records, configuration files, and application files.

It can support investigations into unexpected modifications, unauthorised deletion, and possible file tampering.

Limitation: FIM detects file changes but does not independently establish who performed the action or whether it was malicious. Additional endpoint and Windows audit evidence would be required for attribution.

7. Security Event Triage

Selected low, medium, and informational events were also reviewed.

7.1 Medium Event — Windows Clipboard User Service

Service: "cbdhsvc_4d758f1"

The service corresponds to the legitimate Windows Clipboard User Service.

The associated alert was described as involving a deleted security identifier.

Preliminary assessment: The service itself is legitimate Windows functionality. However, the exact deletion event requires validation using its Windows Event ID and full event message before it can be classified as routine clipboard activity.

7.2 Low Event — Claude System Service

Detected service: Claude

The endpoint owner confirmed that the Claude application had intentionally been installed.

Preliminary assessment: Likely legitimate application-related activity.

Further validation: The service executable path and digital signature should be checked before formally closing the finding as benign.

7.3 Informational Event — User Logoff

Event: User logged out
Account: "user"

The event was consistent with routine Windows user-session activity.

Preliminary assessment: Likely benign. No evidence of malicious activity was established from the event description alone.

8. Key Outcomes

The project demonstrated:

- Successful deployment and connection of a Windows endpoint to Wazuh Cloud.
- Review of vulnerability findings across five severity levels.
- Investigation of representative Critical, High, and Medium findings.
- Validation of vulnerability findings against endpoint configuration and application versions.
- Identification of a potentially non-applicable IIS-related finding.
- Identification of an unresolved Windows virtualization-related finding.
- Successful Chrome application update.
- Successful detection of file modification and deletion through FIM.
- Preliminary triage of Windows service and user-session events.

9. Limitations

The assessment had the following limitations:

1. Not all 1,539 vulnerability findings were individually investigated.
2. Some findings require further component-level validation.
3. The exact Windows event details for the clipboard-related alert were not established.
4. The Claude service executable and digital signature were not verified.
5. A post-remediation Wazuh vulnerability scan is still required.
6. FIM did not independently establish user attribution for file operations.

These limitations are important when interpreting the findings and determining the next steps.

10. Recommendations

Based on the investigations, the following actions are recommended:

1. Maintain Windows security updates and use a supported operating system version.
2. Keep installed applications updated.
3. Validate vulnerability findings against actual installed components and versions.
4. Investigate unexpected file modifications and deletions.
5. Verify unfamiliar system services using executable paths and digital signatures.
6. Review Windows security audit events when investigating account or security identifier changes.
7. Perform follow-up vulnerability scans after remediation.
8. Continue endpoint monitoring through Wazuh.

11. Conclusion

This project provided practical experience in SIEM-based endpoint monitoring, vulnerability assessment, security event triage, and File Integrity Monitoring.

Rather than treating every Wazuh alert as evidence of an attack, selected findings were investigated against actual endpoint configurations and application versions.

The successful detection of file modification and deletion demonstrated the practical value of FIM. The Chrome update demonstrated an actionable application vulnerability remediation process.

The project strengthened practical understanding of how SOC analysts monitor endpoints, investigate alerts, assess risk, and recommend appropriate security actions.

---

Project status: Initial investigation and documentation completed. Outstanding validation and post-remediation scanning are identified in the limitations section.
