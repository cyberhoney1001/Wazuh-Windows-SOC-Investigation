File Integrity Monitoring Investigation

1. Overview

- Investigation type: File Integrity Monitoring (FIM)
- Tool: Wazuh Cloud
- Endpoint: CyberHoney-Windows-Endpoint
- Agent ID: 001
- Monitored directory: "C:\Users\user\Desktop\SOC-Lab"
- Status: Successful detection of test file changes

2. Objective

The objective was to configure and test Wazuh File Integrity Monitoring on a Windows endpoint to determine whether changes to files in a monitored directory could be detected and reported.

3. Configuration

A test directory named "SOC-Lab" was created on the Windows desktop.

The directory was added to the Wazuh agent's FIM monitoring configuration with real-time monitoring enabled.

The Wazuh agent was active and successfully completed its FIM synchronization process.

Agent log messages included:

- Starting FIM synchronization.
- Nothing to send.
- Finished successfully.

4. Testing and Observations

A test company-record file was created inside the monitored directory.

I subsequently modified and deleted the test file to generate file activity.

Wazuh displayed corresponding events:

- File Modified
- File Deleted

These events demonstrated that Wazuh could detect the tested file changes within the monitored directory.

5. Analysis

The successful detection of modification and deletion events confirmed that the FIM configuration was functioning for the test file.

However, these events alone do not identify who performed the changes or establish malicious intent.

The exercise demonstrated how file integrity monitoring can help security analysts identify unexpected changes to important files and directories.

6. Evidence to Attach

- Screenshot of the active Wazuh agent.
- Screenshot of the FIM monitored directory configuration.
- Screenshot of the File Modified event.
- Screenshot of the File Deleted event.
- Screenshot of the test directory on Windows.

7. Key Learning Outcomes

- Configuring a Windows directory for FIM monitoring.
- Understanding real-time file integrity monitoring.
- Generating controlled file modification and deletion events.
- Reviewing and interpreting file activity in Wazuh.
- Distinguishing between detected activity and confirmed malicious behaviour.

8. Conclusion

The exercise successfully demonstrated Wazuh File Integrity Monitoring on a Windows endpoint.

The platform detected the controlled modification and deletion of a test file, demonstrating the practical value of FIM in endpoint security monitoring and investigation.
