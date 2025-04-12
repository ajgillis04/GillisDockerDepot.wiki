# Radarr Setup Guide

## Introduction
Radarr is a movie collection manager for Usenet and BitTorrent users. It can monitor multiple RSS feeds for new movies and will automatically grab, sort, and rename them.

## Recommended Pre-Setup
Before setting up Radarr, consider deploying the following containers first to simplify integration and avoid jumping between configuration steps:

- **[Sabnzbd](Sonarr-Setup-Guide)** (for Usenet downloading)  
- **[Prowlarr](Prowlarr-Setup-Guide)** (for indexer / torrent searching)  
- **[Transmission-openvpn](Transmission‐OpenVPN-Setup-Guide)** (for Torrent downloading)  
- **[Bazarr](Bazarr-Setup-Guide)** (if handling subtitles)  

These services work closely with Sonarr, and having them set up beforehand streamlines the process.

💡 **Highly Recommended: Use a VPN**  
When downloading torrents, your IP address is exposed to the public, making you vulnerable to tracking, data collection, and potential legal issues. Using a VPN ensures your internet traffic is **encrypted and anonymized**, protecting your identity and preventing unwanted scrutiny. Setting up **Transmission-OpenVPN** provides an extra layer of security, keeping your torrenting activities private and secure.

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
2. Upon first logon you will be asked to setup Authentication
> **⚠️ Hint: You can disable Authentication, I would only recommend if you are using some other authentication method. 
              edit config.xml and replace `<AuthenticationMethod>Basic</AuthenticationMethod>` with `<AuthenticationMethod>External</AuthenticationMethod>`
   - Set Authentication Method `Basic`
   - Username `<Choose a username>`
   - Password `<Choose a password>`
   - Save

![Radarr Auth Setup](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_setupauth.png)

### Step 2: Root folders
1. Select `Settings`
2. Go to the `Media Management` section.
3. Click `Add Root Folder` and select the directory where your movie files are stored.
4. Click `Save`.

![Radarr Root Folder](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_rootrfolder.png)

### Step 3: Import Movies
1. Select `Library Import` from the left menu
2. Click on highlighted text under `Path`

![Radarr Import1](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_import1.png)

3. Choose `Import x Movies`

![Radarr Import2](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_import2.png)

4. It will take a few minutes to import. If a movies fails to match you will be returned to the import screen. Match the movie manually.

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
