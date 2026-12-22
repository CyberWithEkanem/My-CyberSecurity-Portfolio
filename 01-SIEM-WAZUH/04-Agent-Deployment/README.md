Wazuh Agent Deployment and Endpoint Integration

Project Description

  This section documents the deployment and integration of Windows and Linux endpoint agents with the centralized Wazuh SIEM platform.
  Wazuh agents are installed on monitored endpoints to collect security-related information and forward relevant events to the Wazuh Manager for analysis.
  The purpose of this exercise was to establish centralized visibility across multiple operating systems and demonstrate how endpoint monitoring supports Security Operations Centre (SOC) activities.
  The lab used Windows 11 and Ubuntu Linux endpoints connected to the Wazuh server deployed on Ubuntu Linux.

Objectives

The objectives of this exercise were to:
  Understand the role of Wazuh agents in endpoint monitoring.
  Deploy Wazuh agents on Windows and Linux systems.
  Configure endpoint communication with the Wazuh Manager.
  Verify agent connectivity and operational status.
  Monitor endpoint security events.
  Identify and troubleshoot agent connection issues.
  Establish centralized visibility across multiple endpoints.

Components

  Wazuh Manager: Centralized security event analysis 
  Wazuh Agent: Endpoint data collection 
  Windows 11: Windows monitoring endpoint 
  Ubuntu Linux: Linux monitoring endpoint 
  Ubuntu Server: Wazuh server environment 
  Docker: Wazuh deployment 
  VirtualBox: Virtual lab environment 
  PowerShell: Windows administration 
  Linux Terminal: Linux administration 

Practical Activities

Prepare the Endpoints
  Windows and Ubuntu Linux were prepared as monitored endpoints within the virtual cybersecurity lab.
  Network connectivity between the endpoints and Wazuh server was established and tested.

Deploy the Windows Agent
  The Wazuh Dashboard provided the agent deployment interface.
  The Windows endpoint was selected, and the appropriate installation and configuration instructions were followed.
  The agent was configured to communicate with the Wazuh Manager.

Deploy the Ubuntu Linux Agent
  The Ubuntu endpoint was configured as a monitored Linux system.
  The Wazuh agent was installed and configured to communicate with the central Wazuh Manager.
  The agent service was started and its operational status was verified.

Verify Linux Agent Status
  The following command was used to check the Linux agent service:
    "sudo systemctl status wazuh-agent"
The expected result was an active and running service.

Verify Windows Agent Status
  Windows agent status was checked through the Windows Services interface and PowerShell.
 PowerShell command: Get-Service WazuhSvc
The expected result was a running Wazuh service.

Verify Agent Connectivity
  The Wazuh Dashboard was accessed to inspect the registered endpoints.
  The agent management interface was used to verify connectivity and operational status.
  The successful connection of Windows and Linux agents demonstrated that endpoint information could be forwarded to the centralized SIEM platform.

 Monitor Endpoint Events
  After agent deployment, endpoint activities were monitored through the Wazuh Dashboard.
  Security information collected included authentication-related events, system activity and file integrity monitoring events.

Network Configuration

  The following lab addresses were used during endpoint integration:
    Wazuh Server 192.168.xx.5 SIEM Manager 
    Kali Linux 192.168.xx.6 Security workstation 
    Ubuntu Endpoint 192.168.xx.9 Monitored Linux endpoint 
    Windows Endpoint  Verify actual configured address Monitored Windows endpoint 

The endpoints communicated with the Wazuh Manager over the configured lab network.

 Commands Used

Linux Commands
  To check wazuh agent service status: sudo systemctl status wazuh-agent
  To start the wazuh agent service: sudo systemctl start wazuh-agent
  To restart the wazuh agent service: sudo systemctl restart wazuh-agent
  To check network connectivity: ping 192.168.xx.5
   To nspect agent logs: sudo tail -f /var/ossec/logs/ossec.log


 Windows PowerShell Commands
    To check Wazuh service: Get-Service WazuhSvc
    To check network connectivity: ping 192.168.xx.5
    To inspect service configuration: Get-Service WazuhSvc | Format-List 

 Observations

  The endpoint integration exercise demonstrated how Windows and Linux systems can be monitored through a centralized SIEM platform.
  The Wazuh Dashboard provided visibility into agent connectivity and endpoint security events.
  The Linux agent successfully operated on the Ubuntu endpoint, while Windows agent deployment required troubleshooting before the service became operational.
  The exercise highlighted the importance of correct agent configuration, network connectivity and service availability.

Troubleshooting

  During the Windows agent deployment, an MSI installation error (1603) and an access-denied issue were encountered while starting the Wazuh service.
  The issue required troubleshooting before the Windows service became operational.
  The Linux agent was also monitored to confirm that its service remained active.

Important troubleshooting considerations included:

  Verifying endpoint network connectivity.
  Checking the Wazuh Manager address.
  Confirming that the agent service was running.
  Reviewing agent logs.
  Checking firewall and communication requirements.
  Verifying agent registration and authentication.

Screenshots 

The following below are available as screenshots evidence:
  Wazuh Dashboard agent deployment interface.
  Windows Wazuh agent installation.
  Windows Wazuh service running.
  Ubuntu Wazuh agent service status.
  Linux endpoint network configuration.
  Wazuh Dashboard showing connected agents.
  Endpoint security events appearing in Wazuh.

Precautions taken

  Ensured all endpoints have properly configured agents.
  Regularly monitored agent connection status.
  Investigated disconnected agents promptly.
  Restricted unauthorized access to endpoint systems.
  Maintained updated agent versions.
  Reviewed endpoint logs regularly.
  Ensured secure communication between agents and the Wazuh Manager.
  Documented agent deployment and troubleshooting procedures.

Lessons Learned

  This exercise strengthened my understanding of endpoint security monitoring and centralized log collection.
  I gained practical experience deploying Wazuh agents, checking service status, troubleshooting connectivity issues and verifying endpoint registration.
  It also improved my understanding of how SOC analysts use endpoint telemetry to monitor suspicious activities and investigate security incidents.


Project: SIEM Deployment and Endpoint Monitoring

Section: Agent Deployment and Endpoint Integration

Focus Areas: Endpoint Security | SIEM | Windows Administration | Linux Administration | SOC Operations
