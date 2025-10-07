# LEMP Stack Setup on AWS EC2 (Amazon Linux & Ubuntu)

## 🧩 Overview
The LEMP stack is a popular open-source web hosting environment that combines Linux, Nginx, MariaDB, and PHP.  
It is a modern alternative to the LAMP stack, known for high performance, low memory usage, and asynchronous request handling.  
This environment is widely used for scalable and production-grade web applications.


## 🖥️ Operating Systems Used

### 🔹 Amazon Linux 2
- AWS-optimized Linux distribution built for performance and security.
- Preinstalled AWS CLI for easy management of AWS services.
- Uses `systemd` for process and service management.
- SELinux and firewalld supported for enhanced access control.

### 🔹 Ubuntu 22.04 LTS
- Reliable, lightweight, and developer-friendly distribution.
- Provides frequent package updates for Nginx, MariaDB, and PHP.
- Uses `ufw` for firewall management.
- Ideal for small to medium-scale web hosting and testing environments.


## ⚙️ Installed Software Components

### 🔸 1. Nginx (Engine X)
- Purpose: High-performance web server and reverse proxy.
- Service Name: `nginx`
- Default Ports:
  - 80 (HTTP) → Used for regular website access.
  - 443 (HTTPS) → Used for SSL/TLS-secured connections.
- Configuration Files:
  - Main: `/etc/nginx/nginx.conf`
  - Site-specific: `/etc/nginx/conf.d/` or `/etc/nginx/sites-available/`
- Default Web Root Directory:
  - `/usr/share/nginx/html/` (Amazon Linux)
  - `/var/www/html/` (Ubuntu)
- Log Files:
  - Access Log: `/var/log/nginx/access.log`
  - Error Log: `/var/log/nginx/error.log`
- Key Features:
  - Lightweight event-driven architecture.
  - Built-in reverse proxy and load-balancing capability.
  - Handles static and dynamic content efficiently when combined with PHP-FPM.


### 🔸 2. MariaDB Server (Version 10.5)
- Purpose: Relational Database Management System (RDBMS) for structured data.
- Service Name: `mariadb`
- Default Port: `3306`
- Configuration File:
  - `/etc/my.cnf` (Amazon Linux)
  - `/etc/mysql/mariadb.conf.d/50-server.cnf` (Ubuntu)
- Data Directory: `/var/lib/mysql/`
- Authentication: Secure password-based login with optional socket authentication.
- Use Case: Stores application data, user accounts, and configuration details for PHP-based apps.

---

### 🔸 3. PHP (Version 8.x)
- Purpose: Server-side scripting language for building dynamic web applications.
- Service Name: `php-fpm` (FastCGI Process Manager)
- Integration: Nginx communicates with PHP via FastCGI (PHP-FPM).
- Socket Path (Amazon Linux): `/run/php-fpm/www.sock`
- Socket Path (Ubuntu): `/run/php/php8.x-fpm.sock`
- Configuration Files:
  - PHP Main Config: `/etc/php.ini` or `/etc/php/8.x/fpm/php.ini`
  - PHP-FPM Pool Config: `/etc/php-fpm.d/www.conf` or `/etc/php/8.x/fpm/pool.d/www.conf`
- Common PHP Extensions Installed:
  - `php-mysqlnd` → Enables MariaDB connectivity.
  - `php-gd` → Image manipulation.
  - `php-mbstring` → Multi-byte string support.
  - `php-curl` → API communication.
  - `php-xml` → XML parsing.
  - `php-json` → JSON data handling.
- Web Directory for PHP Files: `/var/www/html/`


## 🔐 Security & Network Configuration

- Inbound Security Group Rules (AWS EC2):
  - Port 22 (SSH): For secure command-line access.
  - Port 80 (HTTP): To serve web traffic.
  - Port 443 (HTTPS): For encrypted access via SSL/TLS.
  - Port 3306 (MySQL/MariaDB): Restricted to internal access or private subnets only.

- Firewall (Local Server):
  - Configured to allow HTTP, HTTPS, and SSH.
  - HTTPS supported using Let's Encrypt SSL certificates or AWS Certificate Manager.


## ⚡ Performance Advantages of Nginx
- Handles thousands of concurrent connections with minimal resource usage.
- Uses asynchronous event-driven architecture (unlike Apache’s process/thread model).
- Excellent for static file delivery and caching.
- Often used as a reverse proxy or load balancer in enterprise setups.


## 🧠 Key Learnings
- Difference between LAMP (Apache) and LEMP (Nginx) architecture.
- How PHP interacts with Nginx using PHP-FPM instead of direct module loading.
- Understanding configuration directories and logs in both Amazon Linux and Ubuntu.
- Importance of security group rules for production-ready cloud environments.


## 📡 Deployment Use Case
This setup can host:
- WordPress, Laravel, and custom PHP applications.
- RESTful APIs and dashboards.
- Scalable web services using Nginx as a load balancer and reverse proxy.

- [MariaDB 10.5 Documentation](https://mariadb.com/kb/en/documentation/)
- [PHP Official Documentation](https://www.php.net/docs.php)
