# Code
The code is written in php using netbeans IDE. You can start editing by download the repository and netbeans IDE. Then simply by opening the project in netbeans can you start contributing.

# Database
We are now using MySQL. Install MySQL and create a new database called 'nocheck' and then import the file 'localhost_nocheck_newest.sql'. Then you need to put the database username and password into config file 'config/config.php', modify these two lines:
```php
$config_database_username = "root";
$config_database_password = "123qwe";
```
For now, since we are using git for collaboration. The config/config.php should contain the main config and all the config variables. Since some of the config value varies between different machine, I added another file called config/config.private.php. This php file is ignored by git. And variables set in this file override the value in config.php. 

# Apache2
We need to change config file to enable rewrite
```
sudo a2enmod rewrite
```
Then open the config file, for example, /etc/apache2/sites-enabled/000-default, and then change "AllowOverride"
```
    <Directory /var/www/>
            Options Indexes FollowSymLinks MultiViews
            # changed from None to FileInfo
            AllowOverride FileInfo
            Order allow,deny
            allow from all
    </Directory>
```
Then restart the apache2
```
sudo service apache2 restart
```