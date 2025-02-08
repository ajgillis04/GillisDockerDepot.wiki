# PHP-Apache Setup Guide

## Introduction
This guide outlines the steps to set up a Docker container running an Apache server with PHP. This combination is widely used for web development and hosting PHP-based applications.

## Prerequisites
- Docker installed
- PHP-Apache container running in your Docker stack

## Configuration Steps

### Step 1: Accessing the PHP-Apache Container
docker run --rm -v /share/Docker/GillisDockerDepot/appdata/php-apache/apache2:/apache2 httpd:2.4 bash -c 'cp -r /usr/local/apache2/conf/* /apache2/'

