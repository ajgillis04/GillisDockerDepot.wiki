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

== Mapping Windows Network Drives with WSL and Ubuntu==

When running Docker on Windows if you wish to use mapped drives you should use the Ubuntu app to run your docker commands from within Ubuntu (WSL), it’s important to use Linux-style paths for volume mappings rather than Windows drive letters. This ensures that your shared drives (for example, your M: drive) are properly mounted and accessible within your containers.

=== Update Your .env File ===
In your `.env` file, update the mapping for your shared drive and other directories to use the WSL mount paths. For example:
 ```env
 MEDIASHARE=/mnt/m
 BASE_DIR=/mnt/d/Docker/GillisDockerDepot
 USERDOWNLOAD=/mnt/d/downloads
 ```
This change ensures that any Docker volume bindings that reference these variables (e.g., `${MEDIASHARE}:/media`) point to the correct locations.

=== Step 1: Configure WSL to Automount Drives ===
1. Open your WSL terminal (e.g., Ubuntu).
2. Edit (or create) the `/etc/wsl.conf` file with elevated permissions:
    ```ini
    [automount]
    enabled = true
    root = /mnt/
    options = "metadata,umask=22,fmask=11"
    mountFsTab = true
    ```
3. Save and exit the editor.

   ![Enable Drives](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/dockersetup_windows_mapdrives.png)

=== Step 2: Add an Entry for Your M: Drive ===
1. Edit (or create) the `/etc/fstab` file:
    ```fstab
    M:  /mnt/m  drvfs  defaults  0  0
    ```
   This entry tells WSL to mount your M: drive at `/mnt/m`.
 
  ![Enable Drives2](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/dockersetup_windows_mapdrives2.png)

=== Step 3: Restart WSL ===
1. From a Windows Command Prompt or PowerShell, shut down WSL:
    ```sh
    wsl --shutdown
    ```
2. Reopen your WSL terminal.
3. Verify the drive is mounted:
    ```sh
    ls /mnt
    ```
   You should see an entry for `m`.

=== Step 4: Update Your Environment Variable ===
In your `.env` file, update the variable to point to the correct mount location:
    ```env
    MEDIASHARE=/mnt/m
    ```

This configuration will automatically mount your M: drive every time WSL starts up, ensuring your Docker container (with the volume mapping `${MEDIASHARE}:/media`) has access to the files on your M: drive without any manual intervention.

=== Verify Your Drive is Mounted ===
1. Open your Ubuntu (WSL) terminal.
2. Run the following command to verify that the drive is mounted:
 ```sh
 ls /mnt
 ```
You should see all your drives, including an entry for `m`.

3. To verify the contents of your M: drive, run:
 ```sh
 ls -al /mnt/m
 ```
=== Use WSL for Docker Commands ===
For the best results, run your Docker Compose and Docker commands from your Ubuntu terminal. For example, to test the media mapping, run:
 ```sh
 docker run --rm -v "/mnt/m:/media" alpine ls -al /media
 ```
This should display the files and folders from your M: drive that are mounted at `/mnt/m`.

By following these steps, your Docker containers will use the correct Linux paths, ensuring that the volume mappings are valid. Remember to update any other Windows-style paths in your `.env` file (such as those for `BASE_DIR`, `DOCKERDIR`, or `USERDOWNLOAD`) to their respective Linux paths (e.g. `/mnt/d/...`).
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

