# Create a Composer project using a Commerce metapackage

**Magento Open Source**

``cd /var/www/html/``

`composer create-project --repository-url=https://repo.magento.com/ magento/project-community-edition magento`

# Install the application

`sudo php bin/magento setup:install --base-url=http://magento.local/ --db-host=localhost --db-name=magento --db-user=magento --db-password=magento123 --admin-firstname=Devendra --admin-lastname=Gupta --admin-email=guptadevendra123@gmail.com --admin-user=admin --admin-password=admin123 --language=en_US --currency=USD --timezone=Asia/Kolkata --use-rewrites=1 --search-engine=opensearch --opensearch-host=localhost --opensearch-port=9200  --opensearch-index-prefix=magento2 --opensearch-timeout=15`

<img width="1365" height="229" alt="image" src="https://github.com/user-attachments/assets/9662a209-fa12-4fda-a386-c6f9f8e99fc9" />

# Set file permissions

`sudo find var generated vendor pub/static pub/media app/etc -type f -exec chmod 664 {} \;`

`sudo find var generated vendor pub/static pub/media app/etc -type d -exec chmod 775 {} \;`

`sudo chown -R $USER:$USER .`

# Configure Nginx for Magento

**Create Nginx site:**

`sudo nano /etc/nginx/sites-available/magento.conf`

**Paste:**

`upstream fastcgi_backend {`

`server unix:/run/php/php8.3-fpm.sock;`

`}`

`#Magento Local`

`server {`

  `listen 80;`

  `server_name magento.local;`

  `set $MAGE_ROOT /var/www/html/magento;`

  `include /var/www/html/magento/nginx.conf.sample;`

`}`

**Enable site:**

`sudo ln -s /etc/nginx/sites-available/magento.conf /etc/nginx/sites-enabled/`

`sudo nginx -t`

`sudo systemctl restart nginx`


**Create Local Host**

`sudo nano /etc/hosts`

**add/update**

127.0.0.1       magento.local

