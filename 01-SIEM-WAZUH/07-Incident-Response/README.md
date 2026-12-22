# Incident Response and Investigation Report

## 1. Project Overview

This report documents the investigation of suspicious authentication activity identified during my Wazuh SIEM deployment project.

The investigation focused on Linux SSH/PAM authentication failures observed on a monitored Ubuntu endpoint. The objective was to examine the available security events, understand their potential significance, and recommend appropriate incident response actions.

## 2. Incident Details

| Field | Details |
|---|---|
| Incident type | SSH authentication failures |
| Affected system | Ubuntu Linux endpoint |
| Monitoring platform | Wazuh SIEM |
| Detection source | Linux authentication logs |
| Status | Investigated in lab |
| Severity | To be determined from event frequency and context |
| Date and time | Insert timestamp from Wazuh |
| Source IP address | Verify from the original event |
| Target username | Verify from the original event |

**Important:** Authentication failures do not automatically prove a successful attack. Repeated attempts may indicate password guessing or brute-force activity, but the event details must support that conclusion.

## 3. Incident Identification

During the lab investigation, Wazuh displayed Linux SSH/PAM authentication-failure events from the monitored Ubuntu endpoint.

These events were relevant because repeated unsuccessful login attempts can indicate an attempt to gain unauthorized access.

The following evidence should be reviewed:

- Wazuh alert description and rule ID.
- Original authentication log.
- Source IP address.
- Target username.
- Number and frequency of failed attempts.
- Whether a successful login followed the failures.

## 4. Investigation and Analysis

The investigation involved reviewing the Wazuh dashboard and examining authentication-related security events.

### Investigation steps

1. Open the Wazuh dashboard.
2. Navigate to the security events or threat hunting section.
3. Search for SSH or authentication-failure events.
4. Select an event and inspect its detailed fields.
5. Record the timestamp, source IP, username, rule ID and event description.
6. Check whether multiple failures came from the same source.
7. Look for any successful authentication that followed the failures.
8. Preserve the relevant evidence for reporting.

### Raw log evidence

Paste the actual raw log entry from your Wazuh event details here.

Do not use an example log as if it were captured evidence.

### MITRE ATT&CK mapping

| Technique | MITRE ID | When it applies |
|---|---|---|
| Brute Force | T1110 | When repeated password attempts support this classification |
| Password Guessing | T1110.001 | When evidence indicates attempts to guess passwords |

The MITRE mapping should be treated as a possible classification until the event pattern supports it.

## 5. Incident Timeline

Complete this timeline using the timestamps recorded in Wazuh.

| Time | Event |
|---|---|
| [Insert timestamp] | SSH authentication failure recorded |
| [Insert timestamp] | Additional authentication events reviewed |
| [Insert timestamp] | Source IP and affected username examined |
| [Insert timestamp] | Investigation and recommendations documented |

## 6. Incident Response Actions

The following actions are recommended if repeated unauthorized login attempts are confirmed:

**Identification**
- Review authentication failures and related alerts.
- Identify affected systems and accounts.
- Determine whether any login succeeded.

**Containment**
- Restrict suspicious source addresses where justified.
- Disable or lock compromised accounts if necessary.
- Limit SSH access to trusted sources.

**Eradication**
- Reset affected passwords where compromise is suspected.
- Remove unauthorized SSH keys or accounts.
- Investigate any signs of persistence.

**Recovery**
- Restore normal access securely.
- Confirm that SSH services and endpoint monitoring are functioning.
- Continue monitoring for repeated suspicious activity.

**Lessons learned**
- Review authentication policies.
- Enforce strong passwords and multi-factor authentication where supported.
- Consider disabling password-based SSH authentication in favour of key-based authentication.

*These are recommended response actions, not claims that every action was performed during the lab.*

## 7. Findings and Recommendations

### Findings
- Wazuh collected Linux SSH/PAM authentication-related events.
- Authentication failures were visible in the Wazuh dashboard.
- The events provided useful evidence for investigating possible unauthorized access attempts.
- Further analysis of timestamps, source IPs and event frequency is required before confirming brute-force activity.

### Recommendations
- Monitor repeated SSH authentication failures.
- Use strong passwords and SSH key authentication.
- Restrict SSH access to trusted networks where possible.
- Enable multi-factor authentication where supported.
- Review Wazuh alerts regularly.
- Maintain secure backups of important logs.

## 8. Conclusion

This investigation demonstrated how Wazuh can support incident identification and analysis by collecting and displaying Linux authentication events.

The exercise strengthened my understanding of security alert investigation, log analysis, MITRE ATT&CK mapping and incident response procedures.

It also reinforced the importance of validating security evidence before classifying an event as a confirmed attack.

**Skills demonstrated:** SIEM monitoring, Linux log analysis, alert investigation, incident documentation and security recommendations.
