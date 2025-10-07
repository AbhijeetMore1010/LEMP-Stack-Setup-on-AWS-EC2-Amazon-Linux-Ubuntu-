# Day 2 – LEMP Stack Setup on AWS EC2 (Amazon Linux & Ubuntu)

# Overview

The LEMP stack is a modern web hosting environment combining Linux, Nginx, MariaDB, and PHP.
It provides high performance, low memory usage, and asynchronous request handling, making it ideal for scalable and production-grade web applications.


# Operating Systems Used

# Amazon Linux 

 AWS-optimized Linux distribution built for performance and security.
 Preinstalled AWS CLI for easy AWS service management.
 Uses `systemd` for service management.
 SELinux and firewalld supported for enhanced security.

# Ubuntu 22.04 LTS

 Reliable, lightweight, and developer-friendly distribution.
 Provides frequent package updates for Nginx, MariaDB, and PHP.
 Uses `ufw` for firewall management.
 Ideal for small to medium-scale web hosting and testing environments.


## ⚙️ Installed Software Components

#  1. Nginx (Engine X)

 Purpose: High-performance web server and reverse proxy.
 Service Name: `nginx`
 Default Ports: 80 (HTTP), 443 (HTTPS)
 Configuration Files: `/etc/nginx/nginx.conf`, `/etc/nginx/conf.d/`
 Default Web Root: `/usr/share/nginx/html/` (Amazon Linux), `/var/www/html/` (Ubuntu)
 Log Files: `/var/log/nginx/access.log`, `/var/log/nginx/error.log`
 Features: Lightweight, event-driven, supports reverse proxy and load balancing.

# 2. MariaDB Server (10.5)

 Purpose: Relational Database Management System.
 Service Name: `mariadb`
 Default Port: 3306
 Configuration Files: `/etc/my.cnf` (Amazon Linux), `/etc/mysql/mariadb.conf.d/50-server.cnf` (Ubuntu)
 Data Directory: `/var/lib/mysql/`
 Use Case: Stores application data, user accounts, and configuration.

# 3. PHP (8.x)

 Purpose: Server-side scripting language for dynamic applications.
 Service Name: `php-fpm`
 Integration: Nginx communicates via FastCGI (PHP-FPM).
 Socket Paths: `/run/php-fpm/www.sock` (Amazon Linux), `/run/php/php8.x-fpm.sock` (Ubuntu)
 Configuration Files: `/etc/php.ini`, `/etc/php-fpm.d/www.conf` (Amazon Linux), `/etc/php/8.x/fpm/pool.d/www.conf` (Ubuntu)
 Extensions Installed: `php-mysqlnd`, `php-gd`, `php-mbstring`, `php-curl`, `php-xml`, `php-json`
 Web Directory: `/var/www/html/`


# Security & Network Configuration

 AWS EC2 Security Group Rules: Ports 22 (SSH), 80 (HTTP), 443 (HTTPS), 3306 (internal access only)
 Firewall: Allows HTTP, HTTPS, and SSH; HTTPS enabled via SSL/TLS


# Performance Advantages of Nginx

 Handles thousands of concurrent connections efficiently.
 Asynchronous event-driven architecture.
 Excellent for static file delivery and caching.
 Can function as reverse proxy or load balancer.


# Key Learnings

 Differences between LAMP (Apache) and LEMP (Nginx).
 PHP interacts with Nginx using PHP-FPM.
 Configuration directories and logs differ between Amazon Linux and Ubuntu.
 Security group rules are critical for cloud deployments.



