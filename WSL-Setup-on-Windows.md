Open the WindowsPowerShell terminal

# Step 1: Check what WSL distros are installed

Run in Windows PowerShell terminal:

`wsl --list --verbose`

You will likely see:

nothing listed, or a different distro name

<img width="431" height="115" alt="image" src="https://github.com/user-attachments/assets/1126aa61-03e3-45bf-abac-54dd335d968e" />

In Output of above command "Ubuntu" must be listed, if its missing then Ubuntu is NOT installed in WSL yet.

# Step 2: Install Ubuntu on WSL (REQUIRED)

Run:

`wsl --install -d Ubuntu`

**What this does:**

* Installs WSL2
* Installs Ubuntu
* Sets it as default

📌 Reboot your PC when prompted (very important).

# Step 3: Launch Ubuntu

After reboot:

* Open Start Menu
* Search Ubuntu
* Open it

**On first launch, it will ask:**

* username
* password

**This is your Linux user, not Windows**

<img width="333" height="576" alt="image" src="https://github.com/user-attachments/assets/c64300bb-b29d-4047-99d3-244bdd12d155" />


# Step 4: Verify correct shell

In Ubuntu terminal, run:

`echo $SHELL`

`uname -a`

**Expected:**

<img width="1096" height="127" alt="image" src="https://github.com/user-attachments/assets/918a571b-ae1e-49b7-b474-0aee5785e687" />

# Should i user Docker or Manual Setup?

**Yes, manual Magento 2 setup is possible in WSL Ubuntu without Docker**

Manual Magento setup means you must manage everything yourself

Below Component You need to install for **Magento 2.4.8-p3** 

(If you are not familiar with Ubuntu manual setup go with Docker, Here i am going to do the setup using Manual setup)

Software dependencies | You install
* PHP 8.3 (correct version + extensions) | ✔
* MariaDB 11.4 | ✔
* OpenSearch 3 | ✔ (mandatory for Magento 2.4+)
* Nginx | ✔
* Composer | ✔
* GIT | ✔
* Permissions | ✔

# Manual Magento 2 required packages Setup (WSL Ubuntu)

# Install PHP 8.3 on WSL Ubuntu

`sudo apt update`

`sudo apt install -y software-properties-common`

`sudo add-apt-repository ppa:ondrej/php -y`

`sudo apt update`

# Install PHP 8.3 + required extensions

`sudo apt install -y \`
  `php8.3 \`
  `php8.3-cli \`
  `php8.3-common \`
  `php8.3-curl \`
  `php8.3-gd \`
  `php8.3-intl \`
  `php8.3-mbstring \`
  `php8.3-mysql \`
  `php8.3-opcache \`
  `php8.3-soap \`
  `php8.3-xml \`
  `php8.3-zip \`
  `php8.3-bcmath \`
  `php8.3-iconv \`
  `libapache2-mod-php8.3`

**Verify:**

`php -v`


# Install Git

`sudo apt update`

`sudo apt upgrade -y`

`sudo apt install -y git`

**Verify:**

`git --version`


# Install Composer 2

We'll install Composer globally:

**Download installer**

`php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"`

**Verify installer signature (optional but recommended)**

`EXPECTED_SIGNATURE=$(curl -s https://composer.github.io/installer.sig)`

`ACTUAL_SIGNATURE=$(php -r "echo hash_file('sha384', 'composer-setup.php');")`

`if [ "$EXPECTED_SIGNATURE" != "$ACTUAL_SIGNATURE" ]; then`

     rm composer-setup.php

     exit 1

`fi`

**Install composer globally**

`sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer`

**Remove installer**

`php -r "unlink('composer-setup.php');"`

**Verify Composer version:**

`composer --version`


# Install Nginx

`sudo apt install -y nginx`

(If you face any port number error, Find what is using port 80 if its Apache2 Uninstall it)

`sudo netstat -tulpn | grep :80`

**Verify:**

`nginx -v`

**Start and enable Nginx service:**

