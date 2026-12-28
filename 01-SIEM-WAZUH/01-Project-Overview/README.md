# SIEM Deployment, Endpoint Monitoring and Threat Detection

### Project Description
 
 This project demonstrates the deployment and configuration of a Security Information and Event Management (SIEM) solution using Wazuh in a simulated cybersecurity lab environment.
 
 The project was designed to establish centralized security monitoring across multiple endpoints, enabling the collection, analysis and correlation of security events from Windows and Linux systems.
 
 Using Wazuh, I configured endpoint agents, monitored system activities, investigated security alerts and examined suspicious events to understand how security threats can be identified and investigated within a Security Operations Centre (SOC).
 
 The lab environment was deployed using Oracle VirtualBox, Ubuntu Linux and Docker, with Windows and Linux endpoints connected to the Wazuh manager.

 ### Project Objectives
 
  The major objectives of this project were to:
 
 1. Deploy and configure the Wazuh SIEM platform.
  
 2. Establish a centralized security monitoring environment.
  
 3. Integrate Windows and Linux endpoints with the Wazuh manager.
  
 4. Collect and monitor endpoint security logs.
  
 5. Detect suspicious activities and authentication failures.
  
 6. Demonstrate File Integrity Monitoring (FIM).
  
 7. Investigate generated security alerts.
  
 8. Understand security event analysis and incident response procedures.
  
 9. Develop practical SOC Analyst skills through hands-on investigation
  

### Components Involved 

 1. Wazuh SIEM: Centralized security monitoring and threat detection
 
 2. Ubuntu Linux:	Wazuh manager and Linux endpoint environment
 
 3. Windows 11:	Windows endpoint monitoring

 4. Kali Linux:	Security testing and investigation workstation

 5. Docker:	Containerized Wazuh deployment

 6. Oracle VirtualBox:	Virtual lab environment



### Practical Activities
 
 The following activities formed the foundation of the SIEM deployment project:

1. Prepared a virtual cybersecurity lab using Oracle VirtualBox.

2. Configured Ubuntu Linux as the Wazuh server environment.

3. Deployed Wazuh using Docker.

4. Accessed the Wazuh dashboard through a web browser.

5. Configured Windows and Linux endpoint agents.

6. Connected endpoints to the Wazuh manager.

7. Verified agent connectivity and security event ingestion.

8. Monitored authentication failures and suspicious login activities.

9. Tested File Integrity Monitoring by modifying and deleting monitored files.

10. Examined generated alerts through the Wazuh dashboard.

11. Investigated security events and documented findings.

 
 ### Commands Used
 
Important commands used during the lab included:

1. Check IP configuration:

"ip addr"

2. Test network connectivity:
   
"ping 192.168.xx.x"

3. Check Docker containers:
   
"docker ps"

4. View Docker container logs:
   
"docker logs <container_name>"
  
5. Check Wazuh agent status on Linux:

"sudo systemctl status wazuh-agent"

6. Check SSH service status:

"sudo systemctl status ssh"

These commands helped with network troubleshooting, container monitoring, endpoint verification and service administration.


 ### Screenshots and Evidence
 
Practical evidence will be documented in the Screenshots folder, including:

1. Wazuh dashboard overview.

2. Wazuh manager deployment.

3. Connected Windows and Linux agents.

4. Security event monitoring.

5. Failed authentication alerts.

6. File Integrity Monitoring events.

7. Relevant terminal commands and outputs.

Screenshots will demonstrate the actual configuration, monitoring and investigation activities performed during the project.


## Findings and Recommendations

### Findings:

1. The project demonstrated the importance of centralized security monitoring in identifying suspicious activities across multiple endpoints.

2. The Wazuh platform successfully provided visibility into endpoint security events, including authentication failures and file integrity changes.

3. The lab also demonstrated how security logs can support investigations by providing evidence of activities occurring within monitored systems.

### Recommendations:

1. Implement continuous endpoint monitoring.
  
2. Investigate repeated authentication failures promptly.

3. Apply strong password policies and multi-factor authentication.

4. Regularly review Wazuh security alerts.

5. Maintain secure configurations across Windows and Linux endpoints.

6. Monitor critical files and directories for unauthorized changes.

7. Establish incident response procedures.

8. Regularly update operating systems and security tools.

### Lessons Learned

Through this project, I developed practical knowledge of SIEM deployment, endpoint integration, centralized log monitoring and security event investigation.

I gained hands-on experience working with Wazuh, Docker, Ubuntu Linux, Windows endpoints and VirtualBox.

The project strengthened my understanding of how SOC teams use SIEM solutions to monitor security events, identify suspicious behaviour and support incident response.

It also improved my troubleshooting, analytical thinking, documentation and technical investigation skills.



