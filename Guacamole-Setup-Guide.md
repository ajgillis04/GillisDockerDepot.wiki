# Guacamole Setup Guide

## Introduction
Apache Guacamole is a clientless remote desktop gateway. It supports standard protocols like VNC, RDP, and SSH and allows you to access your desktop from a web browser.

## Prerequisites
- Docker installed
- Guacamole container running in your Docker stack

## Configuration Steps

### Step 1: Accessing the Guacamole UI
1. Open your browser and navigate to `http://<your-ip-address>:8080/guacamole`.
2. Log in with the default credentials (`guacadmin` / `guacadmin`).

### Step 2: Changing Default Admin Credentials
1. Navigate to the `Users` tab.
2. Click on `guacadmin`.
3. Change the username and password to more secure values.
4. Click `Save`.

### Step 3: Adding Users
1. Go to the `Users` tab.
2. Click `New User`.
3. Enter the user details (username, password, permissions).
4. Click `Save`.

### Step 4: Configuring Connections
1. Navigate to the `Connections` tab.
2. Click `New Connection`.
3. Configure the connection settings:
   - **Name**: Give your connection a meaningful name.
   - **Protocol**: Choose the protocol (VNC, RDP, SSH).
   - **Parameters**: Enter the necessary parameters (hostname, port, username, password).
4. Click `Save`.

### Step 5: Assigning Connections to Users
1. Go to the `Users` tab.
2. Click on the user you want to assign connections to.
3. Navigate to the `Connections` tab within the user settings.
4. Add the desired connections.
5. Click `Save`.

### Step 6: Customizing Settings
1. Navigate to the `Settings` tab.
2. Customize global settings according to your preferences (e.g., theme, language).
3. Click `Save`.

### Notes
- Ensure all paths and environment variables are updated in the `guacamole.yaml` file.
- Regularly backup your `config` directory to save your settings.

### Troubleshooting
- **Common Issues**: List common issues and solutions.
- **Logs**: Check Guacamole logs for error messages.
- **Support**: Link to the Guacamole community and support resources.
