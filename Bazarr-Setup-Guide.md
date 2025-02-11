# Bazarr Setup Guide

## Introduction
Bazarr is a companion application to Sonarr and Radarr. It manages and downloads subtitles for movies and TV shows.

## Prerequisites
- Docker installed
- Bazarr container running in your Docker stack

## Configuration Steps

### Step 1: Accessing the Bazarr UI
1. Open your browser and navigate to `http://<your-ip-address>:6767`.
2. Log in with your Bazarr credentials.
   - **Default Username**: `admin`
   - **Default Password**: `admin` (or the password you set during initial setup)

### Step 2: Initial Setup Wizard
1. Follow the initial setup wizard to configure basic settings.
2. Choose your preferred language for the Bazarr interface.
3. Find the Languages Profile section and select Add New Profile
4. Get the API Key and copy it into your .env file

![Screenshot Description](https://gillisonline.com/wiki/GillisDockerDepot/bazarr_api_token.png)

```plaintext
.env
BAZARR_API_KEY=TheKeyYouJustCopied
```
### Step 3: Set Languages
1. Choose languages from the left side menu
2. Set the language filter to English
4. Under Default Language Profiles For Newly Added Shows section set both profiles to English

### Step 3: Adding Indexers
1. Go to the `Indexers` tab.
2. Click `Add Indexer`.
3. Select the indexers you want to use (e.g., OpenSubtitles).
4. Enter your credentials or API keys for each indexer.
5. Click `Save`.

### Step 4: Configuring Languages
1. Navigate to the `Languages` tab.
2. Select the languages you want Bazarr to search for.
3. Click `Save`.

### Step 5: Integrating with Sonarr and Radarr
1. Go to the `Connections` tab.
2. Click `Add Connection`.
3. Select either `Sonarr` or `Radarr`.
4. Enter the connection details, including the IP address, port, and API key.
5. Click `Save`.

### Step 6: Customizing Search Settings
1. Navigate to the `Search` tab.
2. Customize the search settings according to your preferences (e.g., search frequency, download options).
3. Click `Save`.

### Notes
- Ensure all paths and environment variables are updated in the `bazarr.yaml` file.
- Regularly backup your `config` directory to save your settings.

### Backup and Restore Procedures

**Regular Backups:**
- I perform weekly backups of my `config.yaml` and `bazarr.db` files. This ensures that I can easily recover from any disasters or transition smoothly to a new server.

**Restoration Process:**
1. **Start a New Container**:
   - Create and start a new Bazarr container.
   - Once started, stop the container to prepare for the restoration of configuration files.

2. **Copy Configuration Files**:
   - Use the following command to copy the configuration files from the old container to the new container folder:
     ```sh
     sudo cp /share/PathToOldContainer/bazarr/config/config.yaml /share/PathtoNewFolder/GillisDockerDepot/appdata/bazarr/config/config.yaml
     sudo cp /share/PathToOldContainer/bazarr/config/bazarr.db /share/PathtoNewFolder/GillisDockerDepot/appdata/bazarr/config/bazarr.db
     ```
### Troubleshooting
- **Common Issues**: List common issues and solutions.
- **Logs**: Check Bazarr logs for error messages.
- **Support**: Link to the Bazarr community and support resources.
