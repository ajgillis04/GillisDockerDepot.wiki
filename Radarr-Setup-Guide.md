# Radarr Setup Guide

## Introduction
Radarr is a movie collection manager for Usenet and BitTorrent users. It can monitor multiple RSS feeds for new movies and will automatically grab, sort, and rename them.

## Prerequisites
- Docker installed
- Radarr container running in your Docker stack

# Reset Permissions Reminder
When rebuilding your NAS, ensure permissions for media directories are reset to match the account specified in your `PUID` and `PGID` environment variables. This ensures proper access for all services.

Use the following commands (replace `/path/to/your/media` with your media directory path):
```
sudo chown -R <PUID>:<PGID> /path/to/your/Media
sudo chmod -R 770 /path/to/your/Media
sudo chown -R <PUID>:<PGID> /path/to/your/Downloads
sudo chmod -R 770 /path/to/your/Downloads
```

## Configuration Steps

### Step 1: Accessing the Radarr UI
1. Open your browser and navigate to `http://<your-ip-address>:7878`.
2. Log in with your Radarr credentials.

### Step 2: Initial Setup Wizard
1. Follow the initial setup wizard to configure basic settings.
2. Choose your preferred language for the Radarr interface.

### Step 3: Adding Movie Libraries
1. Navigate to the `Settings` tab.
2. Go to the `Media Management` section.
3. Click `Add Root Folder` and select the directory where your movie files are stored.
4. Click `Save`.

### Step 4: Adding Indexers
1. Go to the `Settings` tab.
2. Navigate to the `Indexers` section.
3. Click `Add Indexer` and select your preferred indexers.
4. Enter the necessary API keys or login credentials for each indexer.
5. Click `Save`.

### Step 5: Configuring Download Clients
1. Navigate to the `Settings` tab.
2. Go to the `Download Clients` section.
3. Click `Add Client` and select your preferred download client (e.g., SABnzbd, Transmission).
4. Enter the necessary connection details (hostname, port, API key).
5. Click `Save`.

### Step 6: Adding Movies
1. Navigate to the `Movies` tab.
2. Click `Add Movie`.
3. Search for and select the movies you want Radarr to monitor.
4. Configure the monitoring options (e.g., quality, folders).
5. Click `Save`.

### Notes
- Ensure all paths and environment variables are updated in the `radarr.yaml` file.
- Regularly backup your `config` directory to save your settings.

### Troubleshooting
- **Common Issues**: List common issues and solutions.
- **Logs**: Check Radarr logs for error messages.
- **Support**: Link to the Radarr community and support resources.
