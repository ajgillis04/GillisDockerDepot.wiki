# Nextcloud Regular Containerized Setup Guide

## Introduction

This guide provides steps to set up a **Nextcloud instance using a regular containerized setup**. It is ideal if you require full control over the deployment or if you’ve migrated from Nextcloud AIO.

---

## Prerequisites

- **Docker** and **docker-compose** installed
- NAS storage or a local directory for external storage
- Environment variables for modular configuration

---

## Configuration Steps

### Step 1: Prepare the Docker Environment

1. Create an `.env` file to manage configurations:
   ```plaintext
   NEXTCLOUD_HOMES=/path/to/homes  # Avoid using symlinks; Nextcloud does not handle them well
   NEXTCLOUD_EXSTORAGE=/share
   ```
2. Adjust permissions for users' home directories to allow Nextcloud access:
   - Identify the user and verify their UID/GID:
     ```bash
     id <username>
     ```
     This will return their UID and GID. Note that Nextcloud expects the UID to match the web server's user (commonly `1005`) and the GID to match the group (commonly `33`).

   - Change ownership and permissions:
     ```bash
     docker exec -it nextcloud.${HOST_NAME} bash
     chown 1005:33 /share/homes/<username>
     exit
     sudo chmod 720 /share/homes/<username>
     ```
     Notes:
     - `chown` ensures the web server running Nextcloud can access the files.
     - `chmod 720` allows full permissions for the owner, restricted access for the group, and prevents access for others.

### Step 2: First-Time Setup

1. Open your browser and navigate to `http://<your-server-ip>:8080`.
2. Create an admin account and specify the database connection:
   - **Database account:** contents of `secrets/nextcloud_mysql_user`
   - **Database password:** contents secrets/nextcloud_mysql_password 
   - **Database Name:** `nextcloud`
   - **Database Host:** `mariadb.${HOST_NAME}`

---

### Step 3: Configure Basic Settings

1. **Set Up External Storage**:
   - Enable the **External Storage Support** app under **Settings > Apps**.
   - Go to **Settings > Administration > External storages** and add your storage volumes (e.g., `/homes`).

2. **Modify `config.php`**:
   - Add or edit the following
     ```bash
     sudo docker run -it --rm --volume /path/to/GillisDockerDepot/appdata/nextcloud/var/www/html:/var/www/html:rw alpine sh -c "apk add --no-cache nano && nano /var/www/html/config/config.php"
     ```
     Add or adjust:
     ```php
     'trusted_domains' => [
       'localhost',
       'your-domain.com',
       'your host ip example 192.168.1.100',
     ],
     'default_phone_region' => 'CA',
     'trusted_proxies' =>
      array (
        0 => '172.30.0.0/24', # container IP range, in case IP changes
        1 => '192.168.2.0/24',# domain IP range, in case IP changes
        2 => '127.0.0.1',
        3 => '::1',
     'memcache.local' => '\\OC\\Memcache\\APCu',
     'overwrite.cli.url' => 'https://nextcloud.gillisonline.com',
     'overwritehost' => 'nextcloud.gillisonline.com',
     'overwriteprotocol' => 'https',
     'overwritewebroot' => '/',
     'maintenance_window_start' => '03:00',
     'memcache.locking' => '\\OC\\Memcache\\APCu',

     ```
   - Save and restart the container:
     ```bash
     docker restart nextcloud.GillisNAS
     ```

---

### Step 4: Optimize Performance

2. **Add Missing Indices**:
   ```bash
   docker exec -it nextcloud.GillisNAS php occ db:add-missing-indices
   ```

3. **Set Daily Background Jobs**:
   ```bash
   docker exec -it nextcloud.GillisNAS sudo php occ background:cron
   ```

---

### Step 5: Maintenance and Logs

1. To clear logs:
   ```bash
   docker exec -it nextcloud.GillisNAS bash -c "echo '' > /var/www/html/data/nextcloud.log"
   ```

2. Monitor resource usage:
   ```bash
   docker stats
   ```

---

### Step 6: Setting Up Auto Backups

Follow the steps from **Setting Up Phone for Auto Backups** in the original guide.

---
