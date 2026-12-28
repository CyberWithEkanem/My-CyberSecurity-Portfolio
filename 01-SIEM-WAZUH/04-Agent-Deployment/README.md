# Wazuh Agent Deployment and Endpoint Integration

### Project Description

This section documents the deployment and integration of Windows and Linux endpoint agents with the centralized Wazuh SIEM platform.

Wazuh agents are installed on monitored endpoints to collect security-related information and forward relevant events to the Wazuh Manager for analysis.

The purpose of this exercise was to establish centralized visibility across multiple operating systems and demonstrate how endpoint monitoring supports Security Operations Centre (SOC) activities.

The lab used Windows 11 and Ubuntu Linux endpoints connected to the Wazuh server deployed on Ubuntu Linux.

### Objectives

The objectives of this exercise were to:
  
  1. Understand the role of Wazuh agents in endpoint monitoring.
 
  2. Deploy Wazuh agents on Windows and Linux systems.
 
  3. Configure endpoint communication with the Wazuh Manager.
  
  4. Verify agent connectivity and operational status.

  5. Monitor endpoint security events.
 
  6. Identify and troubleshoot agent connection issues.
 
  7. Establish centralized visibility across multiple endpoints.

### Components

 1.  Wazuh Manager: Centralized security event analysis

 2.  Wazuh Agent: Endpoint data collection

 3.  Windows 11: Windows monitoring endpoint

 4.  Ubuntu Linux: Linux monitoring endpoint
 
 5.  Ubuntu Server: Wazuh server environment
 
 6.  Docker: Wazuh deployment

 7.  VirtualBox: Virtual lab environment

 8.  PowerShell: Windows administration

 9.  Linux Terminal: Linux administration 

### Deployment Process:

Windows and Ubuntu Linux were prepared as monitored endpoints within the virtual cybersecurity lab.

Network connectivity between the endpoints and Wazuh server was established and tested.

The Wazuh Dashboard provided the agent deployment interface.

The Windows endpoint was selected, and the appropriate installation and configuration instructions were followed.

The agent was configured to communicate with the Wazuh Manager.

The Ubuntu endpoint was configured as a monitored Linux system.

The Wazuh agent was installed and configured to communicate with the central Wazuh Manager.

The agent service was started and its operational status was verified.

The following command was used to check the Linux agent service: "sudo systemctl status wazuh-agent"

The expected result was an active and running service.

Windows agent status was checked through the Windows Services interface and PowerShell. PowerShell command: Get-Service WazuhSvc

The expected result was a running Wazuh service.

The Wazuh Dashboard was accessed to inspect the registered endpoints.

The agent management interface was used to verify connectivity and operational status.

The successful connection of Windows and Linux agents demonstrated that endpoint information could be forwarded to the centralized SIEM platform.

After agent deployment, endpoint activities were monitored through the Wazuh Dashboard.

Security information collected included authentication-related events, system activity and file integrity monitoring events.

### Network Configuration

  The following lab addresses were used during endpoint integration:
  
  1. Wazuh Server 192.168.xx.5 SIEM Manager
 
  2. Kali Linux 192.168.xx.6 Security workstation
  
  3. Ubuntu Endpoint 192.168.xx.9 Monitored Linux endpoint
  
  4. Windows Endpoint 192.168.xx.1 Monitored Windows endpoint

The endpoints communicated with the Wazuh Manager over the configured lab network.

### Commands Used

#### Linux Commands:

1. To check wazuh agent service status: sudo systemctl status wazuh-agent

2. To start the wazuh agent service: sudo systemctl start wazuh-agent

3. To restart the wazuh agent service: sudo systemctl restart wazuh-agent

4. To check network connectivity: ping 192.168.xx.5

5. To nspect agent logs: sudo tail -f /var/ossec/logs/ossec.log

#### Windows PowerShell Commands:

1. To check Wazuh service: Get-Service WazuhSvc

2.  To check network connectivity: ping 192.168.xx.5

3.   To inspect service configuration: Get-Service WazuhSvc | Format-List 

 ### Observations

 1. The endpoint integration exercise demonstrated how Windows and Linux systems can be monitored through a centralized SIEM platform.
 
 2. The Wazuh Dashboard provided visibility into agent connectivity and endpoint security events.
 
 3. The Linux agent successfully operated on the Ubuntu endpoint, while Windows agent deployment required troubleshooting before the service became operational.
 
 4. The exercise highlighted the importance of correct agent configuration, network connectivity and service availability.

### Troubleshooting

  During the Windows agent deployment, an MSI installation error (1603) and an access-denied issue were encountered while starting the Wazuh service.
 
  The issue required troubleshooting before the Windows service became operational. The Linux agent was also monitored to confirm that its service remained active.

Important troubleshooting considerations included:

  1. Verifying endpoint network connectivity.
  
  2. Checking the Wazuh Manager address.
  
  3. Confirming that the agent service was running.
  
  4. Reviewing agent logs.
  
  5. Checking firewall and communication requirements.
  
  6. Verifying agent registration and authentication.

### Screenshots 

The following below are available as screenshots evidence:
  
  1. Wazuh Dashboard agent deployment interface.
  
  2. Windows Wazuh agent installation.
  
  3. Windows Wazuh service running.
  
  4. Ubuntu Wazuh agent service status.
  
  5. Linux endpoint network configuration.
  
  6. Wazuh Dashboard showing connected agents.
  
  7. Endpoint security events appearing in Wazuh.

### Precautions taken

  1. Ensured all endpoints have properly configured agents.
  
  2. Regularly monitored agent connection status.
  
  3. Investigated disconnected agents promptly.
  
  4. Restricted unauthorized access to endpoint systems.
  
  5. Maintained updated agent versions.
  
  6. Reviewed endpoint logs regularly.
  
  7. Ensured secure communication between agents and the Wazuh Manager.
  
  8. Documented agent deployment and troubleshooting procedures.

### Lessons Learned

  This exercise strengthened my understanding of endpoint security monitoring and centralized log collection.
  
  I gained practical experience deploying Wazuh agents, checking service status, troubleshooting connectivity issues and verifying endpoint registration.
  
  It also improved my understanding of how SOC analysts use endpoint telemetry to monitor suspicious activities and investigate security incidents.
