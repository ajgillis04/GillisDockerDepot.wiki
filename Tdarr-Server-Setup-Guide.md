# Tdarr Setup Guide

## Introduction
Tdarr is a powerful, distributed transcoding system that allows you to automate the process of transcoding media files. This guide will walk you through the configuration of Tdarr after the initial container is up and running. With download speeds being so fast, I do not use Tdarr to convert videos to a higher compression format like x265. Instead, I use it for reordering the audio and checking for problems in the videos.

Personally, I convert the audio to EAC3 Dolby Digital+, which supports 7.1 surround sound and offers excellent compatibility with Plex. I clean the audio tracks by defining their languages, normalize sound to ensure consistent audio levels across all videos, remove subtitles and metadata, strip foreign images, and reorder the streams into a Plex-compatible format for seamless playback.

## Prerequisites
- Docker installed
- Tdarr container running

## Accessing the Tdarr Relay
1. Open your web browser.
2. Navigate to the Tdarr website (e.g., `http://<your-ip-address>:8265`).

## Settings

## Tdarr Relay
You should see your node under the Tdarr Relay section. Please note that I separate my nodes from the server by using two different YAML files. This setup allows for easier management and scalability. However, you can combine them into a single container if you prefer. If you have any nodes running, they will also show up here.

![Tdarr Relay](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/tdarr_relay.png)

## Classic Plugins
1. Add the following plugins by searching for them in the "Search for plugins" property box. Select the search button:
   - `Tdarr_Plugin_lmg1_Reorder_Streams`
   - `Tdarr_Plugin_b39x_the1poet_surround_sound_to_ac3`
   - `Tdarr_Plugin_x7ab_Remove_Subs`
2. You should now see the searched plugin beneath the property box. Click "Copy to local".
3. Select "Local" across the top of the Classic Plugins blade to ensure the above plugins were downloaded.

![Classic Plugins](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/classic_plugins.png)


## Libraries
Add all media you wish for Tdarr to monitor and convert. Along the top, select "Libraries", and then "Library +".

1. **Source:**
   - Enter the library name (example: TV)
   - Set the source path (example: `/media/Videos/TV`)
   - Enable: Folder Watch, Process Library, Transcodes, Health Checks, Scan on Start

![Libraries](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/libraries.png)

2. **Transcode Cache:** `/transcode` (this will be set to RAM with `/dev/shm`)

![Transcode Cache](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/transcodecache.png)

3. **Transcode Options:**
   Add Plugin ID as shown above and hit enter. Please do this in order as this is the order they are processed in:
   - `Tdarr_Plugin_lmg1_Reorder_Streams` - This plugin will move the video stream to the front so Tdarr will recognize the codec correctly.
   - `Tdarr_Plugin_b39x_the1poet_surround_sound_to_ac3` - If the file has surround sound tracks not in AC3, they will be converted to AC3.
   - `Tdarr_Plugin_x7ab_Remove_Subs` - This plugin removes subtitles if detected. The output container is the same as the original.

   Ensure each plugin is selected in the Plugin Stack and set the Inputs:

   Inputs:
   - `Tdarr_Plugin_lmg1_Reorder_Streams`: none
   - `Tdarr_Plugin_b39x_the1poet_surround_sound_to_ac3`: `overwriteTracks, true`
   - `Tdarr_Plugin_x7ab_Remove_Subs`: `clean_audio, false` `Clean_subtitles, true`

![Transcode Options1](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/classic_plugins1.png)
![Transcode Options2](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/classic_plugins2.png)

4. **Notifications: (Optional)**
  I like to add discord as a notification method to alert me if a node goes offline or unhealthy files. 
  Discord:
  - Open your discord server channel and go to edit channel.
  - click integrations, webhooks, new webhook
  - name the new webhook and Copy Webhook URL

![Discord Settings](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/discord_settings.png)
![Discord Webhooks](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/discord_webhooks.png)

  Tdarr:
  - Navigate to the Tdarr website (e.g., `http://<your-ip-address>:8265`).
  - go to tools and paste the Webhook URL into the discord text box. Try the test to check connection.
  - Turn on the notifications you would like to see

![Tdarr Notifications](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/tdarr_tools_discord.png)