`sudo systemctl start nginx`

`sudo systemctl enable nginx`


# Install OpenSearch

**Go to a temporary folder:**

`cd Download`

**Download OpenSearch 2.19 (or latest 2.x):**

`curl -LO https://artifacts.opensearch.org/releases/bundle/opensearch/2.19.0/opensearch-2.19.0-linux-x64.tar.gz`

**Extract:**

`tar -xzf opensearch-2.19.0-linux-x64.tar.gz`

`mv opensearch-2.19.0 opensearch`

`sudo mv opensearch /usr/local/`

**Configure OpenSearch**

sudo nano /usr/local/opensearch/opensearch-3.3.0/config/opensearch.yml

**Add/modify:**

`network.host: 127.0.0.1`

`http.port: 9200`

`discovery.type: single-node`

`plugins.security.disabled: true`

`knn.memory.circuit_breaker.limit: 1gb`


## Start OpenSearch manually

**Go to the OpenSearch folder:**

`cd /usr/local/opensearch3/opensearch-3.3.0`

**Run OpenSearch in the foreground:**

`./bin/opensearch`

* You’ll see startup logs in the terminal.
* Keep this terminal open while using OpenSearch.

## Run OpenSearch in background (optional)

**If you want it to run in the background:**

`nohup ./bin/opensearch/opensearch-3.3.0 > opensearch.log 2>&1 &`

**Logs are stored in opensearch.log**

Use `tail -f opensearch.log` to watch logs.

## Verify OpenSearch is running

`curl http://localhost:9200`

<img width="652" height="369" alt="image" src="https://github.com/user-attachments/assets/3c5a1943-ca92-4bb7-be1a-f1f3150d034f" />


# Install  MariaDB 11

## Add MariaDB repository

sudo apt update

sudo apt install -y software-properties-common dirmngr apt-transport-https ca-certificates

sudo apt-key adv --fetch-keys 'https://mariadb.org/mariadb_release_signing_key.asc'

sudo add-apt-repository 'deb [arch=amd64,arm64,ppc64el] https://mirrors.ocf.berkeley.edu/mariadb/repo/11.0/ubuntu $(lsb_release -cs) main'

## Install MariaDB 11

**Update your system**

`sudo apt update && sudo apt -y upgrade`

**Add MariaDB APT repository**

`curl -LsS https://downloads.mariadb.com/MariaDB/mariadb_repo_setup | sudo bash -s -- --mariadb-server-version=11.4`

Expected output from command execution.

<img width="1344" height="193" alt="image" src="https://github.com/user-attachments/assets/e120f677-dbee-46cb-8a45-19826078243f" />

**Install MariaDB server / client**

`sudo apt update`

`sudo apt -y install mariadb-server mariadb-client`

**Verify version:**

`mariadb --version`

<img width="951" height="43" alt="image" src="https://github.com/user-attachments/assets/7e129a81-f13e-4f60-8768-485992b793d9" />


## Secure MariaDB installation

`sudo mysql_secure_installation`

* Set root password
* Remove anonymous users
* Disallow remote root login
* Remove test database
* Reload privilege tables

## Enable and start MariaDB

`sudo systemctl enable mariadb`

`sudo systemctl start mariadb`


**Check status/ Create Database and User:**

`sudo systemctl status mariadb`

## Create Magento database and user

**Login:**

`sudo mariadb -u root -p`

**Inside MariaDB shell, run:**

`CREATE DATABASE magento;`

`CREATE USER 'magento'@'localhost' IDENTIFIED BY 'magento123';`

`GRANT ALL PRIVILEGES ON magento.* TO 'magento'@'localhost';`

`FLUSH PRIVILEGES;`

`EXIT;`


## MariaDB 11 is now installed and ready to be used with Magento 2.4.x on WSL.

## Install Magento using composer [Link](https://github.com/devendra1991/Magento2/wiki/Magento-Installation-using-composer-with-WSL-on-windows-OS)
