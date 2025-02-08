# Tdarr Node Setup Guide

## Introduction
Tdarr Node is a component of the Tdarr application, which is a distributed transcoding system for automating media library management. Tdarr Node handles the actual transcoding tasks distributed by Tdarr Server.

## Prerequisites
- Docker installed
- Tdarr Node container running in your Docker stack
- Tdarr Server configured and running

## Configuration Steps

### Step 1: Accessing the Tdarr Node UI
1. Open your browser and navigate to `http://<your-ip-address>:8266`.
2. Log in with your Tdarr Node credentials if prompted.

### Step 2: Connecting to Tdarr Server
1. Navigate to the `Settings` tab.
2. Enter the IP address and port of your Tdarr Server.
3. Click `Connect`.

### Step 3: Configuring Node Settings
1. Go to the `Settings` tab.
2. Configure settings such as CPU/GPU usage, transcode directory, and worker limits.
3. Click `Save`.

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
