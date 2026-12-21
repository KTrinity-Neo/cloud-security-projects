# AWS Architecture — Technical Documentation

## 1. Introduction

This document describes the AWS infrastructure components used in the deployment of the PrestaShop e-commerce application.

The architecture integrates AWS compute, networking, and database services to provide an environment for hosting the application.

## 2. AWS Infrastructure

### 2.1 Amazon Virtual Private Cloud (VPC)

Amazon VPC provides the logically isolated networking environment in which the cloud resources are configured.

It enables control over network addressing, subnet configuration, routing, and security.

### 2.2 Subnet

A subnet was configured within the VPC to provide network placement for the deployed resources.

### 2.3 Security Groups

Security groups act as virtual firewalls controlling network traffic to AWS resources.

They were configured to manage access to the EC2 instance and RDS database.

### 2.4 Amazon EC2

Amazon EC2 provides the virtual server used to host the PrestaShop application.

The instance runs Ubuntu Linux and provides the environment for Apache, PHP, and the application files.

### 2.5 Amazon RDS

Amazon RDS provides the managed MySQL database service.

It stores the application data required by PrestaShop and allows the application server to communicate with the database over the configured network connection.

## 3. Application Technology Stack

| Layer | Technology | Responsibility |
|---|---|---|
| Application | PrestaShop 9.2.1 | E-commerce functionality |
| Runtime | PHP 8.5.4 | Application execution |
| Web Server | Apache | HTTP request handling |
| Database | MySQL | Application data storage |
| Compute | Amazon EC2 | Application hosting |
| Database Service | Amazon RDS | Managed database hosting |
| Networking | Amazon VPC | Network infrastructure |

## 4. Network Communication

The application relies on communication between the web server and database.

The general communication flow is:

1. A visitor sends a request to the PrestaShop storefront.
2. Apache receives the HTTP request.
3. PHP processes the application request.
4. PrestaShop communicates with the RDS MySQL database when database access is required.
5. The application generates a response for the visitor.

## 5. Security Design Considerations

The following security controls should be considered when implementing this architecture:

- Restrict SSH access to trusted administrative IP addresses.
- Allow web traffic only through the required HTTP and HTTPS ports.
- Restrict MySQL access to the authorized application server security group.
- Avoid exposing database credentials in source code or public documentation.
- Keep the operating system and application dependencies updated.
- Enable database backups and monitoring.
- Implement HTTPS using a valid TLS certificate.
- Review AWS security group rules regularly.

These are security recommendations and should not be interpreted as confirmation that every control has already been implemented.

## 6. Scalability and Future Improvements

Potential improvements include:

- Deploying the application behind an Application Load Balancer.
- Introducing Auto Scaling for application servers.
- Using Amazon CloudWatch for monitoring and alerting.
- Implementing AWS Systems Manager for secure server management.
- Using AWS Secrets Manager for database credentials.
- Implementing automated infrastructure provisioning with Terraform.

## 7. Conclusion

The architecture demonstrates the integration of AWS EC2, Amazon RDS, VPC networking, and Linux-based application hosting.

It provides a foundation for exploring more advanced cloud engineering, automation, and cloud security practices.
