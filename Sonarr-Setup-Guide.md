# Sonarr Setup Guide

## Introduction
Sonarr is a TV collection manager for Usenet and BitTorrent users. It can monitor multiple RSS feeds for new movies and will automatically grab, sort, and rename them.

## Introduction
Sonarr is a TV collection manager for Usenet and BitTorrent users. It can monitor multiple RSS feeds for new TV shows and will automatically grab, sort, and rename them.

## Recommended Pre-Setup
Before setting up Sonarr, consider deploying the following containers first to simplify integration and avoid jumping between configuration steps:

- **[Sabnzbd](Sonarr-Setup-Guide)** (for Usenet downloading)  
- **[Prowlarr](Prowlarr-Setup-Guide)** (for indexer / torrent searching)  
- **[Transmission-openvpn](Transmission‐OpenVPN-Setup-Guide)** (for Torrent downloading)  
- **[Bazarr](Bazarr-Setup-Guide)** (if handling subtitles)  

These services work closely with Sonarr, and having them set up beforehand streamlines the process.

💡 **Highly Recommended: Use a VPN**  
When downloading torrents, your IP address is exposed to the public, making you vulnerable to tracking, data collection, and potential legal issues. Using a VPN ensures your internet traffic is **encrypted and anonymized**, protecting your identity and preventing unwanted scrutiny. Setting up **Transmission-OpenVPN** provides an extra layer of security, keeping your torrenting activities private and secure.

## Prerequisites
- Docker installed
- Sonarr container running in your Docker stack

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

### Step 1: Accessing the Sonarr UI
1. Open your browser and navigate to `http://<your-ip-address>:8989`.
2. Upon first logon you will be asked to setup Authentication
> **⚠️ Hint: You can disable Authentication, I would only recommend if you are using some other authentication method. 
              edit config.xml and replace `<AuthenticationMethod>Basic</AuthenticationMethod>` with `<AuthenticationMethod>External</AuthenticationMethod>`

   - Set Authentication Method `Basic`
   - Username `<Choose a username>`
   - Password `<Choose a password>`
   - Save

![Sonarr Auth Setup](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_setupauth.png)

### Step 2: Root folders
1. Sonarr will open to the Series page and you need to select `Import Existing Series` click on it
2. Select Start Import
3. Click `Add Root Folder` and select the directory where your movie files are stored.
4. Click `Save`.

![Sonarr Root Folder](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_rootrfolder.png)
![Sonarr import1](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_import1.png)

### Step 3: Import TV Series
1. You will be redirected to the Series Import page and the Series you have locally will begin to match to Series from TVDB
2. Once all the series are matched you can change the Monitor status, Qualify Profile, etc from the drop down menus
3. Select `Import x Series`

![Sonarr import2](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_import2.png)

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
3. Search for and select the movies you want Sonarr to monitor.
4. Configure the monitoring options (e.g., quality, folders).
5. Click `Save`.

### Notes
- Ensure all paths and environment variables are updated in the `Sonarr.yaml` file.
- Regularly backup your `config` directory to save your settings.

### Troubleshooting
- **Common Issues**: List common issues and solutions.
- **Logs**: Check Sonarr logs for error messages.
- **Support**: Link to the Sonarr community and support resources.
