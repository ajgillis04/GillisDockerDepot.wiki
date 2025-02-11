# Lidify Setup Guide

## Introduction
Lidify is a self-hosted music management and recommendation application that helps you organize your music library and discover new artists based on your listening habits.

## Prerequisites
- Docker installed
- Lidify Docker container\
- Spotify and or last.fm account

## Configuration Steps

### Step 1: Accessing the Lidify UI
1. Open your browser and navigate to `http://<your-ip-address>:5000`.
2. Log in with your Lidify credentials.

### Step 2: Obtaining Spotify Credentials
1. Go to the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard/applications) and log in with your Spotify account.
2. Create a new app and fill in the required details.
3. Copy the **Client ID** and **Client Secret** from the app overview page.

![Spotify Creds](https://gillisonline.com/wiki/GillisDockerDepot/spotify_creds.png)
![Copy Creds](https://gillisonline.com/wiki/GillisDockerDepot/spotify_copy_creds.png)


### Step 3: Configuring Lidify
1. Update your Docker Compose file to include the necessary environment variables for Lidify:
   ```yaml
   services:
     lidify:
       image: thewicklowwolf/lidify:latest
       container_name: lidify
       volumes:
         - /path/to/config:/lidify/config
         - /etc/localtime:/etc/localtime:ro
       ports:
         - 5000:5000
       restart: unless-stopped
       environment:
         - lidarr_address=http://your-lidarr-address