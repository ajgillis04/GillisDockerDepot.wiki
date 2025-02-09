# Tdarr Node Setup Guide

## Introduction
Tdarr Node is a component of the Tdarr application, which is a distributed transcoding system for automating media library management. Tdarr Node handles the actual transcoding tasks distributed by Tdarr Server.

## Prerequisites
- Docker installed
- Tdarr Node container running in your Docker stack
- Tdarr Server configured and running on another host

## Configuration Steps

### Step 1: Set the Tdarr server IP
1. Verify TDARR_SERVERIP=yourtdarrserverip is set in the .env example TDARR_SERVERIP=192.168.1.10
2. If changes were made please restart docker compose -p mediaserver -f docker-compose-server<NUM>.yaml up --detach tdarr_node.${HOSTNAME}

### Step 2: check logs for errors
1. Client logs: 
```bash
docker logs tdarr_node.${HOSTNAME}  
2. Server Logs:  
```bash
docker logs tdarr.${HOSTNAME}


### Step 4: Monitoring Node Status
1. Navigate to the `Dashboard` tab.
2. Monitor the status of your node, including active transcodes and resource usage.

### Step 5: Customizing Transcode Settings
1. Navigate to the `Transcode` tab.
2. Customize transcode settings according to your preferences (e.g., video and audio codecs, bitrate).
3. Click `Save`.

### Step 6: Reviewing Logs
1. Go to the `Logs` tab.
2. Review logs for any errors or issues during transcoding.

### Notes
- Ensure all paths and environment variables are updated in the `tdarr_node.yaml` file.
- Regularly backup your `config` directory to save your settings.

### Troubleshooting
- **Common Issues**: List common issues and solutions.
- **Logs**: Check Tdarr Node logs for error messages.
- **Support**: Link to the Tdarr community and support resources.
