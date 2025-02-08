# Pi-hole Setup Guide

## Introduction
Pi-hole is a network-wide ad blocker that acts as a DNS sinkhole, blocking ads and tracking domains for all devices connected to your network.

## Prerequisites
- Docker installed
- Pi-hole container running in your Docker stack

## Configuration Steps

### Step 1: Accessing the Pi-hole UI
1. Open your browser and navigate to `http://<your-ip-address>:<port>`.
2. Log in with your Pi-hole credentials.

### Step 2: Initial Setup Wizard
1. Follow the initial setup wizard to configure basic settings.
2. Choose your preferred language for the Pi-hole interface.

### Step 3: Configuring DNS Settings
1. Navigate to the `Settings` tab.
2. Go to the `DNS` section.
3. Configure the DNS settings, including upstream DNS servers and custom DNS entries.
4. Click `Save`.

### Step 4: Adding Block Lists
1. Navigate to the `Group Management` tab.
2. Go to the `Adlists` section.
3. Click `Add` to add new block lists.
4. Enter the URL of the block list you want to add.
5. Click `Save`.

### Step 5: Configuring Clients
1. Go to the `Clients` tab.
2. Click `Add Client`.
3. Enter the IP address or hostname of the client device.
4. Configure client-specific settings, such as group assignment and DNS rules.
5. Click `Save`.

### Step 6: Monitoring and Managing Queries
1. Navigate to the `Dashboard` tab.
2. Monitor blocked queries, total queries, and top domains.
3. Use the various tabs to view query logs, client activity, and block lists.

### Notes
- Ensure all paths and environment variables are updated in the `pihole.yaml` file.
- Regularly backup your `config` directory to save your settings and block lists.

### Troubleshooting
- **Common Issues**: List common issues and solutions.
- **Logs**: Check Pi-hole logs for error messages.
- **Support**: Link to the Pi-hole community and support resources.
