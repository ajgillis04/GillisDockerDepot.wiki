# Lidarr Setup Guide

## Introduction
Lidarr is a music collection manager for Usenet and BitTorrent users. It can monitor multiple RSS feeds for new tracks and will automatically grab, sort, and rename them.

## Recommended Pre-Setup
Before setting up Lidarr, consider deploying the following containers first to simplify integration and avoid jumping between configuration steps:

- **[Sabnzbd](Sonarr-Setup-Guide)** (for Usenet downloading)  
- **[Prowlarr](Prowlarr-Setup-Guide)** (for indexer / torrent searching)  
- **[Transmission-openvpn](Transmission‐OpenVPN-Setup-Guide)** (for Torrent downloading)  
- **[Bazarr](Bazarr-Setup-Guide)** (if handling subtitles)  

These services work closely with Sonarr, and having them set up beforehand streamlines the process.

💡 **Highly Recommended: Use a VPN**  
When downloading torrents, your IP address is exposed to the public, making you vulnerable to tracking, data collection, and potential legal issues. Using a VPN ensures your internet traffic is **encrypted and anonymized**, protecting your identity and preventing unwanted scrutiny. Setting up **Transmission-OpenVPN** provides an extra layer of security, keeping your torrenting activities private and secure.


## Prerequisites
- Docker installed
- Lidarr container running in your Docker stack

## Configuration Steps

### Step 1: Accessing the Lidarr UI
1. Open your browser and navigate to `http://<your-ip-address>:8686`.
2. Log in with your Lidarr credentials.

### Step 2: Initial Setup Wizard
1. Follow the initial setup wizard to configure basic settings.
2. Choose your preferred language for the Lidarr interface.

### Step 3: Adding Music Libraries
1. Navigate to the `Settings` tab.
2. Go to the `Media Management` section.
3. Click `Add Root Folder` and select the directory where your music files are stored.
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

### Step 6: Adding Artists
1. Navigate to the `Artist` tab.
2. Click `Add Artist`.
3. Search for and select the artists you want Lidarr to monitor.
4. Configure the monitoring options (e.g., album releases, track releases).
5. Click `Save`.

### Notes
- Ensure all paths and environment variables are updated in the `lidarr.yaml` file.
- Regularly backup your `config` directory to save your settings.

### Troubleshooting
- **Common Issues**: List common issues and solutions.
- **Logs**: Check Lidarr logs for error messages.
- **Support**: Link to the Lidarr community and support resources.
