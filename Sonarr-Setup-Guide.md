# Sonarr Setup Guide

## Introduction
Sonarr is a TV collection manager for Usenet and BitTorrent users. It can monitor multiple RSS feeds for new movies and will automatically grab, sort, and rename them.

## Recommended Pre-Setup
Before setting up Sonarr, consider deploying the following containers first to simplify integration and avoid jumping between configuration steps:

- **[Sabnzbd](Sonarr-Setup-Guide)** (for Usenet downloading)  
- **[Profilarr](Profilarr-Setup-Guide)** (For Sonarr / Radarr to customize media profiles)
- **[Prowlarr](Prowlarr-Setup-Guide)** (for indexer / torrent searching)  
- **[Transmission-openvpn](Transmission‐OpenVPN-Setup-Guide)** (for Torrent downloading)  
- **[Bazarr](Bazarr-Setup-Guide)** (if handling subtitles)  
- **[Plex](Plex-Setup-Guide)**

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

### Step 4: Media Management
1. Go to `Media Management`, Make sure `Show Advanced` is turned on
2. Enable `Rename Episodes`
3. Change Anime Episode Format to `{Series Title} - S{season:00}E{episode:00} - {absolute:000} - {Episode Title} ({Quality Full}) {MediaInfo AudioLanguages}`

![Sonarr mediamgmt](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_mediamgmt.png)

4. Enable `Import Extra Files`, and leave `srt` in the Import Extra Files

![Sonarr mediamgmt1](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_mediamgmt1.png)

5. Leave the other settings to defaults

### Step 5: Profiles
1. You can leave all these to defaults. I used to set `Max` to 75% to force smaller file sizes but have since moved to using Profilarr with quality profiles which seems to be doing a good balance of file size vs quality. 
2. Optional, I do still set the Preferred to around 50%

![Sonarr qaulity](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_quality.png)

