IIS Vulnerability Investigation

1. Overview

- Investigation type: Endpoint vulnerability assessment
- Tool: Wazuh Cloud
- Affected component: Microsoft Internet Information Services (IIS)
- Vulnerability ID: CVE-2026-128142
- Severity reported by Wazuh: Critical
- Assessment: Component applicability not established

2. Initial Finding

Wazuh identified a critical vulnerability associated with IIS on the monitored Windows endpoint.

The endpoint was running Windows 10 Pro, version 21H2, OS build 19044.1288.

3. Investigation and Analysis

I investigated whether IIS was installed and running on the endpoint.

The following checks were performed:

Windows Features: IIS was completely unchecked.

Service check:

"sc query W3SVC"

Result:

"FAILED 1060: The specified service does not exist as an installed service."

These findings indicate that the IIS World Wide Web Publishing Service was not installed on the endpoint.

Although the operating system version appeared relevant to the vulnerability finding, the absence of the IIS feature and service raised questions about whether the vulnerable component was present.

4. Assessment

Based on the available evidence, IIS was not installed or enabled on the endpoint.

Therefore, the vulnerability's applicability to the current configuration could not be established.

This finding should not automatically be classified as a confirmed false positive. Further component-level verification would be required.

5. Evidence to Attach

- Wazuh vulnerability finding.
- Windows Features screenshot showing IIS unchecked.
- Command output showing the W3SVC service was not installed.
- Windows version and build information.

6. Key Learning Outcomes

- Investigating vulnerability findings beyond their dashboard severity.
- Checking whether an affected component is installed.
- Using Windows service queries to validate system configuration.
- Distinguishing between an OS-level match and actual component exposure.

7. Conclusion

This investigation demonstrated the importance of validating vulnerability applicability against the actual endpoint configuration rather than assuming that every detected vulnerability represents an exploitable weakness.
