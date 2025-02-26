# Pi-hole Setup Guide

## Introduction
Pi-hole is a network-wide ad blocker that acts as a DNS sinkhole, blocking ads and tracking domains for all devices connected to your network.

## Prerequisites
- Docker installed
- Pi-hole container running in your Docker stack

## Configuration Steps

### Step 1: Accessing the Pi-hole UI
1. Open your browser and navigate to `http://<your-piholeip-address>'. This was set in .env.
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

## Setting Up Pi-hole on Raspberry Pi 
> **⚠️ Hint: Redundancy is good practice. If your main Pi-hole goes offline, it will impact your network.**

### Prerequisites
- Raspberry Pi with Raspberry Pi OS
- Docker installed

### Step-by-Step Instructions

#### Prepare Your Raspberry Pi
1. **Download and Install Raspberry Pi OS**:
   - **Download and install** the Raspberry Pi Imager from [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to install Raspberry Pi OS on a 
     microSD card.
   - **Launch** Raspberry Pi Imager and **select** the device, operating system, and storage, then click **Next**.
     **Note: Your selections may be different than mine depending on hardware**

     ![Pi-hole Imager](https://www.gillisonline.com/wiki/GillisDockerDepot/pihole_imager.png)

   - **Choose Edit Settings**.
   - In the General blade, **select Enable SSH**.

     ![Pi-hole General1](https://www.gillisonline.com/wiki/GillisDockerDepot/pihole_general1.png)

   - In the Services blade, **select** the hostname, and **set** the username and password.

     ![Pi-hole Services](https://www.gillisonline.com/wiki/GillisDockerDepot/pihole_services.png)

   - **Insert** the microSD card into your Raspberry Pi and **boot it up**.

2. **Update Your Raspberry Pi**:
   ```sh
   sudo apt update
   sudo apt upgrade -y

