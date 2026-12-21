# AWS Infrastructure Documentation

## 1. Introduction

This directory documents the AWS infrastructure provisioned for the PrestaShop cloud deployment.

The project uses AWS compute, networking, and managed database services to host the e-commerce application.

## 2. AWS Resources

| AWS Resource | Purpose |
|---|---|
| Amazon EC2 | Hosts the Ubuntu application server |
| Amazon RDS | Provides the MySQL database |
| Amazon VPC | Provides the networking environment |
| Subnet | Provides network segmentation |
| Security Groups | Control network traffic |

## 3. Compute Infrastructure

### Amazon EC2

An Ubuntu-based EC2 instance was provisioned to host the PrestaShop application.

The instance runs:
- Ubuntu Linux
- Apache Web Server
- PHP 8.5.4
- PrestaShop 9.2.1

## 4. Database Infrastructure

### Amazon RDS

Amazon RDS was provisioned with MySQL as the database engine.

It provides managed database services for storing PrestaShop application data.

Database credentials and sensitive connection information are excluded from this repository.

## 5. Network Infrastructure

### Amazon VPC

The VPC provides the networking environment for the deployed resources.

### Subnet

A subnet was configured within the VPC for resource placement.

### Security Groups

Security groups regulate traffic to the EC2 instance and RDS database.

## 6. Infrastructure Management

AWS Management Console was used to provision and configure the infrastructure resources.

Future improvements could include infrastructure automation using Terraform or AWS CloudFormation.

## 7. Related Documentation

- [AWS Architecture](../architecture/aws-architecture.md)
- [Deployment Guide](../documentation/deployment-guide.md)
- [Security Assessment](../security/security-assessment.md)
- [Security Recommendations](../security/security-recommendations.md)

## 8. Screenshots

Visual evidence of the provisioned AWS infrastructure is available in the [screenshots directory](../screenshots/).

## 9. Conclusion

The infrastructure demonstrates the use of AWS services to provision and operate a cloud-hosted web application.

