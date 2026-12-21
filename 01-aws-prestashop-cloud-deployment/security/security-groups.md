# AWS Security Groups Configuration

## Overview

AWS Security Groups were configured to control inbound and outbound network traffic to the EC2 instance hosting the PrestaShop application.

Security Groups act as virtual firewalls that help protect AWS resources by allowing only authorized traffic.

## Inbound Rules

The following inbound rules were configured:

| Type | Protocol | Port | Source | Purpose |
|---|---|---|---|---|
| SSH | TCP | 22 | My IP | Secure administrative access |
| HTTP | TCP | 80 | 0.0.0.0/0 | Allow web traffic |
| HTTPS | TCP | 443 | 0.0.0.0/0 | Allow secure web traffic |

## Outbound Rules

The default outbound rule was retained to allow the EC2 instance to establish necessary external connections for package installation, updates, and application communication.

## Security Considerations

- SSH access should be restricted to trusted IP addresses.
- Public access to SSH (0.0.0.0/0) should be avoided.
- HTTP traffic should ideally be redirected to HTTPS.
- Only required ports should be exposed.
- Security Group rules should be reviewed periodically.

## Security Best Practices

1. Apply the principle of least privilege.
2. Restrict administrative access.
3. Enable HTTPS using a valid SSL/TLS certificate.
4. Remove unnecessary inbound rules.
5. Monitor network access and review security configurations.

## Conclusion

The Security Group configuration provides a basic network security layer for the PrestaShop deployment by controlling access to the EC2 instance and exposing only the required application services.

