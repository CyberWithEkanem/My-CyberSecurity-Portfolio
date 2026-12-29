# Incident Response and Investigation Report

### Overview

This report documents the investigation of suspicious authentication activity identified during my Wazuh SIEM deployment project.

The investigation focused on Linux SSH/PAM authentication failures observed on a monitored Ubuntu endpoint. The objective was to examine the available security events, understand their potential significance, and recommend appropriate incident response actions.

### Incident Details

| Incident type | SSH authentication failures |
| Affected system | Ubuntu Linux endpoint |
| Monitoring platform | Wazuh SIEM |
| Detection source | Linux authentication logs |
| Status | Investigated in lab |
| Severity | Low |
| Date and time | Insert timestamp from Wazuh |
| Source IP address | 192.168.xx.6 |
| Target username | 192.168.xx.5 |

Important: Authentication failures do not automatically prove a successful attack. Repeated attempts may indicate password guessing or brute-force activity, but the event details must support that conclusion.

### Incident Identification

During the lab investigation, Wazuh displayed Linux SSH/PAM authentication-failure events from the monitored Ubuntu endpoint.

These events were relevant because repeated unsuccessful login attempts can indicate an attempt to gain unauthorized access.

The following evidence should be reviewed:

- Wazuh alert description and rule ID.
- Original authentication log.
- Source IP address.
- Target username.
- Number and frequency of failed attempts.
- Whether a successful login followed the failures.

### Investigation and Analysis

The investigation involved reviewing the Wazuh dashboard and examining authentication-related security events.

### Investigation steps taken

1. Opened the Wazuh dashboard.

2. Navigated to the security events or threat hunting section.

3. Searched for SSH or authentication-failure events.

4. Selected an event and inspect its detailed fields.

5. Recorded the timestamp, source IP, username, rule ID and event description.

6. Checked whether multiple failures came from the same source.

7. Looked for any successful authentication that followed the failures.

8. Preserved the relevant evidence for reporting.

### Raw log evidence



### MITRE ATT&CK mapping

| Technique | MITRE ID | When it applies |
|---|---|---|
| Brute Force | T1110 | Repeated password attempts |
| Password Guessing | T1110.001 | Evidence showed repeated attempts to guess password |


### Incident Timeline

Complete this timeline using the timestamps recorded in Wazuh.

| Time | Event |
|---|---|
| [Insert timestamp] | SSH authentication failure recorded |
| [Insert timestamp] | Additional authentication events reviewed |
| [Insert timestamp] | Source IP and affected username examined |
| [Insert timestamp] | Investigation and recommendations documented |

### Incident Response Actions

The following actions are recommended if repeated unauthorized login attempts are confirmed:

##### Identification
1. Review authentication failures and related alerts.
2. Identify affected systems and accounts.
3. Determine whether any login succeeded.

##### Containment
1. Restrict suspicious source addresses where justified.
2. Disable or lock compromised accounts if necessary.
3. Limit SSH access to trusted sources.

##### Eradication
1. Reset affected passwords where compromise is suspected.
2. Remove unauthorized SSH keys or accounts.
3. Investigate any signs of persistence.

##### Recovery
1. Restore normal access securely.
2. Confirm that SSH services and endpoint monitoring are functioning.
3. Continue monitoring for repeated suspicious activity.

### Lessons learned

Review authentication policies.

Enforce strong passwords and multi-factor authentication where supported.

Consider disabling password-based SSH authentication in favour of key-based authentication.


### Findings and Recommendations

#### Findings

1. Wazuh collected Linux SSH/PAM authentication-related events.

2. Authentication failures were visible in the Wazuh dashboard.

3. The events provided useful evidence for investigating possible unauthorized access attempts.

4. Further analysis of timestamps, source IPs and event frequency is required before confirming brute-force activity.

#### Recommendations

1. Monitor repeated SSH authentication failures.

2. Use strong passwords and SSH key authentication.

3. Restrict SSH access to trusted networks where possible.

4. Enable multi-factor authentication where supported.

5. Review Wazuh alerts regularly.

6. Maintain secure backups of important logs.

### Conclusion

This investigation demonstrated how Wazuh can support incident identification and analysis by collecting and displaying Linux authentication events.

The exercise strengthened my understanding of security alert investigation, log analysis, MITRE ATT&CK mapping and incident response procedures.

It also reinforced the importance of validating security evidence before classifying an event as a confirmed attack.
