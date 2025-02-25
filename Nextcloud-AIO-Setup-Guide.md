# Nextcloud AIO Setup Guide

## Introduction
Nextcloud AIO (All-In-One) provides a convenient way to deploy and maintain a full Nextcloud installation, including all necessary services, in a single Docker container.

## Prerequisites
- Docker installed
- Nextcloud AIO container running in your Docker stack

## Configuration Steps

### Step 1: Accessing and setting up the Nextcloud AIO UI
1. Open your browser and navigate to `http://<your-ip-address>:8086/setup`.
2. Copy the passphrase to a safe place of keeping and click Open Nextcloud AIO Login
3. On the next screen login using the password from step 2

![NextCloud Setup](https://gillisonline.com/wiki/GillisDockerDepot/nextcloud_setup.png)
![NextCloud Setup2](https://gillisonline.com/wiki/GillisDockerDepot/nextcloud_setup2.png)

4. Enter your domain name and click Submit domain
![NextCloud Setup3](https://gillisonline.com/wiki/GillisDockerDepot/nextcloud_setup3.png)

5. Select your optional containers, save, Submit timezone, and choose download and start containers
![NextCloud Setup4](https://gillisonline.com/wiki/GillisDockerDepot/nextcloud_setup4.png)
Note: I have something setup wrong between Traefik and Nextcloud. I need to add mediaserver network to the nextcloud-aio-apache container.

6. Initial setup complete. Copy (save it also) the Initial Nextcloud password and select Open Your Nextcloud
![NextCloud Setup5](https://gillisonline.com/wiki/GillisDockerDepot/nextcloud_setup5.png)

### Step 2: Configuration Nextcloud
1. For Account name or email type admin, and the password from the last step. Click Login
![NextCloud Config1](https://gillisonline.com/wiki/GillisDockerDepot/nextcloud_config1.png)
Note: You can go through the What's new, or click the x top right

2. Setup a whitelist for your IP. Top right select the A, administrative settings, security, Bruce-force IP whitelist, Add a new whitelist. Add your ISP assigned IP. I use /24 in case my ISP changes my IP.
![NextCloud Config2](https://gillisonline.com/wiki/GillisDockerDepot/nextcloud_config2.png)
![NextCloud Config3](https://gillisonline.com/wiki/GillisDockerDepot/nextcloud_config3.png)
Note: I do this to stop from locking yourself out in case of misconfiguration.

3. Password Policy, set this to any requirements you have
![NextCloud Config4](https://gillisonline.com/wiki/GillisDockerDepot/nextcloud_config4.png)

4. Setup Email Server. From the Administration go to Basic Settings, Email Server and enter the settings
![NextCloud Config6](https://gillisonline.com/wiki/GillisDockerDepot/nextcloud_config6.png)
Note: This is an important setting so the users you create in the next step will receive a message when you create their account.

5. Setup users and groups, Click on the A top right, accounts
![NextCloud Config5](https://gillisonline.com/wiki/GillisDockerDepot/nextcloud_config5.png)
Note: I use a script to create my accounts ie
export OC_PASS=whateverpassword
/var/www/html/occ user:add --password-from-env --display-name="Test User" --group="users" test@example.com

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
