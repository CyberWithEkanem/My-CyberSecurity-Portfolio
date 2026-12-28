# Threat Simulation and Security Testing

### Overview

This section documents the controlled security testing activities performed within the Wazuh SIEM laboratory environment.

The purpose of the exercises was to evaluate the ability of Wazuh to collect, detect and report suspicious activities occurring across Windows and Linux endpoints.

Several security scenarios were examined, including SSH authentication failures, Windows failed logon events, file modifications and deletions, and security event-log activities.

These exercises provided practical exposure to security event generation, alert monitoring and defensive security investigation.

### Objectives

The objectives of the threat simulation exercises were to:

1. Generate controlled security events within the lab environment.

2. Test Wazuh endpoint monitoring capabilities.

3. Observe failed authentication attempts.

4. Evaluate File Integrity Monitoring.

5. Investigate Windows Security Event ID 4625.

6. Examine security event-log activities.

7. Understand how security alerts support SOC investigations.

8. Document evidence and observations from each scenario.

### Components

1. Wazuh SIEM: Security monitoring and alert detection

2. Ubuntu Linux: Linux endpoint testing

3. Windows 11: Windows security event testing

4. Kali Linux: Security testing workstation

5. SSH: Remote authentication testing

6. Windows Event Viewer: Windows event investigation

7. Docker: Wazuh deployment

8. VirtualBox: Isolated testing environment 

### Practical Threat Simulation 

##### 1. SSH Brute-Force Attack

###### Objective: 

Examine how unsuccessful SSH authentication attempts are recorded and monitored.

###### Steps taken:

1. Used the Ubuntu endpoint as the controlled testing environment.
2. Generated unsuccessful SSH authentication attempts.
3. Examined authentication-related system logs.
4. Reviewed the corresponding events in the Wazuh Dashboard.
5. Investigated the failed authentication alerts.

###### Security Observations:

Repeated unsuccessful authentication attempts may indicate password guessing or unauthorized access attempts.

###### Relevant MITRE ATT&CK Technique:

T1110.001 – Password Guessing, where repeated password-guessing activity is established by the evidence.

##### 2. File Integrity Monitoring

###### Objective:

Evaluate Wazuh's ability to detect changes to monitored files and directories.

###### Steps taken:

1. Used a monitored endpoint.
2. Created or selected a test file within a monitored directory.
3. Modified the test file.
4. Deleted the test file.
5. Reviewed the resulting File Integrity Monitoring events in Wazuh.

###### Observed Security Events:

The Wazuh Dashboard displayed file-related security events, including: File deleted, Integrity checksum changed.

Security Significance: File Integrity Monitoring helps identify unauthorized or unexpected changes to important system files and directories.

##### 3. Windows Authentication Failures

###### Objective:

Investigate failed Windows authentication attempts through Wazuh.

###### Steps taken:

1. Used the Windows endpoint for controlled authentication testing.
2. Generated unsuccessful logon attempts.
3. Opened Windows Security logs.
4. Examined Event ID 4625.
5. Reviewed the corresponding security events in Wazuh.

###### Observed Event:

Windows Security Event ID 4625 – An account failed to log on.

Security Significance: Repeated failed logon events may indicate password guessing, account misuse or unauthorized access attempts.

###### Relevant MITRE ATT&CK Technique:

T1110 – Brute Force, when the evidence supports repeated credential-guessing activity.

##### 4. Windows Security Event-Log Monitoring

##### Objective: 

Understand how Wazuh monitors security-related event-log activities.

###### Steps taken:

1. Examined Windows Security event logs.
2. Preserved a backup of the Security event log as Security_Backup.evtx.
3. Conducted a controlled event-log monitoring exercise.
4. Reviewed the generated security events in Wazuh.
5. Examined the available evidence for event-log clearing activity.

Security Significance: Monitoring security event logs helps investigators identify suspicious activity, including potential attempts to remove or interfere with security evidence.

###### Relevant MITRE ATT&CK Technique:

T1070.001 – Clear Windows Event Logs, where the event evidence confirms that the logs were cleared.


### Commands and Investigation Tools

##### 1. Linux Authentication Log Investigation

"sudo tail -f /var/log/auth.log" was used to monitor authentication-related events on Ubuntu systems.

##### 2. Wazuh Agent Log Investigation

"sudo tail -f /var/ossec/logs/ossec.log" was used to inspect Wazuh agent operational logs.

##### 3. Windows Service Verification (Powershell)

"Get-Service WazuhSvc" was used to verify the Windows Wazuh agent service status.

##### 4. Windows Event Investigation

Windows Event Viewer was used to inspect Security logs and investigate Event ID 4625.

##### 5. Wazuh Dashboard

The dashboard was used to review generated alerts, examine event details and investigate endpoint security activities.

### Screenshots and Evidence

The following evidence will be included:

1. SSH authentication failure events.

2. Wazuh alerts for Linux authentication activity.

3. File Integrity Monitoring checksum-change alert.

4. File deletion alert.

5. Windows Event ID 4625.

6. Windows Security events displayed in Wazuh.

7. Security event-log monitoring evidence.

8. Security_Backup.evtx backup evidence, where appropriate.

All screenshots should represent actual activities performed in the lab.

## 7. Findings and Observations

### Findings:

1. The threat simulation exercises demonstrated that Wazuh can provide visibility into suspicious activities occurring across monitored endpoints.

2. The Linux authentication investigation provided evidence of unsuccessful SSH login attempts.

3. File Integrity Monitoring generated alerts relating to file deletion and checksum changes.

4. Windows Security Event ID 4625 provided evidence of failed authentication attempts on the Windows endpoint.

The exercises demonstrated the importance of correlating endpoint security events with system logs during investigations.

### Recommendations:

1. Monitor repeated authentication failures.

2. Implement strong password policies.

3. Enable multi-factor authentication where possible.

4. Monitor critical directories using File Integrity Monitoring.

5. Investigate unexpected file modifications and deletions.

6. Protect Windows Security event logs.

7. Maintain backups of important security logs.

8. Configure appropriate alert thresholds.

9. Investigate suspicious activities promptly.

### Lessons Learned

The exercises strengthened my practical understanding of security event generation, endpoint monitoring and threat detection.

I gained experience examining Linux authentication logs, investigating Windows Security Event ID 4625 and reviewing file integrity alerts through Wazuh.

The exercises also improved my ability to interpret security evidence, understand MITRE ATT&CK techniques and approach suspicious activities from a SOC Analyst's perspective.

