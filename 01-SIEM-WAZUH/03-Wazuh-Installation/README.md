# Wazuh SIEM Installation and Configuration

### Introduction

  This section documents the installation and configuration of Wazuh SIEM on an Ubuntu Linux server using Docker.
  
  Wazuh is an open-source security monitoring platform that provides threat detection, security event monitoring, log analysis and endpoint protection capabilities.
  
  The deployment was carried out in a virtualized lab environment using Oracle VirtualBox.

The Wazuh platform was deployed using a single-node Docker architecture consisting of three major components:
  
  1. Wazuh Manager
     
  2. Wazuh Indexer

  3. Wazuh Dashboard

### Installation Objectives

The objectives of the installation were to:

  1. Prepare an Ubuntu server for SIEM deployment.
  
  2.Install and configure Docker.
  
  3. Deploy Wazuh using Docker containers.
  
  4. Establish communication between Wazuh components.
  
  5. Verify that the Wazuh services were operational.
  
  6. Access the Wazuh Dashboard through a web browser.
  
  7. Prepare the SIEM platform for endpoint integration.

### Components

  1. Ubuntu Linux 26.04.1 LTS: Wazuh server operating system 
 
  2. Wazuh 4.14: SIEM platform 
  
  3. Docker 29.1.3: Container deployment 
  
  4. Oracle VirtualBox 7.2.22: Virtualization environment 
  
  5. Google Chrome: Wazuh Dashboard access 

### Practical Installation Activities

Prepare the Ubuntu Server

  Ubuntu Linux was configured as the central Wazuh server.
  The server was allocated system resources within Oracle VirtualBox and configured with network connectivity.

Install Docker

  Docker was installed to provide the container environment required for Wazuh deployment.
  Docker installation was verified using: docker --version
  Docker Compose was checked using: docker compose version

Prepare the Wazuh Deployment Files

  The official Wazuh Docker deployment files were obtained from the Wazuh GitHub repository.
  Repository command for the 4.14 release: git clone https://github.com/wazuh/wazuh-docker.git -b v4.14.0
  The single-node deployment configuration was used for the lab environment.

Deploy Wazuh Containers

  The Docker Compose configuration was used to start the Wazuh components: 
  "docker compose -f single-node/docker-compose.yml up -d"
  This starts the configured Wazuh containers in detached mode.

Verify Container Deployment

The "docker ps" command was used to inspect running containers 

The deployment was expected to include Wazuh Manager, Wazuh Indexer, Wazuh Dashboard.
Container status was checked to confirm that the services were running.

Access the Wazuh Dashboard

  The Wazuh Dashboard was accessed through a web browser using the server's configured address and dashboard port.
  The dashboard provided access to security monitoring, agent management, security alerts and event analysis.

Verify Wazuh Functionality

  After deployment, the Wazuh environment was inspected to verify that its major components were operational.
  Further testing involved connecting endpoint agents and confirming that security events were being received.

### Commands used 

  1. docker --version: Checks Docker installation 
  
  2. docker compose version: Checks Docker Compose 
  
  3. docker ps: Lists running containers 
 
  4. docker ps -a: Lists all containers 
 
  5. docker logs CONTAINER_NAME: Displays container logs 
 
  6. docker compose up -d: Starts configured containers 

  7. docker compose down: Stops and removes containers in the Compose project 
 
  8. ip addr: Displays network interface information 
 
  9. df -h: Checks available disk space 

### Installation Challenges and Troubleshooting

  During the deployment process, several technical challenges required troubleshooting.

Challenge 1: Wazuh Service Status

  Initial installation attempts using the host-based installation method did not produce the intended active services.
  Resolution: The deployment approach was changed to Docker-based installation.

Challenge 2: Disk Space

  Insufficient available disk space affected the deployment process.
  Resolution: Available storage was investigated and the environment was adjusted to allow the Docker containers to operate.

Challenge 3: Dashboard Access

  The Wazuh Dashboard required successful communication with the supporting Wazuh components.
  Resolution: Container status and service logs were checked to troubleshoot the deployment.

### Screenshots and Evidence

  The following screenshots will provide evidence of the installation:
  
  1. Ubuntu server terminal.
 
  2. Docker version verification.
 
  3. Docker Compose version verification.
 
  4. Wazuh Docker deployment process.
 
  5. Running Wazuh containers.
  
  6. Wazuh Dashboard login page.
  
  7. Successfully accessed Wazuh Dashboard.
 
  8. Wazuh platform overview.

## Findings and Recommendations

### Findings

  1. The Docker-based deployment provided a centralized SIEM environment containing the Wazuh Manager, Indexer and Dashboard.
 
  2. The deployment demonstrated how containerization can simplify the management of multiple interconnected SIEM components.
 
  3. The installation process also highlighted the importance of adequate disk space, network configuration and service verification.

### Recommendations

  1. Regularly monitor Docker container health.
 
  2. Maintain sufficient storage capacity.
 
  3. Protect dashboard credentials.
 
  4. Restrict access to management interfaces.
 
  5. Regularly update Wazuh components.
 
  6. Maintain backups of important configuration files.
 
  7. Monitor container logs for operational errors.
 
  8. Verify that all SIEM components remain operational.

Lessons Learned

  This installation strengthened my practical understanding of Linux system administration, Docker containerization and SIEM deployment.
  
  I gained experience troubleshooting deployment challenges, verifying container status and accessing the Wazuh monitoring interface.
  
  The project also improved my understanding of how the Wazuh Manager, Indexer and Dashboard work together to provide centralized security monitoring.