### Step 6: Custom Formats
1. I leave these mostly at defaults. For anime that should switch to the English dub when it comes out, see [Step 12](#step-12-anime-in-english-subbed-now-dub-later).

### Step 7: Indexers
1. Go to the `Settings` tab.  
2. Navigate to the `Indexers` section. There are two types: **Torrents** and **Usenet**.  
> **⚠️ Hint:** If you followed the recommended Pre-Setup steps, the Indexers for Torrents will already be populated. You can add Usenet indexers here if desired.  
3. Click `Add Indexer` and select your preferred indexers.  
4. Enter the necessary API keys or login credentials for each indexer.  

   **Torrent Indexer Settings:**  
   - **Name:** Enter any friendly name—it doesn’t affect functionality.  
   - **Enable RSS:** Checked – This allows the indexer to fetch new releases automatically.  
   - **Enable Automatic Search:** Checked – Ensures the indexer can automatically search for missing content.  
   - **Enable Interactive Search:** Checked – Allows manual searches through the interface when needed.  
   - **URL:** <Indexer URL> – Use the public URL of the indexer.  
   - **API Key:** `<KEY>` – If an API is required enter the API Key provided by the indexer. This is essential for authentication.  
   - **Categories:** `SD HD` – Specify the categories to filter the content you want (e.g., SD, HD).  
   **Usenet:**
   - **Name:** Enter any friendly name—this won’t impact functionality.  
   - **Enable RSS:** Checked – Allows the indexer to fetch new releases automatically without requiring manual searches.  
   - **Enable Automatic Search:** Checked – Ensures missing content is searched for and added automatically.  
   - **Enable Interactive Search:** Checked – Provides a manual search option within the interface when needed.  
   - **URL:** `<Usenet URL>` – Use the public URL provided by your chosen Usenet indexer.  
   - **API Key:** `<KEY>` – Some Usenet indexers require an API Key for authentication—enter it here if applicable.  
   - **Categories:** `SD HD` – Define which categories the indexer should retrieve, such as **Standard Definition (SD) or High Definition (HD)**.  

   **Optional Settings for Anime Content**  
   If you’re including anime-specific content in your searches:  
   - **Anime Categories:** `Anime` – Filters results specifically for anime-related content.  
   - **Anime Standard Format Search:** Checked – Ensures compatibility with common anime naming conventions, improving search accuracy.  

💡 **Tip:** Unlike torrents, **Usenet downloads are encrypted**, meaning they’re inherently safer. However, using **SSL connections** and ensuring your provider doesn’t log searches enhances privacy and security.

5. Select `Test` and if it is successful `Save` repeat as many times as needed. It is a good idea to add multiple torrent sites.

![Sonarr Indexers Manual](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_indexersadd.png)

Torrents
![Sonarr Indexers Torrent](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_indexersmanual.png)

Usenet
![Sonarr Indexers newznab](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_indexersnewznab.png)
![Sonarr Indexers newznab1](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_indexersnewznab1.png) 

### Step 8: Download Clients
Setting up a download client allows Prowlarr to automatically send requests to the appropriate service for handling downloads.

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
![Sonarr Clientstransmission1](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_clientstransmission1.png)

Usenet

### Step 9: Import Lists
1. Click the `+` icon to add Plex Watchlist. This allows Sonarr to import your Plex Watchlist, automatically adding and downloading the TV / Movies from your list.
2. Enable `Search for Missing Episodes`
3. Select `Authenticate with Plex.tv`
4. `Test`
5. If Test successful choose `Save`
6. You can add other type of Import lists as well like Trakt, or IMDB

![Sonarr ImportLists](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_imporetlists.png)
![Sonarr ImportLists1](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_imporetlists1.png)

### Step 10: Connections
1. Navigate to the `Connections` tab.
2. Click `+`.
3. Choose `Plex Media Server`. We are setting this up to notify plex when videos are downloaded
4. Disable `On Import Copmlete`, and `On Series Add`
5. Enter the Host name, i use the container name (e.g. plex.example)
6. Select `Authenticate with Plex.tv, and `Test`
7 If the test is successful choose `Save`

### Step 11: Metadata (I enable Plex Metadata)
1. Navigate to the `Metadata` tab.
2. Choose Plex and `Enable`
3. `Save`

![Sonarr Connections](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_connections.png)
![Sonarr Connections1](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/sonarr_connections1.png)

### Step 12: Anime in English (Subbed Now, Dub Later)
Many anime shows come out in Japanese first, and the English dub follows weeks later. This setup downloads the subbed episode right away, then **replaces it automatically with the English or dual-audio release** when it appears. People who watch with subtitles can start right away, and everyone else waits for the dub without anyone doing anything by hand.

#### How it works
Sonarr can't see a file's audio tracks before it downloads it, so it decides from the release name and the language the indexer reports. We add a custom format that marks releases with **no sign of English audio**, then give it a big negative score in the Anime profile. Japanese-only releases are still allowed, but any English or dual-audio release scores higher, so Sonarr treats it as an upgrade.

> **⚠️ Hint:** Sonarr's parser reads many dual-audio names (for example `CR WEB-DL DUAL`) as Japanese only. That is why the custom format checks the **release title** as well as the language. A language check on its own will reject real dubs.

#### 12.1 Create the "No English Audio" custom format
1. Go to `Settings` → `Custom Formats` and click `+`.
2. **Name:** `No English Audio`
3. Add a condition of type **Language**:
   - **Name:** `English`
   - **Language:** `English`
   - **Negate:** ✅ Checked
   - **Required:** ✅ Checked
4. Add a condition of type **Release Title**:
   - **Name:** `No English/Dual tag in title`
   - **Negate:** ✅ Checked
   - **Required:** ✅ Checked
   - **Regular Expression:**
     ```
     \b(dual([ ._-]?audio)?|multi([ ._-]?audio)?(?!ple|[ ._-]?sub)|eng(lish)?([ ._-]?dub(bed)?)?|dub(bed)?|(JA|ZH)\+EN|EN\+(JA|ZH))\b
     ```
5. `Save`.

The format matches only when **both** conditions are true: the release has no English language and its title has no DUAL, Dual Audio, MULTi, Multi-Audio, ENG, English, Dub or JA+EN tag. Tags like `Multi-Sub` or `Multiple Subtitle` mean subtitles only, so they still count as "no English".

#### 12.2 Score it in the Anime profile
1. Go to `Settings` → `Profiles` and open your **Anime** quality profile.
2. Make sure **Upgrades Allowed** is checked.
3. Set these custom format scores:

| Custom Format | Score | Why |
|---|---|---|
| `No English Audio` | `-5000` | Japanese-only releases always lose to an English one |
| `Dubs Only` (if you have it) | `0` | Don't block English-only dub releases |
| `Anime Raws`, `Anime LQ Groups`, `AV1` | `-10000` | Still rejected outright |

4. Set **Minimum Custom Format Score** to `-6000`. Japanese releases (about -4600 to -5000) are still accepted, while anything scored -10000 stays rejected.
5. Leave **Upgrade Until Custom Format Score** where it is. A Japanese file never reaches it, so Sonarr keeps looking for the dub.
6. `Save`.

> **⚠️ Hint:** Want a show to wait for the dub and never download the Japanese version? Copy the profile, set `No English Audio` to `-999999` in the copy, and assign that profile to the show.

#### 12.3 Make sure anime is set up as anime
Anime series should have **Series Type** `Anime`. Sonarr then uses absolute episode numbers to search and to name files (see the Anime Episode Format in Step 4).

- **Requests through Seerr:** in Seerr, go to `Settings` → `Services` → your Sonarr server and set the **Anime Series Type**, **Anime Quality Profile** (`Anime`) and **Anime Root Folder**. Seerr spots anime from TMDB's `anime` keyword and applies these settings by itself, so nobody has to remember. See the [Seerr Setup Guide](Seerr-Setup-Guide).
- **Shows added directly in Sonarr, or too new for TMDB to have tagged:** fix them by hand. Edit the series, set **Series Type** to `Anime`, **Quality Profile** to `Anime`, and move it to your anime root folder (Sonarr asks whether to move the files; say yes). A good test for "is this anime" is the `Anime` genre on the series page or TMDB's `anime` keyword. Live-action Japanese shows don't have either.

#### 12.4 Upgrading the episodes you already have
New dubs are picked up through RSS as they're released. For older Japanese-only episodes:
1. Go to `Wanted` → `Cutoff Unmet`, filter to the show, and search the episodes you want.
2. Or open the show and search one season at a time.

> **⚠️ Hint: Sonarr runs only 3 tasks at once.** If you queue many large searches together, they fill all 3 slots, and the jobs that import finished downloads and check RSS wait behind them. Downloads then sit in SABnzbd or Transmission without being imported. Search **one show at a time**, and wait for it to finish before starting the next. Avoid a whole-series search on long shows (One Piece, Bleach) because it also grabs every **missing** monitored episode.

#### 12.5 Checking it works
- `Interactive Search` on an episode shows each release's custom format score. Japanese-only releases should show `No English Audio` and a score around -5000; dual-audio releases should score 0 or higher.
- After import, the file name ends with the audio languages (from `{MediaInfo AudioLanguages}` in Step 4), for example `[JA+EN]`.

### Notes
- Ensure all paths and environment variables are updated in the `.env` file.
- Regularly backup your `config` directory to save your settings.

### Troubleshooting
- **Common Issues**: List common issues and solutions.
- **Logs**: Check Sonarr logs for error messages.
- **Downloads finished but not imported**: too many searches are probably running at once. Sonarr runs only 3 tasks at a time, so see the hint in [Step 12.4](#124-upgrading-the-episodes-you-already-have).
- **Support**: Link to the Sonarr community and support resources.
