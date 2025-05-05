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
> **⚠️ Hint:  Bug #127 - Initial pass not working; performed password reset as initial fix.**
   ```bash
   docker exec -it mariadb.<HOST_NAME> /bin/bash
   /usr/bin/mariadb-secure-installation
   ```
   **Steps:**
   1. Push Enter.
   2. Type `y` and press Enter.
   3. Type `y` and press Enter again.
   4. Enter a password and press Enter.
   5. Type `y` and press Enter.
   6. Type `n` and press Enter.
   7. Type `y` and press Enter.
   8. Type `y` and press Enter.
   9. Exit.
