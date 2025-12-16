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

# Manual Magento 2 Setup (WSL Ubuntu)

## Step 1: Install required packages

## Install PHP 8.3 on WSL Ubuntu

`sudo apt update`

`sudo apt install -y software-properties-common`

`sudo add-apt-repository ppa:ondrej/php -y`

`sudo apt update`

## Install PHP 8.3 + required extensions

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

## Install Git

`sudo apt update`

`sudo apt upgrade -y`

`sudo apt install -y git`

**Verify:**

`git --version`

## Install Composer 2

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

## Install Nginx

`sudo apt install -y nginx`

(If you face any port number error, Find what is using port 80 if its Apache2 Uninstall it)

`sudo netstat -tulpn | grep :80`

**Verify:**

`nginx -v`

**Start and enable Nginx service:**

`sudo systemctl start nginx`

`sudo systemctl enable nginx`



