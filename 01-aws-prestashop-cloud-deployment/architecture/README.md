# AWS Cloud Architecture

## 1. Overview

This directory documents the cloud architecture used to deploy the PrestaShop e-commerce application on Amazon Web Services (AWS).

The infrastructure uses Amazon EC2 for application hosting and Amazon RDS for managed MySQL database services.

## 2. Architecture Components

| AWS Component | Function |
|---|---|
| Amazon VPC | Provides the cloud networking environment. |
| Subnet | Provides network segmentation within the VPC. |
| Security Groups | Control inbound and outbound network traffic. |
| Amazon EC2 | Hosts the Ubuntu server and PrestaShop application. |
| Amazon RDS | Provides managed MySQL database services. |

## 3. Application Architecture

The deployment follows a web application and database architecture.

The main components are:

1. A user accesses the PrestaShop storefront through a web browser.
2. Apache receives and processes incoming HTTP requests.
3. PHP executes the PrestaShop application.
4. PrestaShop communicates with the MySQL database hosted on Amazon RDS.
5. The application returns the requested content to the user.

## 4. Network Architecture

Amazon VPC provides the networking environment for the deployment.

Subnets and security groups provide network organization and traffic control.

Security groups are configured to regulate communication between the application server and database service.

## 5. Architecture Diagram

The architecture diagram will be maintained in this directory.

**Diagram file:** `architecture-diagram.png`

## 6. Architecture Documentation

For further technical details, see:

- [AWS Architecture Details](aws-architecture.md)
- [Deployment Guide](../documentation/deployment-guide.md)
- [Project Overview](../documentation/project-overview.md)

## 7. Screenshots

Visual evidence of the AWS infrastructure configuration is available in the [screenshots directory](../screenshots/).

## 8. Conclusion

This architecture demonstrates how AWS compute, networking, and managed database services can be integrated to host a web application in the cloud.

