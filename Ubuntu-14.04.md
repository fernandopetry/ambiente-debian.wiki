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

```