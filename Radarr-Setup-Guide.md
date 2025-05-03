# Radarr Setup Guide

## Introduction
Radarr is a movie collection manager for Usenet and BitTorrent users. It can monitor multiple RSS feeds for new movies and will automatically grab, sort, and rename them.

## Recommended Pre-Setup
Before setting up Radarr, consider deploying the following containers first to simplify integration and avoid jumping between configuration steps:

- **[Sabnzbd](Sonarr-Setup-Guide)** (for Usenet downloading) 
- **[Profilarr](Profilarr-Setup-Guide)** (For Sonarr / Radarr to customize media profiles)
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

### Step 2: Root folders and Set
1. Select `Settings`
2. Go to the `Media Management` section.
3. Click `Add Root Folder` and select the directory where your movie files are stored.
4. Enable `Rename Movies`
5. Select `Replace Illegal Characters` and choose `Delete` (e.g. File name goes from Mission: Impossible - Ghost Protocol to Mission Impossible - Ghost Protocol)
6. Enable `Import Extra Files`
7. Save

![Radarr Root Folder](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_rootrfolder.png)
![Radarr Media Managament](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_mediamangament.png)

### Step 4: Import Movies
1. Select `Library Import` from the left menu
2. Click on highlighted text under `Path`

![Radarr Import1](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_import1.png)

3. Choose `Import x Movies`

![Radarr Import2](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_import2.png)

4. It will take a few minutes to import. If a movies fails to match you will be returned to the import screen. Match the movie manually.

### Step 4: Profiles & Quality
1. Go to the `Profiles` tab and ensure Profilarr imported the new quality profiles like `1080p Balanced`, and you can leave them set to defaults as you have created these from Profilarr
2. Move to the `Quality` tab and you can leave all these to defaults. I used to set Max to 75% to force smaller file sizes but have since moved to using Profilarr with quality profiles which seems to be doing a good balance of file size vs quality.
3. Optional, I do still set the Preferred to around 50%

### Step 5: Indexers
> **⚠️ Hint: If you followed the recommended Pre-Setup steps, the Indexers for Torrents will already be populated. You can add Usenet indexers here if desired.
1. Go to the `Settings` tab.
2. Navigate to the `Indexers` section. There are two types: Torrents and Usenet.
3. Click Add Indexer and select your preferred indexers.
4. Enter the necessary API keys or login credentials for each type of indexer.

   **Torrent:**  
   - **Name:** Enter any friendly name—it doesn’t affect functionality.  
   - **Enable RSS:** Checked – This allows the indexer to fetch new releases automatically.  
   - **Enable Automatic Search:** Checked – Ensures the indexer can automatically search for missing content.  
   - **Enable Interactive Search:** Checked – Allows manual searches through the interface when needed.  
   - **URL:** <Indexer URL> – Use the public URL of the indexer.  
   - **API Key:** `<KEY>` – If an API is required enter the API Key provided by the indexer. This is essential for authentication.  
   - **Categories:** `Movies` – Specify the categories to filter the content you want (e.g., SD, HD).  
   
   **Usenet:**
   - **Name:** Enter any friendly name—this won’t impact functionality.  
   - **Enable RSS:** Checked – Allows the indexer to fetch new releases automatically without requiring manual searches.  
   - **Enable Automatic Search:** Checked – Ensures missing content is searched for and added automatically.  
   - **Enable Interactive Search:** Checked – Provides a manual search option within the interface when needed.  
   - **URL:** `<Usenet URL>` – Use the public URL provided by your chosen Usenet indexer.  
   - **API Key:** `<KEY>` – Some Usenet indexers require an API Key for authentication—enter it here if applicable.  
   - **Categories:** `Movies` – Define which categories the indexer should retrieve, such as **Standard Definition (SD) or High Definition (HD)**.  

   **Optional Settings for Anime Content**  
   If you’re including anime-specific content in your searches:  
   - **Anime Categories:** `Anime` – Filters results specifically for anime-related content.  
   - **Anime Standard Format Search:** Checked – Ensures compatibility with common anime naming conventions, improving search accuracy.  

💡 **Tip:** Unlike torrents, **Usenet downloads are encrypted**, meaning they’re inherently safer. However, using **SSL connections** and ensuring your provider doesn’t log searches enhances privacy and security.

5. Select `Test` and if it is successful `Save` repeat as many times as needed. It is a good idea to add multiple torrent sites.

![Sonarr Indexers Manual](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_indexers.png)

Torrents 
![Radarr Indexers Torrent](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_indexers.png)

Usenet 
![Radarr Indexers newznab](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_indexers1.png)

### Step 6: Configuring Download Clients
Setting up a download client allows Prowlarr, or Sabnzbd to automatically send requests to the appropriate service for handling downloads.

1. Navigate to the `Settings` tab.
2. Go to the `Download Clients` section.
3. Click `Add Client` and select your preferred download client (e.g., **SABnzbd**, **Transmission**, **qBittorrent**, **NZBGet**).
4. Enter the necessary connection details:

   #### **Torrent Download Client Settings**
   - **Name:** Enter a friendly name—this can be anything, but it helps with organization.
   - **Enable:** ✅ Checked – Ensures the client is active and receiving requests.
   - **Host:** `<Host Name>` – The address of the client (e.g., `localhost`, `transmission-openvpn.example`, `<Host IP>` `<Container IP>`).
   - **Port:** `<Port Number>` – Default values depend on the client:
     - Transmission: `9091`
     - qBittorrent: `8080`
     - Deluge: `8112`
     - Custom: (Check your client’s settings)
   - **Username:** `<Username>` – If authentication is required, enter your credentials.
   - **Password:** `<Password>` – Use the password for your download client if applicable.
   - **Categories:** `TV`, `Movies`, `Music` – Define categories to filter content and ensure proper sorting.

   #### **Usenet Download Client Settings**
   - **Name:** Enter a friendly name for organizational purposes.
   - **Enable:** ✅ Checked – Ensures the client is actively processing Usenet downloads.
   - **Host:** `<Host Name>` – The address of your Usenet client (e.g., `localhost`, `sabnzbd.example`, `<Host IP>`).
   - **Port:** `<Port Number>` – Default ports:
     - SABnzbd: `8080`
     - NZBGet: `6789`
     - Custom: (Check your client’s settings)
   - **API Key:** `<KEY>` – Copy the API Key from your Usenet client's settings (`Settings > General > API Key`).
   - **Categories:** `Movies`, `TV Shows`, `Music` – Define categories for better organization.

5. Click `Save`.

Torrents
![Sonarr Clients](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_clients.png)
![Sonarr Clientstransmission](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_clientstransmission.png)
![Sonarr Clientstransmission1](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_clientstransmission1.png)

Usenet

### Step 7: Adding Movies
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
