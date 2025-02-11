# Docker Setup Guide

## Introduction
***This is a work in progress i have just started documenting everything. This guide provides an overview of setting up Docker and managing containers using the `docker-compose-server<num>.yaml` file. It includes instructions for configuring and deploying various services on your server.

## Prerequisites
- Docker installed
- Docker Compose installed

## Initial Docker Setup
### Step 1: Install Docker
- Instructions for installing Docker on different platforms (Windows, macOS, Linux).

### Step 2: Install Docker Compose
- Instructions for installing Docker Compose.

## Server Configuration
### Root Docker Compose File
- File: `docker-compose-server<num>.yaml`
- Overview of the root compose file and its structure.
- Example content:
  ```yaml
  services:
    include:
      - ./compose/heimdall.yaml
      - ./compose/tdarr.yaml
      - ./compose/plex.yaml
      # Add additional services here

- Defining Environment Variables
  - Ensure that any variable you define in the .env file is also referenced in your service YAML files to maintain consistency and avoid configuration 
    issues.  

   Example:
   ```yaml
   services:
     your-service:
       environment:
         TZ: ${TZ}
         PUID: ${PUID}
         PGID: ${PGID}
         DOMAINNAME: ${DOMAINNAME}

## Useful Commands
- Check the configs / environment variables for you docker-compose-server<num>.yaml. 
  ```bash
   docker compose -p mediaserver -f docker-compose-server2.yaml config

