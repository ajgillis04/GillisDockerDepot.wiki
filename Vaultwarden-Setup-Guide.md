# Vaultwarden Setup Guide

## Introduction
Vaultwarden is a more efficient re-implementation of the Bitwarden server API aimed at self-hosting. It is compatible with Bitwarden clients and provides a secure way to manage passwords.

## Prerequisites
- Docker installed
- Vaultwarden container running in your Docker stack
- A domain name and SSL certificate (optional but recommended for security)

## Configuration Steps

### Step 1: Accessing the Vaultwarden UI
1. Open your browser and navigate to `http://<your-ip-address>:<port>`.
> **⚠️ Hint: Depending on your setup you might not be able to reach by IP and need to use the domain name (i.e. vault.example.com)
2. Log in with your Vaultwarden credentials.
3. If everything looks ok go to the admin page to configure Valutwarden's settings
   ```
    http://<your-ip-address>:<port>/admin`.
   ```
### Step 2: Genertal settings
1. Once the admin page is open go to the `General settings` blade
2. Domain URL: https://vault.example.com
3. Require email verification on signups: Enable
4. Save



### Step 3: SMTP Email Settings
1. Navigate to the `SMTP Email Settings` tab.
2. 

### Step 4: Creating a Database
1. Navigate to the `Databases` tab.
2. Click `Add Database`.
3. Choose the database type (e.g., SQLite, PostgreSQL).
4. Enter the database connection details.
5. Click `Save`.

### Step 5: Configuring SSL
1. Go to the `Certificates` tab.
2. Enable SSL/TLS certificate management.
3. Follow the prompts to configure SSL settings, including uploading your certificate and private key.
4. Click `Save`.

### Step 6: Managing Users
1. Navigate to the `Users` tab.
2. Add new users or manage existing users.
3. Configure user permissions and roles.
4. Click `Save`.

### Step 7: Monitoring and Logs
1. Go to the `Dashboard` tab.
2. Monitor the status of your Vaultwarden instance, including active users and any errors.
3. Use the logs to troubleshoot issues.

### Notes
- Ensure all paths and environment variables are updated in the `vaultwarden.yaml` file.
- Regularly backup your `config` directory to save your settings and user data.

### Troubleshooting
- **Common Issues**: List common issues and solutions.
- **Logs**: Check Vaultwarden logs for error messages.
- **Support**: Link to the Vaultwarden community and support resources.
