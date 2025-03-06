# Guacamole Setup Guide

## Introduction
Apache Guacamole is a clientless remote desktop gateway. It supports standard protocols like VNC, RDP, and SSH and allows you to access your desktop from a web browser.

## Prerequisites
- Docker installed
- Guacamole container running in your Docker stack

## Configuration Steps
### Step 1: Setting up MariaDB
1. Ensure a user 'guacamole' is created in MariaDB.
2. Create a database for 'guacamole' with appropriate permissions.
3. Use the following SQL commands:

   ```sh
   docker exec -it mariadb.${HOST_NAME} /usr/bin/mariadb -u root -p
   CREATE DATABASE guacamole;
   CREATE USER 'guac_user'@'%' IDENTIFIED BY 'your_password';
   GRANT ALL PRIVILEGES ON guacamole.* TO 'guac_user'@'%';
   FLUSH PRIVILEGES;
   quit;

   docker cp /path/to/scripts/guac_initdb.sql mariadb.${HOST_NAME}:/guac_initdb.sql
   docker exec -i mariadb.${HOST_NAME} bash -c "/usr/bin/mariadb -u guac_user -p'YOURPASSWORD' guacamole < /guac_initdb.sql"


### Step 2: Accessing the Guacamole UI
1. Open your browser and navigate to `http://<your-ip-address>:8080/guacamole`.
2. Log in with the default credentials (`guacadmin` / `guacadmin`).

### Step 3: Create new Admin Account and disable guacadmin
1. Navigate to the `Users` tab.
2. Select **New User**, and fill in all the required info. Ensure you select all permissions, **Save**
   < * Note: ⚠️ Create all other users you require. Best practice is to give them minimal permissions.

   ![guacamole newuser](https://github.com/ajgillis04/GillisDockerDepot/wiki/guacamole_newuser.png)


3. **Logoff**, and **Login** as the new Admin user, **Settings, Users**, Select **guacadmin**, and enable **Login Disabled, Save**

   ![guacamole Disableuser](https://github.com/ajgillis04/GillisDockerDepot/wiki/guacamole_disableuser.png)

### Step 4: Adding Users
1. Go to the `Users` tab.
2. Click `New User`.
3. Enter the user details (username, password, permissions).
4. Click `Save`.

### Step 5: Configuring Connections
1. Navigate to the `Connections` tab.
2. Click `New Connection`.
3. Configure the connection settings:
   - **Name**: Give your connection a meaningful name.
   - **Protocol**: Choose the protocol (VNC, RDP, SSH).
   - **Parameters**: Enter the necessary parameters (hostname, port, username, password).
4. Click `Save`.

### Step 6: Assigning Connections to Users
1. Go to the `Users` tab.
2. Click on the user you want to assign connections to.
3. Navigate to the `Connections` tab within the user settings.
4. Add the desired connections.
5. Click `Save`.

### Step 7: Customizing Settings
1. Navigate to the `Settings` tab.
2. Customize global settings according to your preferences (e.g., theme, language).
3. Click `Save`.


