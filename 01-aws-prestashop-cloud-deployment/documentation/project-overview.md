# Project Overview: AWS PrestaShop Cloud Deployment

## 1. Introduction

This project documents the deployment of a PrestaShop e-commerce application on Amazon Web Services (AWS).

The application was hosted on an Ubuntu Linux server running on Amazon EC2, while Amazon RDS provided the MySQL database service.

The project demonstrates practical experience with cloud infrastructure provisioning, Linux system administration, web server configuration, database integration, and foundational cloud security.

## 2. Project Goals

The main objectives were to:

- Provision cloud infrastructure using AWS.
- Launch and configure an Ubuntu EC2 instance.
- Create an Amazon RDS MySQL database.
- Configure VPC networking and security groups.
- Install and configure Apache and PHP.
- Deploy PrestaShop and connect it to the database.
- Verify that the application and administration dashboard were accessible.
- Document the implementation with screenshots.

## 3. Architecture Overview

The deployment consists of the following major components:

### Amazon VPC
Provides the networking environment for the AWS resources.

### Amazon EC2
Hosts the Ubuntu Linux operating system and the PrestaShop application.

### Amazon RDS
Provides the managed MySQL database used by PrestaShop.

### Security Groups
Control network traffic to the EC2 instance and RDS database.

### Apache
Handles incoming HTTP requests and serves the PrestaShop application.

### PHP
Provides the server-side runtime required by PrestaShop.

### PrestaShop
The e-commerce application deployed and configured as part of this project.

## 4. Technologies Used

| Technology | Description |
|---|---|
| Amazon Web Services | Cloud infrastructure provider |
| Amazon EC2 | Virtual server hosting |
| Amazon RDS | Managed relational database |
| Amazon VPC | Cloud networking |
| Security Groups | Network access control |
| Ubuntu Linux | Server operating system |
| Apache | Web server |
| PHP 8.5.4 | Application runtime |
| MySQL | Relational database |
| PrestaShop 9.2.1 | E-commerce application |

## 5. Implementation Summary

The project was completed through the following stages:

1. Created and configured the AWS networking environment.
2. Provisioned an EC2 instance running Ubuntu.
3. Provisioned an Amazon RDS MySQL database.
4. Configured security groups and network connectivity.
5. Connected to the EC2 instance and prepared the server.
6. Installed and configured Apache and PHP.
7. Deployed and installed PrestaShop.
8. Connected PrestaShop to the RDS database.
9. Verified the storefront and administration dashboard.
10. Removed the PrestaShop installation directory after setup.
11. Configured swap memory on the server.
12. Captured screenshots and documented the deployment.

## 6. Project Outcomes

The project resulted in a successfully deployed PrestaShop application with:

- An operational Ubuntu EC2 server.
- Apache configured to serve the application.
- PHP installed with the required application extensions.
- An Amazon RDS MySQL database.
- A functioning PrestaShop storefront.
- Access to the PrestaShop administration dashboard.
- Deployment screenshots and supporting documentation.

## 7. Security Considerations

Security was considered throughout the deployment process.

Important considerations include:

- Restricting inbound network access through security groups.
- Avoiding public exposure of database credentials.
- Keeping sensitive infrastructure information out of public documentation.
- Removing the PrestaShop installation directory after installation.
- Reviewing database network accessibility.
- Implementing HTTPS, monitoring, backups, and additional hardening before production use.

## 8. Learning Outcomes

This project provided practical experience in:

- AWS infrastructure provisioning.
- Cloud networking fundamentals.
- Linux server administration.
- Web server installation and configuration.
- Database provisioning and connectivity.
- PHP-based application deployment.
- Basic cloud security practices.
- Technical documentation and project presentation.

## 9. Conclusion

The AWS PrestaShop Cloud Deployment project demonstrates the practical process of hosting an e-commerce application using AWS cloud infrastructure.

It provides a foundation for further learning in cloud engineering, infrastructure security, automation, and production cloud architecture.

