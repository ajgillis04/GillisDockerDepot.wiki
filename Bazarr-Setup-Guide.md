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

### Step 2: Initial Setup Wizard
1. Follow the initial setup wizard to configure basic settings.
2. Choose your preferred language for the Bazarr interface.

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

### Troubleshooting
- **Common Issues**: List common issues and solutions.
- **Logs**: Check Bazarr logs for error messages.
- **Support**: Link to the Bazarr community and support resources.

---

When you're ready to move on to the next service, just say "next" and provide the service name! 😊

Would you like to proceed with another service or make any adjustments to this guide?