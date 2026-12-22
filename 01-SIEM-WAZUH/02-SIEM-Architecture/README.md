SIEM Architecture and Network Topology

 Architecture Overview

The SIEM lab environment was designed using Oracle VirtualBox to create an isolated cybersecurity testing environment.

The architecture consisted of a centralized Wazuh SIEM server and multiple monitored endpoints running Windows and Linux operating systems.

The Wazuh platform was deployed on Ubuntu Linux using Docker. The deployment included the Wazuh Manager, Wazuh Indexer and Wazuh Dashboard.

The endpoints communicated with the Wazuh Manager, allowing security events to be collected, analysed and monitored centrally.

Lab Infrastructure

Components

Wazuh Server (Ubuntu Linux 26.04.1 LTS): SIEM server 
Windows Endpoint (Windows 11): Endpoint monitoring 
Linux Endpoint (Ubuntu Linux): Endpoint monitoring 
Security Workstation (Kali Linux): Security testing and investigation 
Oracle VirtualBox: Virtual lab infrastructure 
Container (Docker): Wazuh deployment 

Network Configuration

The lab used a VirtualBox Host-Only Network to facilitate communication between the virtual machines.

The following IP addresses were configured:
Wazuh Server: 192.168.xx.5 
Kali Linux: 192.168.xx.6 
Ubuntu Endpoint: 192.168.xx.9 
Windows 11 Endpoint: 192.168.xx.1

Network: 192.168.xx.0/24

The Host-Only Network enabled communication between the lab systems, while NAT was used where required for external network access.
  
Data Flow and Communication

The architecture followed this general workflow:
 Windows and Ubuntu endpoints generated system and security events.
 Wazuh agents collected relevant events from the endpoints.
 The Wazuh Manager received and analysed the collected security information.
 The Wazuh Indexer stored and indexed the processed security data.
 The Wazuh Dashboard provided a centralized interface for reviewing alerts and monitoring activities.
 The security analyst investigated suspicious events and documented findings.

Kali Linux was used as the security testing workstation to support lab activities and investigations.

Architecture Components

Wazuh Manager
Responsible for receiving endpoint data, analysing security events and generating alerts based on configured detection rules.

Wazuh Indexer
Responsible for storing and indexing security information to support searches and analysis.

Wazuh Dashboard
Provides the graphical interface used to monitor endpoints, review alerts and investigate security events.

Windows and Linux Endpoints
Generate system and security events that are collected by their respective Wazuh agents.

Kali Linux
Provides a dedicated environment for security testing and investigation activities.

Screenshots and Evidence

The following evidence will be included:

VirtualBox virtual machine configuration.
Ubuntu Wazuh server network configuration.
Kali Linux network configuration.
Ubuntu endpoint network configuration.
Wazuh Dashboard overview.
Connected endpoint agents.
Network connectivity verification.

Findings and Recommendations

Findings

The lab architecture established a centralized security monitoring environment capable of collecting and analysing events from multiple operating systems.

The Host-Only Network enabled communication between the virtual machines, while Docker provided the containerized environment for deploying the Wazuh components.

The architecture demonstrated how centralized SIEM infrastructure can improve security visibility across different endpoints.

Recommendations

 Maintain proper network segmentation.
 Restrict access to the Wazuh Dashboard.
 Use secure authentication credentials.
 Monitor communication between endpoints and the SIEM server.
 Regularly update operating systems and security components.
 Maintain backups of important security configurations.
 Review endpoint connectivity and agent health regularly.

Lessons Learned

This project improved my understanding of SIEM architecture, network communication, endpoint integration and centralized security monitoring.

I gained practical knowledge of how different operating systems can be connected to a centralized SIEM platform and how security events move from endpoints to the monitoring dashboard.

It also strengthened my understanding of virtualization, Docker-based deployment and network troubleshooting.


Project: SIEM Deployment and Endpoint Monitoring

Section: Architecture and Network Topology

Focus: Network Security | SIEM Infrastructure | Endpoint Monitoring | SOC Operations
