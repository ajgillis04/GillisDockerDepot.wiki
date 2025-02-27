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
   - Putty into the Raspberry Pi and run these commands
   ```sh
   sudo apt update
   sudo apt upgrade -y

3. **Set Static IP**:
   - Open the dhcpcd.conf file:
   ```sh
   sudo nano /etc/dhcpcd.conf
   ```
   - Add the following lines to set a static IP (replace the values with your desired IP address and network settings):
   > **⚠️ Note: There is a few ways to change the IP. This worked for raspberry pi version 12
   ```sh
   sudo nmcli con modify "Wired connection 1" ipv4.addresses 192.168.1.11/24
   sudo nmcli con modify "Wired connection 1" ipv4.gateway 192.168.1.1
   sudo nmcli con modify "Wired connection 1" ipv4.dns 192.168.1.1
   sudo nmcli con modify "Wired connection 1" ipv4.method manual
   sudo nmcli con down "Wired connection 1"
   sudo nmcli con up "Wired connection 1"
   ```
   - interface eth0: This specifies that the static IP is for the Ethernet interface. If you are using Wi-Fi, replace eth0 with wlan0.
   - static ip_address: Set this to the desired static IP address for your Raspberry Pi.
   - static routers: Set this to the IP address of your router.
   - static domain_name_servers: Set this to the IP address of your router or another DNS server.
   - Save the file and exit: Press Ctrl + X, then Y, and Enter.
     ```sh
     sudo reboot

Press Ctrl + X, then Y, and Enter.
### Install Docker and set your GIT on Your Raspberry Pi

1. **Install Docker**:
  - Install Docker
    ```sh
    curl -sSL https://get.docker.com | sh
    sudo usermod -aG docker $USER
    sudo reboot
    ```
2. **Install Git on Your Raspberry Pi**:
   ```sh
   sudo apt install git -y
   ```
3. **Clone Your Repository**:
   - Clone
   > **Note**: Replace `{yourusername}` with your actual username.
     ```sh
     cd /usr/local
     sudo git clone https://<your-token>@github.com/yourusername/GillisDockerDepot.git
     cd GillisDockerDepot
     sudo chown -R {yourusername}:{yourusername} /usr/local/GillisDockerDepot     
     sudo chmod -R 775 /usr/local/GillisDockerDepot
     ```
4. **(Optional) Install & Update the Samba Configuration**:
   > **Note**: This step is optional if you want to copy files from Windows.
   - Run the following commands
     ```sh
     sudo apt install samba -y
     sudo nano /etc/samba/smb.conf
     ```
   - Add the Share Configuration: Add the following lines at the end of the file to define your share:
     ```
     [GillisDockerDepot]
     path = /usr/local/GillisDockerDepot
     browseable = yes
     read only = no
     valid users = Accountyoucreatedinstep1
     ```
   - Create a Samba Password for GilAdmin: Add the GilAdmin user to Samba and set a password:
     ```sh   
     sudo smbpasswd -a GilAdmin
    ```
   - Restart Samba Services: After saving your changes to the configuration file, restart the Samba services:
     ```sh
     sudo systemctl restart smbd
     sudo systemctl restart nmbd
     ```
5. **Access the Shared Directory:**
   - Access the shared directory from your Windows machine by typing `\\your_pi_ip\GillisDockerDepot` in the File Explorer address bar.
   - I copy over any files that are not part of the git repository like .env, traefik yamls etc.
6. **Update .env**
   - Either create or modify the .env file to update paths and environment variables for this server
7. **Update docker-compose-server{num}.yaml**
   - 
