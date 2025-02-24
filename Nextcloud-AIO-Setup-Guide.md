# Nextcloud AIO Setup Guide

## Introduction
Nextcloud AIO (All-In-One) provides a convenient way to deploy and maintain a full Nextcloud installation, including all necessary services, in a single Docker container.

## Prerequisites
- Docker installed
- Nextcloud AIO container running in your Docker stack

## Configuration Steps

### Step 1: Accessing the Nextcloud AIO UI
1. Open your browser and navigate to `http://<your-ip-address>:8086/setup`.
2. Follow the initial setup wizard to create an admin account.

### Step 2: Initial Setup Wizard
1. Choose a data folder location (e.g., `/var/www/html/data`).
2. Select the database type and enter the database credentials.
3. Click `Finish Setup`.

### Step 3: Adding External Storage
1. Navigate to `Settings` in the top-right corner.
2. Go to `External storages` under the `Administration` section.
3. Click `Add storage` and configure the storage settings (e.g., local, FTP, WebDAV).
4. Click `Save`.

### Step 4: Configuring Apps
1. Go to `Apps` in the top-left menu.
2. Browse and install the desired apps to extend Nextcloud's functionality (e.g., Calendar, Contacts, Tasks).
3. Configure each app as needed.

### Step 5: Setting Up User Accounts
1. Navigate to `Users` in the top-right menu.
2. Click `Add user`.
3. Enter the user details (username, display name, email, and password).
4. Assign the user to a group if necessary.
5. Click `Create`.

### Step 6: Configuring Security Settings
1. Go to `Settings` in the top-right corner.
2. Navigate to `Security` under the `Personal` section.
3. Enable two-factor authentication (2FA) and configure other security settings as needed.

### Notes
- Ensure all paths and environment variables are updated in the `nextcloud.yaml` file.
- Regularly backup your `config` and `data` directories to save your settings and files.

### Troubleshooting
- **Common Issues**: List common issues and solutions.
- **Logs**: Check Nextcloud logs for error messages.
- **Support**: Link to the Nextcloud community and support resources.
