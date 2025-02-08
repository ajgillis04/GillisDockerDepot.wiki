# MariaDB Setup Guide

## Introduction
MariaDB is a popular open-source relational database management system. It is a fork of MySQL and provides a robust and scalable database solution.

## Prerequisites
- Docker installed
- MariaDB container running in your Docker stack

## Configuration Steps

### Step 1: Accessing the MariaDB Container
1. Open your terminal.
2. Use the following command to access the MariaDB container:
   ```bash
   docker exec -it <container_name> /bin/bash
