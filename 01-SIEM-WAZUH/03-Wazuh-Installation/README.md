Wazuh SIEM Installation and Configuration

Introduction

  This section documents the installation and configuration of Wazuh SIEM on an Ubuntu Linux server using Docker.
  Wazuh is an open-source security monitoring platform that provides threat detection, security event monitoring, log analysis and endpoint protection capabilities.
  The deployment was carried out in a virtualized lab environment using Oracle VirtualBox.

The Wazuh platform was deployed using a single-node Docker architecture consisting of three major components:
  Wazuh Manager
  Wazuh Indexer
  Wazuh Dashboard

Installation Objectives

The objectives of the installation were to:
  Prepare an Ubuntu server for SIEM deployment.
  Install and configure Docker.
  Deploy Wazuh using Docker containers.
  Establish communication between Wazuh components.
  Verify that the Wazuh services were operational.
  Access the Wazuh Dashboard through a web browser.
  Prepare the SIEM platform for endpoint integration.

Components

  Ubuntu Linux 26.04.1 LTS: Wazuh server operating system 
  Wazuh 4.14: SIEM platform 
  Docker 29.1.3: Container deployment 
  Oracle VirtualBox 7.2.22: Virtualization environment 
  Google Chrome: Wazuh Dashboard access 

Practical Installation Activities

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

Important Commands used and Their Functions

  docker --version: Checks Docker installation 
  docker compose version: Checks Docker Compose 
  docker ps: Lists running containers 
  docker ps -a: Lists all containers 
  docker logs CONTAINER_NAME: Displays container logs 
  docker compose up -d: Starts configured containers 
  docker compose down: Stops and removes containers in the Compose project 
  ip addr: Displays network interface information 
  df -h: Checks available disk space 

Installation Challenges and Troubleshooting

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

Screenshots and Evidence

  The following screenshots will provide evidence of the installation:
  Ubuntu server terminal.
  Docker version verification.
  Docker Compose version verification.
  Wazuh Docker deployment process.
  Running Wazuh containers.
  Wazuh Dashboard login page.
  Successfully accessed Wazuh Dashboard.
  Wazuh platform overview.

Findings and Recommendations

Findings

  The Docker-based deployment provided a centralized SIEM environment containing the Wazuh Manager, Indexer and Dashboard.
  The deployment demonstrated how containerization can simplify the management of multiple interconnected SIEM components.
  The installation process also highlighted the importance of adequate disk space, network configuration and service verification.

Recommendations

  Regularly monitor Docker container health.
  Maintain sufficient storage capacity.
  Protect dashboard credentials.
  Restrict access to management interfaces.
  Regularly update Wazuh components.
  Maintain backups of important configuration files.
  Monitor container logs for operational errors.
  Verify that all SIEM components remain operational.

Lessons Learned

  This installation strengthened my practical understanding of Linux system administration, Docker containerization and SIEM deployment.
  I gained experience troubleshooting deployment challenges, verifying container status and accessing the Wazuh monitoring interface.
  The project also improved my understanding of how the Wazuh Manager, Indexer and Dashboard work together to provide centralized security monitoring.


Project: SIEM Deployment and Endpoint Monitoring

Section: Wazuh Installation and Configuration

Platform: Wazuh 4.14 | Ubuntu Linux | Docker
