# Create a Composer project using a Commerce metapackage

**Magento Open Source**

``cd /var/www/html/``

`composer create-project --repository-url=https://repo.magento.com/ magento/project-community-edition magento`

# Install the application

`sudo php bin/magento setup:install --base-url=http://magento.local/ --db-host=localhost --db-name=magento --db-user=magento --db-password=magento123 --admin-firstname=Devendra --admin-lastname=Gupta --admin-email=guptadevendra123@gmail.com --admin-user=admin --admin-password=admin123 --language=en_US --currency=USD --timezone=Asia/Kolkata --use-rewrites=1 --search-engine=opensearch --opensearch-host=localhost --opensearch-port=9200  --opensearch-index-prefix=magento2 --opensearch-timeout=15`

<img width="1365" height="229" alt="image" src="https://github.com/user-attachments/assets/9662a209-fa12-4fda-a386-c6f9f8e99fc9" />

