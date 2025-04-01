                                 Welcome to the WordPress-Installation-Aws wiki

**> Installing WordPress on Ubuntu**
**> This guide provides a step-by-step process to install WordPress on an Ubuntu server.**

 ##   Prerequisites

1. Ubuntu Server (20.04 or later recommended)

1. A non-root user with sudo privileges

1. A LAMP stack (Linux, Apache, MySQL/MariaDB, PHP) installed

1. A registered domain name (optional but recommended)

1. SSH access to the server

### Step 1: Launch an EC2 Instance

Log in to AWS Management Console.

Navigate to EC2 Dashboard > Instances.

Click Launch Instance.

Choose an Amazon Machine Image (AMI):

Amazon Linux 2023 or Ubuntu 22.04 (recommended)

Select an instance type:

t2.micro (free-tier eligible) or higher if needed.

Configure instance settings (default is fine).

Add storage (**10GB recommended for WordPress**).

Configure security group:

**Allow HTTP (80), HTTPS (443), and SSH (22) traffic.**

![image](https://github.com/user-attachments/assets/bfb38c27-080a-44e9-83ff-04f409bc4a44)


Select a key pair or create a new one for SSH access.

Click Launch Instance.

### Step 2: Connect to Your EC2 Instance

1. Open your terminal or PuTTY.

1. Connect to the instance:

  For Ubuntu :  `ssh -i your-key.pem ubuntu@your-instance-public-ip`

### Step 3: Install LAMP Stack

`sudo apt update -y`
`sudo apt install -y apache2 mysql-server php php-mysql libapache2-mod-php`

> Start services and enable them on boot:

`sudo systemctl start apache2`
`sudo systemctl enable apache2`
`sudo systemctl start mysql`
`sudo systemctl enable mysql`

### Step 4: Configure MySQL Database

> 1 Secure MySQL installation:

`sudo mysql_secure_installation`

> 2 Create a database and user:

`sudo mysql -u root -p`
`CREATE DATABASE wordpress;`
`CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'yourpassword';`
`GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';`
`FLUSH PRIVILEGES;`
`EXIT;`

### Step 5: Install WordPress

> 1 Navigate to the web root:

`cd /var/www/html`

> 2 Download WordPress:

`sudo wget -O https://wordpress.org/latest.tar.gz`
![image](https://github.com/user-attachments/assets/56b43b35-c822-44e2-8363-e5ad393745d8)


`sudo tar -xzf latest.tar.gz`
`sudo mv wordpress/* .`
`sudo rm -rf wordpress latest.tar.gz`

> 3 Configure file permissions:

_For Ubuntu:_
`sudo chown -R www-data:www-data /var/www/html/`
`sudo chmod -R 755 /var/www/html/`

![image](https://github.com/user-attachments/assets/9fe5c28c-7c7d-454a-bc0f-52bc27e6cd4f)


> 4 Configure WordPress:

`cp wp-config-sample.php wp-config.php`
`sudo vim wp-config.php`

> 5 Update the database details:

`define('DB_NAME', 'wordpress');`
`define('DB_USER', 'wpuser');`
`define('DB_PASSWORD', 'yourpassword');`
`define('DB_HOST', 'localhost');`

![image](https://github.com/user-attachments/assets/3a980329-983a-4575-8d82-6292944c9cf3)

**Warning:** _Please use strong credentials. This is for demonstration purposes only._

> 6 Restart the web server:

`sudo systemctl restart apache2`

### Step 6: Access WordPress

* Open a browser and go to http://your-instance-public-ip


![image](https://github.com/user-attachments/assets/12a23453-9159-41f0-8ec0-74430d6f1b67)


* Follow the installation wizard to set up your WordPress site.

![image](https://github.com/user-attachments/assets/3741f03c-eb71-4109-afcb-13fc3fc989ab)

_Your WordPress site is now live on AWS! You can now start customizing it with themes and plugins._

