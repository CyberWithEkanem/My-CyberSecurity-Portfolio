SIEM Deployment, Endpoint Monitoring and Threat Detection

 Project Description
 
 This project demonstrates the deployment and configuration of a Security Information and Event Management (SIEM) solution using Wazuh in a simulated cybersecurity lab environment.
 
 The project was designed to establish centralized security monitoring across multiple endpoints, enabling the collection, analysis and correlation of security events from Windows and Linux systems.
 
 Using Wazuh, I configured endpoint agents, monitored system activities, investigated security alerts and examined suspicious events to understand how security threats can be identified and investigated within a Security Operations Centre (SOC).
 
 The lab environment was deployed using Oracle VirtualBox, Ubuntu Linux and Docker, with Windows and Linux endpoints connected to the Wazuh manager.

 Project Objectives
  The major objectives of this project were to:
 
   Deploy and configure the Wazuh SIEM platform.
  
   Establish a centralized security monitoring environment.
  
   Integrate Windows and Linux endpoints with the Wazuh manager.
  
   Collect and monitor endpoint security logs.
  
   Detect suspicious activities and authentication failures.
  
   Demonstrate File Integrity Monitoring (FIM).
  
   Investigate generated security alerts.
  
   Understand security event analysis and incident response procedures.
  
   Develop practical SOC Analyst skills through hands-on investigation
  

Tools 

  Wazuh SIEM: Centralized security monitoring and threat detection
 
  Ubuntu Linux:	Wazuh manager and Linux endpoint environment
 
  Windows 11:	Windows endpoint monitoring

  Kali Linux:	Security testing and investigation workstation

  Docker:	Containerized Wazuh deployment

  Oracle VirtualBox:	Virtual lab environment



 Practical Activities
 The following activities formed the foundation of the SIEM deployment project:


  Prepared a virtual cybersecurity lab using Oracle VirtualBox.

  Configured Ubuntu Linux as the Wazuh server environment.

  Deployed Wazuh using Docker.

  Accessed the Wazuh dashboard through a web browser.

  Configured Windows and Linux endpoint agents.

  Connected endpoints to the Wazuh manager.

  Verified agent connectivity and security event ingestion.

  Monitored authentication failures and suspicious login activities.

  Tested File Integrity Monitoring by modifying and deleting monitored files.

  Examined generated alerts through the Wazuh dashboard.

  Investigated security events and documented findings.

 
 Commands Used
 
Important commands used during the lab included:
Check IP configuration
ip addr

Test network connectivity
ping 192.168.xx.x

Check Docker containers
docker ps

View Docker container logs
docker logs <container_name>
  
Check Wazuh agent status on Linux
sudo systemctl status wazuh-agent

Check SSH service status
sudo systemctl status ssh

These commands helped with network troubleshooting, container monitoring, endpoint verification and service administration.

 Screenshots and Evidence
 
Practical evidence will be documented in the Screenshots folder, including:
Wazuh dashboard overview.
Wazuh manager deployment.
Connected Windows and Linux agents.
Security event monitoring.
Failed authentication alerts.
File Integrity Monitoring events.
Relevant terminal commands and outputs.
Screenshots will demonstrate the actual configuration, monitoring and investigation activities performed during the project.

Findings and Recommendations

Findings
The project demonstrated the importance of centralized security monitoring in identifying suspicious activities across multiple endpoints.
The Wazuh platform successfully provided visibility into endpoint security events, including authentication failures and file integrity changes.
The lab also demonstrated how security logs can support investigations by providing evidence of activities occurring within monitored systems.

Recommendations
Implement continuous endpoint monitoring.
Investigate repeated authentication failures promptly.
Apply strong password policies and multi-factor authentication.
Regularly review Wazuh security alerts.
Maintain secure configurations across Windows and Linux endpoints.
Monitor critical files and directories for unauthorized changes.
Establish incident response procedures.
Regularly update operating systems and security tools.

Lessons Learned

Through this project, I developed practical knowledge of SIEM deployment, endpoint integration, centralized log monitoring and security event investigation.
I gained hands-on experience working with Wazuh, Docker, Ubuntu Linux, Windows endpoints and VirtualBox.
The project strengthened my understanding of how SOC teams use SIEM solutions to monitor security events, identify suspicious behaviour and support incident response.
It also improved my troubleshooting, analytical thinking, documentation and technical investigation skills.

Project Category: Security Information and Event Management (SIEM)

Focus Area: SOC Operations | Endpoint Monitoring | Threat Detection | Incident Investigation


