### Apache
```SHELL
sudo apt install apache2
echo "ServerName localhost" | sudo tee /etc/apache2/conf-available/fqdn.conf
sudo a2enconf fqdn

# adicionar:: 127.0.0.1 localhost
sudo nano /etc/hostname
```

### PHP
```SHELL
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
sudo apt-get install -y apache2
sudo ufw allow in "Apache Full"
sudo apt-get install -y mysql-server

# After running this command, select (Y), option 2, then (Y) for the rest of the prompts.
sudo mysql_secure_installation

sudo apt install -y php5.6 libapache2-mod-php5.6 php5.6-curl php5.6-gd php5.6-mbstring php5.6-mcrypt php5.6-mysql php5.6-xml php5.6-xmlrpc php5.6-phalcon php5.6-imagick php5.6-memcache php5.6-memcached php5.6-redis

# This will, and should, return a "does not exist!" message.
sudo a2dismod php7.0

# This will, and should, return a "already enabled" message.
sudo a2enmod php5.6

sudo systemctl restart apache2
```

memcache
redis-server