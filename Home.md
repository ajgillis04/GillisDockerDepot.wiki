= Docker Home Wiki =  

## Introduction  
Welcome to the **GillisDockerDepot Wiki**! This guide provides detailed instructions on installing Docker, configuring services, and managing containers on different platforms. Whether you're running on **QNAP, Windows, or Linux**, this wiki will help you set up and optimize your services.

---

## Navigation  
- [Docker Setup](#docker-setup)  
- [Service Configuration Guides](#service-configuration-guides)  
- [Useful Commands](#useful-commands)  

---

## Docker Setup  

### [QNAP Setup](#docker-setup-on-qnap)  
QNAP users should begin here to install **Container Station** and set up their services.  

### Step 1: Install Container Station  
1. **Open the QNAP App Center**.  
2. **Search for Container Station**.  
3. Install Container Station on your QNAP NAS.  

### Step 2: Configure Docker Compose  
1. **Upload Docker Compose File**: Upload your `docker-compose-server<num>.yaml` file to your QNAP NAS.  
2. **Run Docker Compose**: Use Container Station to run your Docker Compose file and manage your containers.  

### [Windows Setup](#docker-setup-on-windows)  
Guidance on installing **WSL 2**, configuring **Docker Desktop**, and handling **network-mounted drives**.  

## Docker Setup on Windows  

### Step 1: Install WSL 2 and a Linux Distribution  
1. **Open PowerShell with Administrative Privileges**: Right-click on the Start menu and select **Windows PowerShell (Admin)**.  
2. **Install WSL 2**: Run the following command:  
   ```powershell  
   wsl --install  
   wsl --set-default-version 2  
   ```  
3. **Set Up Your User**:  
   - Enter a UNIX username when prompted.  
   - Enter a password for the UNIX user.  
   - Re-enter the password to confirm it.  

     ![Docker Setup Windows WSL](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/dockersetup_windows_wsl.png)  

4. **Install Ubuntu**: Run the following command:  
   ```powershell  
   wsl --install -d Ubuntu  
   ```  

### Step 2: Install Docker Desktop  
1. **Download Docker Desktop**: Visit the [Docker website](https://www.docker.com/products/docker-desktop) and download the installer.  
2. **Run the Installer**: Follow the on-screen instructions to complete the installation.  

     ![Docker Installer](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/dockersetup_windows_dockerdesktop.png)  

### Step 3: Configure Docker Desktop  
1. **Open Docker Desktop**, accept terms, and enter your email.  
2. **Enable WSL 2 Backend**:  
   - Navigate to **Settings** > **General** and enable **Use the WSL 2 based engine**.  
   ![Enable WSL 2 Backend](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/dockersetup_windows_dockerdesktopswl2.png)  
3. **Integrate with WSL 2**:  
   - Go to **Resources** > **WSL Integration** and ensure Ubuntu is selected.  
   ![WSL Integration](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/dockersetup_windows_WSL_Integration.png)  

### [Linux Setup](#docker-setup-on-linux)  
Steps for installing Docker, verifying the setup, and configuring your services.  

### Step 1: Install Docker  
1. Update package lists:  
   ```bash  
   # Update package lists  
   sudo apt update  
   ```  
2. Install Docker:  
   ```bash  
   # Install Docker  
   sudo apt install docker-ce docker-ce-cli containerd.io  
   ```  

### Step 2: Verify Installation  
1. Check Docker version:  
   ```bash  
   # Verify Docker installation  
   docker --version  
   ```  
2. Run a test container:  
   ```bash  
   # Test Docker with Hello World  
   sudo docker run hello-world  
   ```  

[Back to Top](#navigation)  

---

## Service Configuration Guides  

Below are setup guides for all supported services. Click the links to view the full installation instructions for each:

### **Media & Library Management**  
- [[Bazarr Setup Guide]]  
- [[Calibre Setup Guide]]  
- [[Calibre-Web Setup Guide]]  
- [[ErsatzTV Setup Guide]]  
- [[Lidarr Setup Guide]]  
- [[Lidify Setup Guide]]  
- [[MusicBrainz Setup Guide]]  
- [[Nextcloud Setup Guide]]  
- [[Nextcloud AIO Setup Guide]]  
- [[Overseerr Setup Guide]]  
- [[Photoprism Setup Guide]]  
- [[Plex Media Server Setup Guide]]  
- [[Picard Setup Guide]]  
- [[Radarr Setup Guide]]  
- [[SABnzbd Setup Guide]]  
- [[Sonarr Setup Guide]]  
- [[Tautulli Setup Guide]]  
- [[Tdarr Server Setup Guide]]  
- [[Tdarr Node Setup Guide]]  

### **Networking & Security**  
- [[Cloudflare DDNS Setup Guide]]  
- [[Guacamole Setup Guide]]  
- [[Guacd Setup Guide]]  
- [[OAuth Setup Guide]]  
- [[Pi-hole Setup Guide]]  
- [[Portainer Setup Guide]]  
- [[Vaultwarden Setup Guide]]  
- [[WireGuard Setup Guide]]  
- [[Wizarr Setup Guide]]  

### **Infrastructure & Automation**  
- [[BookBounty Setup Guide]]  
- [[Chowdown Setup Guide]]  
- [[Dozzle Setup Guide]]  
- [[MariaDB Setup Guide]]  
- [[MineOS Setup Guide]]  
- [[Orbital Sync Setup Guide]]  
- [[phpMyAdmin Setup Guide]]  
- [[PHP-Apache Setup Guide]]  
- [[Pinchflat Setup Guide]]  
- [[Prowlarr Setup Guide]]  
- [[Traefik Setup Guide]]  
- [[Traefik-Certs-Dumper Setup Guide]]  
- [[Transmission-OpenVPN Setup Guide]]  
- [[Watchtower Setup Guide]]  

[Back to Top](#navigation)  

---

## Useful Commands  

Here are some essential Docker commands for managing your setup:  

- Check Docker Compose configurations:  
  ```sh  
  docker compose -p mediaserver -f docker-compose-server1.yaml config  
  ```  

- Restart all containers:  
  ```sh  
  docker restart $(docker ps -aq)  
  ```  

- Clean up unused volumes and networks:  
  ```sh  
  docker system prune -a  
  ```  

For more troubleshooting tips, check out each service's individual setup guide.

[Back to Top](#navigation)  
