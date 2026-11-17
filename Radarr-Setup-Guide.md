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

### Step 4: Profiles, Quality, and Custom Formats
> **⚠️ Hint: If you have Profilarr setup these should all be pre-populated
1. Go to the `Profiles` tab and ensure profiles were imported like `1080p Balanced`, you can leave them set to defaults as you have created these from Profilarr
2. Move to the `Quality` tab and you can leave all these to defaults. I used to set Max to 75% to force smaller file sizes but have since moved to using Profilarr with quality profiles which seems to be doing a good balance of file size vs quality.
   - Optional, I do still set the Preferred to around 50%
4. `Custom Formats` should have a lot of configurations from Profilarr

Profiles  
![Radarr Profiles](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_profiles.png)

Quality  
![Radarr Quality](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_quality.png)

Custom Formats  
![Radarr Custom Formats](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_customformats.png)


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

![Radarr Indexers Manual](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_indexers.png)

**Torrent:**  
![Radarr Indexers Torrent](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_indexers.png)

**Usenet:**  
![Radarr Indexers newznab](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_indexers1.png)

### Step 6: Configuring Download Clients
Setting up a download client allows Prowlarr, or Sabnzbd to automatically send requests to the appropriate service for handling downloads.

1. Navigate to the `Settings` tab.
2. Go to the `Download Clients` section.
3. Click `+` and select your preferred download client (e.g., **SABnzbd**, **Transmission**, **qBittorrent**, **NZBGet**).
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

![Radarr Clients](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_clients.png)

**Torrents:**  
![Radarr Clientstransmission](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_clientstransmission.png)
![Radarr Clientstransmission1](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_clientstransmission.png)

**Usenet:**  
![Radarr ClientsSab](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_sabnzbdclients.png)
![Radarr ClientsSab](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_sabnzbdclients1.png)

### Step 7: Adding Import Lists
- Users to automatically add movies from external sources like IMDb, Trakt, or TMDb to their Radarr library, ensuring their collection stays updated with desired films
1. Navigate to the `Import Lists` tab.
2. Click `Add +`.
3. Find `Plex List` and choose `Plex Watchlist`
4. Check `Enable`, Quality Profile to `1080p Balanced`, `Start Oauth`, than `Test`, and if everyting works `Save`
5. I also like to add some other lists for auto adding moves (e.g. SteveLu, and Trakit Lists: Top Week Watched Trakt List BoxOffice
   - StevenLu: leave defaults
   - Top Week Watched: 
                       Enabled
                       Username: `linaspurinis`
                       List Name: `top-watched-movies-of-the-week`
   - BoxOffice:
                       Enabled
                       List Type: `Top Box Office Movies`
                       Rating: `60-100`
                       

![Radarr ImportLists](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_importlists.png)
![Radarr ImportLists1](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_importlists1.png)
![Radarr ImportLists2](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_importlists2.png)
![Radarr ImportLists3](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_importlists3.png)
![Radarr ImportLists4](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_importlists4.png)

### Step 8: Connect
1. Navigate to the `Connect` tab.
2. Click `+`.
3. Search for `Plex Media Server` and select it
4. Disable, `On Movie Delete, On Movies File Delete, On Movie File Delete for Upgrade`
5. Fill in the `Host` field with your container name (e.g. Plex.example)
6. Click `Save`.
7. Optional, you can also add a discord server to track usuage

![Radarr Importconnect](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_connect.png)
![Radarr Importconnect1](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_connect1.png)
![Radarr Importconnect2](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/radarr_connect2.png)

### Step 9: Adding Movies
1. Navigate to the `Movies` tab.
2. Click `Add New`, there is also the `Discover` which is handy.
3. Search for and select the movies you want Radarr to monitor.
4. Configure the monitoring options (e.g., quality, folders).
5. Click `Save`.

### Adopting Existing Movie Folders
Movies copied into your root folders by hand (or from before Radarr) aren't tracked: Radarr won't upgrade them, and tools like Maintainerr and Bazarr can't see them. **Movies → Library Import** lists these "unmapped" folders for one root folder at a time. For hundreds of folders, the API is faster:
1. `GET /api/v3/rootfolder` lists each root folder's `unmappedFolders`.
2. For each folder, `GET /api/v3/movie/lookup?term=<title year>` and accept only an **exact title** match with the year within one year. Folder names are often a year off, but loose title matching pairs folders with the wrong movie (for example "Joe" with "G.I. Joe").
3. Skip folders with no video file in them; adding one would make Radarr download the movie again.
4. `POST /api/v3/movie` with the folder as `path`, `addOptions.searchForMovie: false`, and your quality profile. Radarr scans the folder and finds the file.

Check for **duplicates** first: the same movie in two folders (for example `Ben Hur (2016)` and `Ben-Hur (2016)`). Keep the better copy by resolution first (1080p over 720p), then by size.

### Import List Exclusions
**Settings → Import Lists → List Exclusions** stops import lists from adding a movie again. If a genre keeps coming in (for example horror from a popular-movies list), filter it in the list's own settings (TMDb lists have **Exclude genres**) rather than piling up exclusions, which can also block later requests made through Seerr.

### Notes
- Ensure all paths and environment variables are updated in the `.env` file.
- Regularly backup your `config` directory to save your settings.

### Troubleshooting
- **Common Issues**: List common issues and solutions.
- **Logs**: Check Radarr logs for error messages.
- **Support**: Link to the Radarr community and support resources.
