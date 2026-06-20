# Ansible Configuration Management

## Project Overview

This project demonstrates Configuration Management and Automation using Ansible on AWS EC2 instances.

The Ansible Control Node manages multiple remote servers and automates Apache web server installation, service management, and website deployment.

## Architecture

Ansible Master Server
|
├── Web Server 1
|
└── Web Server 2

## Technologies Used

* AWS EC2
* Ansible
* Amazon Linux 2023
* SSH
* Apache HTTP Server
* YAML

## Project Structure

ansible-configuration-management/

├── inventory

├── apache-install.yml

├── README.md

└── screenshots/

## Prerequisites

* 1 Ansible Master Server
* 2 Managed Nodes
* SSH Connectivity
* Ansible Installed on Master Server

## Inventory File

```ini
[webservers]
172.31.15.219
172.31.13.19

[webservers:vars]
ansible_user=ec2-user
```

## Playbook

The playbook performs the following tasks:

* Install Apache HTTP Server
* Start Apache Service
* Enable Apache at Boot
* Deploy Custom Web Page

## Verify Connectivity

```bash
ansible webservers -i inventory -m ping
```

Expected Output:

```bash
SUCCESS
SUCCESS
```

## Run Playbook

```bash
ansible-playbook -i inventory apache-install.yml
```

## Verify Apache Service

```bash
ansible webservers -i inventory -a "systemctl status httpd"
```

## Website Verification

Access the application using:

```text
http://<web-server-1-public-ip>

http://<web-server-2-public-ip>
```

Output:

```html
Ansible Deployment Success

Created by Vignesh
```

## Features

* Automated Server Configuration
* Multi-Server Management
* Agentless Architecture
* SSH Based Communication
* Infrastructure Automation
* Centralized Administration

## Project Outcome

Successfully automated web server provisioning and website deployment across multiple AWS EC2 instances using Ansible Playbooks.

## Screenshots

* AWS EC2 Instances
* Ansible Ping Success
* Playbook Execution
* Apache Service Status
* Website on Web Server 1
* Website on Web Server 2

## Author

Vignesh S

DevOps Engineer | AWS Cloud | Linux | Docker | Kubernetes | Terraform | Ansible
