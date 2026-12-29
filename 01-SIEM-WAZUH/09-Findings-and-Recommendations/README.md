# SIEM Deployment – Findings, Recommendations and Lessons Learned

### Overview

This project involved deploying and configuring Wazuh as a Security Information and Event Management (SIEM) solution in a virtual lab environment.

The project focused on centralised security monitoring, endpoint integration, log collection, threat detection and incident investigation across Windows and Linux systems.

### Key Findings

During the project, the following observations were made:

#### 1. Centralised Security Monitoring:
Wazuh provided a central dashboard for monitoring security events collected from connected endpoints.

#### 2. Endpoint Integration:
Windows and Ubuntu endpoints were successfully connected to the Wazuh monitoring environment.

#### 3. Authentication Monitoring:
Linux SSH/PAM authentication failures and Windows failed logon events (Event ID 4625) were observed.

#### 4. File Integrity Monitoring:
Wazuh displayed file integrity events, including file modification and deletion notifications.

#### 5. Security Event Investigation
The dashboard provided event details that supported the investigation of suspicious activity.

### Challenges Encountered

Some challenges experienced during the project included:

1. Initial difficulties with the Wazuh host-based installation.

2. Switching to a Docker-based deployment.

3. Troubleshooting Docker container and disk-space issues.

4. Resolving network connectivity and DNS problems between virtual machines.

5. Troubleshooting Windows agent installation and service startup.

6. Understanding and filtering Wazuh security events.

Working through these challenges improved my troubleshooting and technical problem-solving skills.

### Security Recommendations

Based on the lab activities, the following improvements are recommended:

1. Enforce strong passwords and secure authentication policies.

2. Monitor repeated failed login attempts.

3. Restrict SSH access to trusted networks.

4. Use SSH key-based authentication where appropriate.

5. Enable multi-factor authentication where supported.

6. Review Wazuh alerts regularly.

7. Investigate unexpected file modifications and deletions.

8. Maintain secure backups of important logs and configurations.

9. Keep operating systems and security tools updated.

10. Regularly test endpoint monitoring and alert visibility.

### Skills Demonstrated

Through this project, I developed practical exposure to:

1. SIEM deployment and configuration.

2.  Wazuh dashboard administration.

3.  Docker-based deployment.

4.  Windows and Linux endpoint monitoring.

5.  Security event and log analysis.

6.  File Integrity Monitoring (FIM).

7.  Authentication-failure investigation.

8.  Basic incident response documentation.

9.  Virtual machine networking and troubleshooting.

### Lessons Learned

This project taught me that effective cybersecurity monitoring requires more than installing security tools.

It involves understanding system behaviour, collecting relevant logs, identifying unusual activity, validating alerts and recommending appropriate security measures.

I also learned the importance of documenting investigations and preserving evidence to support security decisions.

### Conclusion

The Wazuh SIEM deployment project strengthened my practical understanding of Security Operations Centre (SOC) activities.

It provided hands-on exposure to endpoint monitoring, security event analysis, threat detection and incident response.

This project represents an important part of my cybersecurity learning journey and demonstrates my readiness to continue developing my skills towards an entry-level SOC Analyst or Cybersecurity Analyst role.
