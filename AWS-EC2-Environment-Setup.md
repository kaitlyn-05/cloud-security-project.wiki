## Overview
This document describes the initial setup of the AWS EC2 environment for the Risk-Based Detection of Vulnerable and Malicious Dependencies in Cloud-Native Software Supply Chains project. 
The EC2 instance will provide a Linux environment for developing and testing the application, running Docker containers, and implementing the software supply-chain security pipeline.

## AWS EC2 Configuration

The EC2 instance is intended to serve as the project's development and testing environment.

**Cloud Provider**: Amazon Web Services (AWS)

**Service**: Amazon EC2

**Operating System**: Ubuntu Server 

**Purpose**: Application development, containerization, and security testing

### Security Considerations
 
* Restrict SSH access to trusted IP addresses.

* Keep the EC2 private key secure.

* Avoid storing credentials or secrets in the GitHub repository.

* Monitor AWS resource usage to manage costs.

## Ubuntu Environment Setup
The following commands updated the package lists and installed available updates:

_sudo apt update_

_sudo apt upgrade -y_

## Docker Installation
Docker will be used to containerize the test application so that it can run in a consistent environment.

**Install Docker**

_sudo apt install -y docker.io_

**Enable and Start Docker**

_sudo systemctl enable --now docker_

**Verify Installation**

Check the installed Docker version:

_sudo docker --version_

**Run a test container:**

_sudo docker run hello-world_
<img width="1202" height="842" alt="Screenshot 2026-10-13 101638" src="https://github.com/user-attachments/assets/9c445681-0f74-42cc-887a-e9565f9d576f" />

## Next Steps

1. Configure Git and connect the EC2 environment to the GitHub repository.

1. Develop a small test application with dependencies.

1. Create a Dockerfile and build the application image.

1. Configure Syft, Grype, and Trivy.

1. Integrate the tools into a GitHub Actions workflow.

1. Implement and evaluate the risk-prioritization process.
