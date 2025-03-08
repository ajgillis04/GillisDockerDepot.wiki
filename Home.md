= Docker Setup Guide =

== Introduction ==
***This is a work in progress I have just started documenting everything. This guide provides an overview of setting up Docker and managing containers using the `docker-compose-server<num>.yaml` file. It includes instructions for configuring and deploying various services on your server.

== Docker Setup on Windows ==  

=== Step 1: Install WSL 2 and a Linux Distribution ===
1. **Open PowerShell with Administrative Privileges**: Right-click on the Start menu and select “Windows PowerShell (Admin)”.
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

=== Step 2: Install Docker Desktop ===
1. **Download Docker Desktop**: Visit the [Docker website](https://www.docker.com/products/docker-desktop) and download the Docker Desktop 
     installer.
2. **Run the Installer**: Follow the on-screen instructions to complete the installation.

     ![Docker Installer](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/dockersetup_windows_dockerdesktop.png)

=== Step 3: Configure Docker Desktop ===
1. **Open Docker Desktop**. choose accept, enter your personal or work email depending, continue. 
2. **Enable WSL 2 Backend**: Go to **Settings** > **General** and make sure the "Use the WSL 2 based engine" option is checked.

     ![Enable WSL 2 Backend](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/dockersetup_windows_dockerdesktopswl2.png)

3. **Integrate with WSL 2**: Under **Resources** > **WSL Integration**, ensure your Ubuntu distribution is selected.
     
     ![WSL Integration](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/dockersetup_windows_WSL_Integration.png)

== Docker Setup on QNAP ==
=== Step 1: Install Container Station ===
1. **Open the QNAP App Center**: Navigate to the App Center on your QNAP NAS.
2. **Search for Container Station**: Find and install Container Station.

=== Step 2: Configure Docker Compose ===
1. **Upload Docker Compose File**: Upload your `docker-compose-server<num>.yaml` file to your QNAP NAS.
2. **Run Docker Compose**: Use Container Station to run your Docker Compose file and manage your containers.

== Server Configuration ==
=== Root Docker Compose File ===
* File: `docker-compose-server<num>.yaml`
* Overview of the root compose file and its structure.
* Example content:
  `yaml
  services:
    include:
      - ./compose/heimdall.yaml
      - ./compose/tdarr.yaml
      - ./compose/plex.yaml
      # Add additional services here
  `

=== Defining Environment Variables ===
* Ensure that any variable you define in the .env file is also referenced in your service YAML files to maintain consistency and avoid configuration issues.

  Example:
  `yaml
  services:
    your-service:
      environment:
        TZ: ${TZ}
        PUID: ${PUID}
        PGID: ${PGID}
        DOMAINNAME: ${DOMAINNAME}
  `

== Useful Commands ==
* Check the configs / environment variables for your docker-compose-server<num>.yaml:
  ```sh
     docker compose -p mediaserver -f docker-compose-server1.yaml config
  ```

== Conclusion ==
By following these steps, you'll have Docker and your services set up and running smoothly on both Windows and QNAP. Feel free to add any additional instructions or screenshots to make the guide even more comprehensive.

