# AWS PrestaShop Deployment — Security Assessment

## 1. Introduction

This document evaluates the security considerations associated with deploying PrestaShop on AWS using Amazon EC2 and Amazon RDS.

The assessment covers cloud infrastructure, network access, server configuration, database security, and application-level protection.

## 2. AWS Infrastructure Security

### Amazon VPC
The VPC provides network isolation for AWS resources.

Security considerations:
- Review network configuration.
- Restrict unnecessary network exposure.
- Apply appropriate subnet and routing configurations.

### Security Groups
Security groups control network traffic to AWS resources.

Security considerations:
- Restrict SSH access to trusted administrative IP addresses.
- Allow only required web traffic.
- Restrict database access to the application server's security group.
- Remove unnecessary inbound rules.

## 3. EC2 Server Security

The EC2 instance hosts the Ubuntu operating system and PrestaShop application.

Recommended controls:
- Apply regular operating system updates.
- Use SSH key-based authentication.
- Restrict administrative access.
- Review file and directory permissions.
- Monitor server logs.
- Disable unnecessary services.

## 4. Database Security

Amazon RDS provides the MySQL database service.

Recommended controls:
- Use strong database credentials.
- Restrict database network access.
- Avoid exposing database credentials publicly.
- Enable automated backups.
- Use encryption at rest and in transit where supported and configured.

## 5. Web Application Security

PrestaShop provides the e-commerce functionality.

Security considerations:
- Remove the installation directory after setup.
- Protect the administration interface.
- Keep PrestaShop and its dependencies updated.
- Configure HTTPS.
- Avoid exposing sensitive application configuration files.

## 6. Identified Security Improvement Areas

The following areas should be reviewed before production use:

| Area | Recommended Improvement |
|---|---|
| SSH Access | Restrict access to trusted IP addresses |
| Web Traffic | Configure HTTPS |
| Database | Verify restricted network accessibility |
| Credentials | Use a secure secrets management solution |
| Monitoring | Configure AWS CloudWatch |
| Backups | Enable and test database backups |
| Server | Apply regular security updates |
| Application | Maintain PrestaShop security updates |

These are assessment recommendations, not claims that vulnerabilities were confirmed.

## 7. Conclusion

The deployment demonstrates foundational cloud security concepts through AWS networking, security groups, Linux administration, and managed database services.

Further security hardening and continuous monitoring are recommended before production deployment.

