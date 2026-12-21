# AWS PrestaShop Deployment Guide

## 1. Introduction

This guide documents the practical deployment of PrestaShop on Amazon Web Services (AWS).

The deployment uses an Ubuntu EC2 instance for application hosting and Amazon RDS MySQL for database management.

## 2. AWS Infrastructure Provisioning

### 2.1 Amazon VPC

An Amazon Virtual Private Cloud (VPC) was used to provide the networking environment for the deployment.

The VPC provides network isolation and allows AWS resources to communicate through configured networking components.

### 2.2 Subnet Configuration

A subnet was configured within the VPC to host the required AWS resources.

### 2.3 Security Groups

Security groups were configured to control inbound and outbound traffic.

The EC2 security group controls access to the application server, while the RDS security group controls database connectivity.

### 2.4 Amazon EC2

An Ubuntu-based EC2 instance was provisioned to host the PrestaShop application.

The instance was configured to provide the compute resources required for the web server and application runtime.

### 2.5 Amazon RDS

An Amazon RDS MySQL database instance was created to provide managed database services for PrestaShop.

Database connectivity was configured to allow the application server to communicate with the database.

## 3. EC2 Server Preparation

After provisioning the EC2 instance, an SSH connection was established to access the Ubuntu server.

The server was prepared for application deployment by updating system packages and installing the required software.

## 4. Web Server Installation

Apache was installed and configured as the web server responsible for handling HTTP requests and serving the PrestaShop application.

The Apache service was started and checked to confirm that it was running.

## 5. PHP Installation and Configuration

PHP 8.5.4 was installed together with the extensions required by PrestaShop.

The PHP configuration was reviewed to ensure compatibility with the application requirements.

## 6. PrestaShop Deployment

The PrestaShop 9.2.1 application files were deployed to the web server directory.

The required permissions and application configuration were prepared before proceeding with the installation.

## 7. Database Integration

The PrestaShop installation was configured to use the Amazon RDS MySQL database.

The database connection details were supplied during the installation process.

The application was then connected to the database to complete its setup.

## 8. Application Installation and Verification

The PrestaShop installation process was completed through the web-based installer.

After installation, the following checks were performed:

- PrestaShop storefront accessibility.
- Administration dashboard accessibility.
- Successful application setup.
- Database connectivity.
- Removal of the installation directory.

## 9. Swap Memory Configuration

Swap memory was configured on the Ubuntu server to provide additional virtual memory.

This helped provide additional memory capacity during application operation.

## 10. Deployment Result

The deployment resulted in a functioning PrestaShop e-commerce application hosted on AWS EC2 and connected to an Amazon RDS MySQL database.

Screenshots documenting the deployment stages are available in the repository's `screenshots/` directory.

## 11. Conclusion

This deployment demonstrates the integration of AWS cloud infrastructure, Linux administration, Apache, PHP, and managed database services to host a web application.

