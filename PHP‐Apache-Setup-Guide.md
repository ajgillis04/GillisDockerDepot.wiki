# PHP-Apache Setup Guide

## Introduction
This guide outlines the steps to set up a Docker container running an Apache server with PHP. This combination is widely used for web development and hosting PHP-based applications.

## Prerequisites
- Docker installed
- PHP-Apache container running in your Docker stack

## Configuration Steps

### Step 1: Accessing the PHP-Apache Container
1. Open your terminal.
2. Use the following command to access the PHP-Apache container:
   ```bash
   docker exec -it <container_name> /bin/bash
