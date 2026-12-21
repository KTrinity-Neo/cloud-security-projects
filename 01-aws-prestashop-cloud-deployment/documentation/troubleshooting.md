# PrestaShop Deployment Troubleshooting

## 1. Introduction

This document describes common issues encountered during the AWS PrestaShop deployment and the troubleshooting steps used to address them.

## 2. Apache Service Issues

**Issue:** Apache fails to start or does not serve the application.

**Troubleshooting:**
- Check the Apache service status.
- Review Apache error logs.
- Verify the Apache configuration.
- Confirm that the required ports are accessible through the EC2 security group.

Useful command:

```bash
sudo systemctl status apache2
```

## 3. PHP Configuration Issues

**Issue:** PrestaShop installation encounters PHP compatibility or configuration problems.

**Troubleshooting:**
- Verify the installed PHP version.
- Check that required PHP extensions are installed.
- Review the active PHP configuration.
- Restart Apache after making configuration changes.

Useful command:

```bash
php -v
```

## 4. Database Connectivity Issues

**Issue:** PrestaShop cannot connect to the Amazon RDS MySQL database.

**Troubleshooting:**
- Verify the database endpoint.
- Confirm the database name and username.
- Check the database password.
- Verify that the RDS security group allows database traffic from the EC2 security group.
- Confirm that the database is available.

## 5. PrestaShop Installation Issues

**Issue:** The PrestaShop installation process does not complete successfully.

**Troubleshooting:**
- Confirm that Apache and PHP are operational.
- Verify that required PHP extensions are available.
- Check application directory permissions.
- Review Apache and PHP error logs.
- Confirm database connectivity.

## 6. Apache and PHP Log Inspection

Application and server errors can be investigated through system logs.

Useful commands:

```bash
sudo tail -n 50 /var/log/apache2/error.log
```

```bash
sudo journalctl -u apache2
```

## 7. Swap Memory Configuration

**Issue:** The server has limited available memory during installation or operation.

**Troubleshooting:**
- Check current memory usage.
- Verify swap configuration.
- Confirm that swap is active.

Useful commands:

```bash
free -h
```

```bash
swapon --show
```

## 8. Security Considerations

When troubleshooting a cloud deployment:

- Avoid exposing database credentials in logs or screenshots.
- Do not publish private SSH keys or access tokens.
- Restrict database access to authorized resources.
- Avoid opening unnecessary inbound ports.
- Review system logs for errors and suspicious activity.

## 9. Conclusion

Systematic troubleshooting helps maintain application availability and identify configuration issues.

The commands and checks documented here provide a foundation for diagnosing common problems involving Apache, PHP, MySQL connectivity, and Ubuntu server resources.

