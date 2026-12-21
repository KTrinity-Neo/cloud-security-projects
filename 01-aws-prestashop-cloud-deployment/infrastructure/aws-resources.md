# AWS Resources — Infrastructure Documentation

## 1. Introduction

This document provides a technical overview of the AWS resources provisioned for the PrestaShop cloud deployment.

The project uses Amazon Web Services to host the e-commerce application and its database.

## 2. Amazon EC2

**Purpose:** Application hosting.

An Amazon EC2 instance running Ubuntu Linux was provisioned to host the PrestaShop application.

| Configuration | Details |
|---|---|
| AWS Service | Amazon EC2 |
| Operating System | Ubuntu Linux |
| Web Server | Apache |
| PHP Version | 8.5.4 |
| Application | PrestaShop 9.2.1 |

The EC2 instance provides the computing environment required to run the web application.

## 3. Amazon RDS

**Purpose:** Managed database hosting.

Amazon RDS was provisioned with MySQL as the database engine.

| Configuration | Details |
|---|---|
| AWS Service | Amazon RDS |
| Database Engine | MySQL |
| Purpose | PrestaShop database management |
| Connectivity | EC2 application server to RDS |

The database stores application information required by PrestaShop.

Database credentials and sensitive connection information are intentionally excluded from this repository.

## 4. Amazon VPC

**Purpose:** Cloud networking.

Amazon VPC provides the logically isolated networking environment for the deployed AWS resources.

It supports network configuration, resource communication, and security controls.

## 5. Subnet

**Purpose:** Network segmentation.

A subnet was configured within the VPC to provide network placement for the deployed resources.

## 6. Security Groups

**Purpose:** Network traffic control.

Security groups act as virtual firewalls controlling inbound and outbound traffic.

The project uses security groups to regulate access to the EC2 instance and RDS database.

Recommended practices include:

- Restrict SSH access to trusted administrative IP addresses.
- Permit only necessary web traffic.
- Allow database access only from authorized application resources.
- Avoid unnecessary public exposure.

## 7. Application Technology Stack

| Component | Technology |
|---|---|
| Cloud Provider | AWS |
| Compute | Amazon EC2 |
| Database Hosting | Amazon RDS |
| Database Engine | MySQL |
| Operating System | Ubuntu Linux |
| Web Server | Apache |
| Application Runtime | PHP 8.5.4 |
| E-commerce Platform | PrestaShop 9.2.1 |

## 8. Infrastructure Management

The AWS Management Console was used to provision and configure the infrastructure resources.

Future improvements could include infrastructure automation using Terraform or AWS CloudFormation.

## 9. Security Considerations

The following improvements are recommended:

- Enable RDS automated backups.
- Restrict database network accessibility.
- Protect application and database credentials.
- Apply regular operating system updates.
- Monitor AWS resources using Amazon CloudWatch.
- Configure HTTPS using a trusted TLS certificate.
- Review security group rules regularly.

These are recommendations and should not be interpreted as confirmation that every control has been implemented.

## 10. Future Improvements

Potential infrastructure enhancements include:

- Terraform-based infrastructure provisioning.
- AWS Systems Manager for server management.
- AWS Secrets Manager for credential protection.
- Amazon CloudWatch for monitoring and alerting.
- Application Load Balancer for traffic distribution.
- Improved backup and disaster recovery procedures.

## 11. Conclusion

The infrastructure demonstrates the practical use of AWS compute, networking, and managed database services to host a cloud-based e-commerce application.

It provides a foundation for further learning in cloud engineering, infrastructure automation, and cloud security.
