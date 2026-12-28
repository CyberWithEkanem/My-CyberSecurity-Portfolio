# SIEM Architecture and Network Topology

 ### Architecture Overview

The SIEM lab environment was designed using Oracle VirtualBox to create an isolated cybersecurity testing environment.

The architecture consisted of a centralized Wazuh SIEM server and multiple monitored endpoints running Windows and Linux operating systems.

The Wazuh platform was deployed on Ubuntu Linux using Docker. The deployment included the Wazuh Manager, Wazuh Indexer and Wazuh Dashboard.

The endpoints communicated with the Wazuh Manager, allowing security events to be collected, analysed and monitored centrally.

### Components

1. Wazuh Server (Ubuntu Linux 26.04.1 LTS): SIEM server
   
2. Windows Endpoint (Windows 11): Endpoint monitoring 

3. Linux Endpoint (Ubuntu Linux): Endpoint monitoring 

4. Security Workstation (Kali Linux): Security testing and investigation 

5. Oracle VirtualBox: Virtual lab infrastructure 

6. Container (Docker): Wazuh deployment 

### Network Configuration

The lab used a VirtualBox Host-Only Network to facilitate communication between the virtual machines.

The following IP addresses were configured:

1. Wazuh Server: 192.168.xx.5 

2. Kali Linux: 192.168.xx.6 

3. Ubuntu Endpoint: 192.168.xx.9 

4. Windows 11 Endpoint: 192.168.xx.1

Network: 192.168.xx.0/24

The Host-Only Network enabled communication between the lab systems, while NAT was used where required for external network access.
  
### Data Flow and Communication

The architecture followed this general workflow:

 1. Windows and Ubuntu endpoints generates system and security events.
    
 2. Wazuh agents collects all relevant events from the endpoints.

 3. The Wazuh Manager receives and analyses the collected security information.

 4. The Wazuh Indexer stores and indexes the processed security data.
 
 5. The Wazuh Dashboard provides a centralized interface for reviewing alerts and monitoring activities.
 
 6. Then the security analyst (myself) investigates suspicious events and documentes findings.

Kali Linux was used as the security testing workstation to support lab activities and investigations.

### Architecture Components

1. Wazuh Manager:
Responsible for receiving endpoint data, analysing security events and generating alerts based on configured detection rules.

2. Wazuh Indexer:
Responsible for storing and indexing security information to support searches and analysis.

3. Wazuh Dashboard:
Provides the graphical interface used to monitor endpoints, review alerts and investigate security events.

4. Windows and Linux Endpoints:
Generate system and security events that are collected by their respective Wazuh agents.

5. Kali Linux:
Provides a dedicated environment for security testing and investigation activities.

### Screenshots and Evidence

The following evidence will be included:

1. VirtualBox virtual machine configuration.
   
2. Ubuntu Wazuh server network configuration.
   
3. Kali Linux network configuration.
   
4. Ubuntu endpoint network configuration.
   
5. Wazuh Dashboard overview.
   
6. Connected endpoint agents.
   
7. Network connectivity verification.

## Findings and Recommendations

### Findings:

1. The lab architecture established a centralized security monitoring environment capable of collecting and analysing events from multiple operating systems.

2. The Host-Only Network enabled communication between the virtual machines, while Docker provided the containerized environment for deploying the Wazuh components.

3. The architecture demonstrated how centralized SIEM infrastructure can improve security visibility across different endpoints.

### Recommendations:

1. Maintain proper network segmentation.

2. Restrict access to the Wazuh Dashboard.
 
3. Use secure authentication credentials.
 
4. Monitor communication between endpoints and the SIEM server.
 
5. Regularly update operating systems and security components.
 
6. Maintain backups of important security configurations.
 
7. Review endpoint connectivity and agent health regularly.

### Lessons Learned

This project improved my understanding of SIEM architecture, network communication, endpoint integration and centralized security monitoring.

I gained practical knowledge of how different operating systems can be connected to a centralized SIEM platform and how security events move from endpoints to the monitoring dashboard.

It also strengthened my understanding of virtualization, Docker-based deployment and network troubleshooting.


