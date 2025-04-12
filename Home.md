= Docker Setup Guide =  

## Navigation  
- [[#Docker Setup on QNAP|Docker Setup on QNAP]]  
- [[#Docker Setup on Windows|Docker Setup on Windows]]  
- [[#Docker Setup on Linux|Docker Setup on Linux]]  

== Introduction ==  
***This is a work in progress.*** This guide provides an overview of setting up Docker and managing containers using the `docker-compose-server<num>.yaml` file. It includes instructions for configuring and deploying various services on your server.  

## [[#Docker Setup on QNAP|Docker Setup on QNAP]]  

### Step 1: Install Container Station  
1. **Open the QNAP App Center**.  
2. **Search for Container Station**.  
3. Install Container Station on your QNAP NAS.  

### Step 2: Configure Docker Compose  
1. **Upload Docker Compose File**: Upload your `docker-compose-server<num>.yaml` file to your QNAP NAS.  
2. **Run Docker Compose**: Use Container Station to run your Docker Compose file and manage your containers.  

## [[#Docker Setup on Windows|Docker Setup on Windows]]  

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
1. **Download Docker Desktop**: Visit the [Docker website](https://www.docker.com/products/docker-desktop) and download the Docker Desktop installer.  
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

## [[#Docker Setup on Linux|Docker Setup on Linux]]  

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

## [[#Useful Commands|Useful Commands]]  

- Check Docker Compose configs:  
  ```sh  
  # Verify Docker Compose YAML configuration  
  docker compose -p mediaserver -f docker-compose-server1.yaml config  
  ```  