# PrestaShop Installation Guide

## 1. Introduction

This guide documents the installation and configuration of PrestaShop 9.2.1 on an Ubuntu Linux server hosted on Amazon EC2.

The application uses Apache as its web server, PHP as its runtime environment, and Amazon RDS MySQL as its database service.

## 2. Prerequisites

The following infrastructure and software components were prepared:

- An operational Ubuntu EC2 instance.
- An Amazon RDS MySQL database.
- Configured AWS networking and security groups.
- SSH access to the EC2 instance.
- Apache web server.
- PHP 8.5.4 and required PHP extensions.
- PrestaShop 9.2.1 application files.

## 3. Server Preparation

The Ubuntu server was accessed through SSH.

System packages were updated, and the server was prepared for the installation of the web server and application dependencies.

## 4. Apache Installation

Apache was installed to provide web server functionality.

After installation, the Apache service was started and its status checked to verify that it was operational.

## 5. PHP Installation

PHP 8.5.4 was installed alongside the extensions required by PrestaShop.

The PHP configuration was reviewed and adjusted where necessary to support the application.

## 6. PrestaShop Application Setup

The PrestaShop 9.2.1 application files were placed in the Apache web root.

The application directory was prepared with the necessary file permissions for installation.

## 7. Database Configuration

The Amazon RDS MySQL database was used as the application's database backend.

The following connection information was provided during the PrestaShop installation:

- Database server address.
- Database name.
- Database username.
- Database password.
- Database port.

Actual database credentials and endpoints are intentionally excluded from this public documentation.

## 8. PrestaShop Installation

The installation process was completed through the PrestaShop web installer.

The installer was used to configure the store and establish the database connection.

## 9. Installation Verification

After installation, the following components were verified:

- Public PrestaShop storefront.
- PrestaShop administration dashboard.
- Application availability through the web server.
- Database connectivity.

## 10. Post-Installation Security

After completing the installation:

- The PrestaShop installation directory was removed.
- Access to the administration area was verified.
- Sensitive installation information was excluded from public documentation.

## 11. Final Result

PrestaShop 9.2.1 was successfully installed and made accessible through the Apache web server on the AWS EC2 instance.

The application used Amazon RDS MySQL for database management.

## 12. Evidence

Screenshots showing the installation process and final application state are available in the repository's `screenshots/` directory.

