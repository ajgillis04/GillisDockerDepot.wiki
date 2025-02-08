# Prowlarr Setup Guide

## Introduction
Prowlarr is an indexer manager/proxy that integrates with various applications like Sonarr, Radarr, and others. It allows you to manage indexers for Usenet and BitTorrent trackers in one place.

## Prerequisites
- Docker installed
- Prowlarr container running in your Docker stack

## Configuration Steps

### Step 1: Accessing the Prowlarr UI
1. Open your browser and navigate to `http://<your-ip-address>:9696`.
2. Log in with your Prowlarr credentials.

### Step 2: Initial Setup Wizard
1. Follow the initial setup wizard to configure basic settings.
2. Choose your preferred language for the Prowlarr interface.

### Step 3: Adding Indexers
1. Navigate to the `Indexers` tab.
2. Click `Add Indexer`.
3. Select the indexers you want to add and enter the necessary API keys or login credentials.
4. Click `Save`.

### Step 4: Configuring Applications
1. Go to the `Applications` tab.
2. Click `Add Application`.
3. Enter the details for the applications you want to integrate with Prowlarr (e.g., Sonarr, Radarr).
4. Click `Save`.

### Step 5: Setting Up Notifications
1. Navigate to the `Notifications` tab.
2. Click `Add Notification`.
3. Configure your preferred notification methods (e.g., Discord, Email).
4. Click `Save`.

### Step 6: Customizing Settings
1. Go to the `Settings` tab.
2. Customize settings such as download client settings, log settings, and update intervals.
3. Click `Save`.

### Notes
- Ensure all paths and environment variables are updated in the `prowlarr.yaml` file.
- Regularly backup your `config` directory to save your settings.

### Troubleshooting
- **Common Issues**: List common issues and solutions.
- **Logs**: Check Prowlarr logs for error messages.
- **Support**: Link to the Prowlarr community and support resources.
