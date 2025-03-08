= Docker Setup Guide =

== Introduction ==
***This is a work in progress I have just started documenting everything. This guide provides an overview of setting up Docker and managing containers using the `docker-compose-server<num>.yaml` file. It includes instructions for configuring and deploying various services on your server.

== Prerequisites ==
* A Windows machine or QNAP NAS

== Docker Setup on Windows ==
=== Step 1: Install WSL 2 and a Linux Distribution ===
1. **Open PowerShell with Administrative Privileges**: Right-click on the Start menu and select “Windows PowerShell (Admin)”.
2. **Install WSL 2**: Run the following command:
   ```powershell
   wsl --install
   ```
3. **Set Up Your User**:
   - Enter a UNIX username when prompted.
   - Enter a password for the UNIX user.
   - Re-enter the password to confirm it.
   ![Set Up User](URL-to-User-Setup-Screenshot)
4. **Install Ubuntu**: Run the following command:
   `powershell
   wsl --install -d Ubuntu
   `
   ![Install Ubuntu](URL-to-Ubuntu-Install-Screenshot)
=== Step 2: Install Docker Desktop ===
1. **Download Docker Desktop**: Visit the [Docker website](https://www.docker.com/products/docker-desktop) and download the Docker Desktop installer.
2. **Run the Installer**: Follow the on-screen instructions to complete the installation.
   ![Docker Installer](URL-to-Installer-Screenshot)

=== Step 3: Configure Docker Desktop ===
1. **Open Docker Desktop**.
2. **Enable WSL 2 Backend**: Go to **Settings** > **General** and make sure the "Use the WSL 2 based engine" option is checked.
   ![Enable WSL 2 Backend](URL-to-WSL-2-Backend-Screenshot)
3. **Integrate with WSL 2**: Under **Resources** > **WSL Integration**, ensure your Ubuntu distribution is selected.
   ![WSL Integration](URL-to-WSL-Integration-Screenshot)

== Docker Setup on QNAP ==
=== Step 1: Install Container Station ===
1. **Open the QNAP App Center**: Navigate to the App Center on your QNAP NAS.
2. **Search for Container Station**: Find and install Container Station.
   ![Container Station Installation](URL-to-Container-Station-Installation-Screenshot)

=== Step 2: Setup Container Station ===
1. **Open Container Station**: Launch Container Station from the QNAP App Center.
2. **Create a New Container**: Click on "Create Container" and select your desired container from the available options.
   ![Create Container](URL-to-Create-Container-Screenshot)

=== Step 3: Configure Docker Compose ===
1. **Upload Docker Compose File**: Upload your `docker-compose-server<num>.yaml` file to your QNAP NAS.
2. **Run Docker Compose**: Use Container Station to run your Docker Compose file and manage your containers.
   ![Run Docker Compose](URL-to-Run-Docker-Compose-Screenshot)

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
  `sh
  # docker compose -p mediaserver -f docker-compose-server1.yaml config
  `

== Conclusion ==
By following these steps, you'll have Docker and your services set up and running smoothly on both Windows and QNAP. Feel free to add any additional instructions or screenshots to make the guide even more comprehensive.

