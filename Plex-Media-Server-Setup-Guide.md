# Plex Media Server Setup Guide

## Introduction
Plex Media Server is a digital media server that allows you to organize, stream, and share your personal media collection.

## Prerequisites
- Docker installed
- Plex Media Server container running in your Docker stack
- Plex account

## Configuration Steps

### Step 1: Accessing the Plex UI
1. Open your browser and navigate to `http://<your-ip-address>:32400/web`.
2. Log in with your Plex account credentials.

### Step 2: Initial Setup Wizard
1. Follow the initial setup wizard to configure basic settings.
2. Choose your preferred language for the Plex interface.
3. Name your Plex server.

### Step 3: Adding Media Libraries
1. Navigate to the `Settings` tab.
2. Go to the `Libraries` section.
3. Click `Add Library` and select the type of media (e.g., Movies, TV Shows, Music).
4. Enter the path to your media folder.
5. Click `Save`.

### Step 4: Configuring Remote Access
1. Go to the `Settings` tab.
2. Navigate to the `Remote Access` section.
3. Enable remote access to allow streaming from outside your local network.
4. Click `Save`.

### Step 5: Setting Up Users and Sharing
1. Navigate to the `Users` tab.
2. Click `Add User` and enter the user's email address.
3. Assign the user permissions and access to specific libraries.
4. Click `Send Invitation`.

### Step 6: Customizing Settings
1. Go to the `Settings` tab.
2. Customize settings such as transcoding, library scanning, and notifications.
3. Click `Save`.

### Notes
- Ensure all paths and environment variables are updated in the `plex_media_server.yaml` file.
- Regularly backup your `config` directory to save your settings.

### Troubleshooting
- **Common Issues**: List common issues and solutions.
- **Logs**: Check Plex Media Server logs for error messages.
- **Support**: Link to the Plex community and support resources.
