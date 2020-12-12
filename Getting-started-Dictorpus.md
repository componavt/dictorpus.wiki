# Introduction #
Read WAMP & LAMP how to install Apache, PHP and MySQL tutorials: Windows ([superuser](http://superuser.com/questions/748117/how-to-manually-install-apache-php-and-mysql-on-windows),
[in Russian](http://www.softtime.ru/article/index.php?id_article=95)), Ubuntu ([one page](http://howtoubuntu.org/how-to-install-lamp-on-ubuntu)).

Ubuntu: [Setting up virtual host](http://askubuntu.com/questions/128658/setting-up-virtual-host).

Windows: Open file `httpd.conf`
```
gvim "C:\w\Apache Software Foundation\Apache2.2\conf\httpd.conf" 
```
Add the following text to `httpd.conf` (`/etc/apache2/sites-available/dictorpus.conf` in Ubuntu):
```
<VirtualHost *:80>
    ServerName local.dictorpus.com

    ServerAdmin webmaster@localhost
    DocumentRoot "/data/all/projects/git/dictorpus/public"

    DirectoryIndex index.php index.html index.htm

    <Directory "/data/all/projects/git/dictorpus/public">
        Options Indexes FollowSymLinks
        AllowOverride all
        Require all granted
    </Directory>

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
  * Restart Apache.
  * sudo apt-get install php-intl # Internationalization extension, see [stackoverflow](https://stackoverflow.com/a/42243651/1173350)
  * sudo vim /etc/php/7.4/apache2/php.ini # enable: "extension=intl"
  * sudo apt-get install php-xml php-mysql 
  * sudo /etc/init.d/apache2 restart 

### Enable Apache mod_rewrite ###

Let's setup LAMP and Laravel. 

Enable mod_rewrite for Apache 2.4 (read [How to enable mod_rewrite for Apache 2.2](http://stackoverflow.com/questions/869092/how-to-enable-mod-rewrite-for-apache-2-4), [Enabling mod_rewrite on Windows Apache for URL rewriting](https://webdevdoor.com/php/mod_rewrite-windows-apache-url-rewriting)).

[Stack Overflow recommends](https://stackoverflow.com/a/5758551/1173350) in Ubuntu:
```
sudo a2enmod rewrite
sudo /etc/init.d/apache2 restart
```

### Optimize LAMP ###
[Optimizing and Fine-Tuning Your LAMP Server](http://blog.udacity.com/2015/03/optimizing-fine-tuning-lamp-server.html)
```
sudo apt-get install mysqltuner
```

### Git code  ###
Clone this Git repository to your local folder `./dictorpus`.

```
$ git clone https://github.com/componavt/dictorpus.git
```

### .env  ###
Open the folder ./dictorpus, 
copy the file with settings [`.env.example`](https://github.com/componavt/dictorpus/blob/master/.env.example) to `.env`

Replace `dictorpus_pass` by your password:
```
DB_DATABASE=dictorpus
DB_USERNAME=dictorpus_user
DB_PASSWORD=dictorpus_pass
```

### Grant privilegies ###

Dictorpus works with one user in MySQL:
  * **DB_USERNAME** can edit the database.

Add this user to the MySQL database. Grant privileges at database levels. Open MySQL command-line and run commands:
```
mysql>
DROP user 'dictorpus_user'@'localhost';
CREATE USER 'dictorpus_user'@'localhost' IDENTIFIED BY 'dictorpus_pass';
ALTER USER 'dictorpus_user'@'localhost' IDENTIFIED BY 'dictorpus_pass';
GRANT SELECT, INSERT, UPDATE, CREATE, DELETE, INDEX ON dictorpus.* To 'dictorpus_user'@'localhost';
FLUSH PRIVILEGES;
```

See [Grant privilegies](https://github.com/componavt/piwidict/wiki/Getting-started-Piwidict#grant-privilegies) in Piwidict project.

If there is a problem with MySQL root password, see [this article](https://askubuntu.com/a/1065612/493153).

## Laravel (Ubuntu 20.04) ##
See Laravel [installation](https://laravel.com/docs/5.0#server-requirements).

  * sudo apt-get update
  * sudo apt-get install php-xml php-mysql php-mbstring php-xml php-curl php-tokenizer php-json php-bcmath

  * ?sudo gvim /etc/php/7.4/cli/php.ini # enable: "extension=intl"
  * ?sudo vim /etc/php/7.4/apache2/php.ini 

```
cd path-to-dictorpus-project
composer update
php artisan key:generate
php artisan cache:clear
```

If laravel is failing check the log file to see the cause:
```
dictorpus-project/storage/logs/laravel.log
```

See [Project setup](https://github.com/componavt/lexpoint/wiki/Project-setup) in Lexpoint.

## Windows ##
Read [How To easy install Apache 2.4 and PHP 7 on Windows](http://www.awesomeprojects.xyz/2016/05/how-to-manually-install-apache-24-and.html).

[Installing Apache 2.4 and PHP 7 for Development on Windows](https://danielarancibia.wordpress.com/2015/09/27/installing-apache-2-4-and-php-7-for-development-on-windows/).

Apache http.conf should be:
```
DocumentRoot "E:/all/projects/git/dictorpus"
<Directory "E:/all/projects/git/dictorpus">
...
</Directory>

<VirtualHost *:80>
   DocumentRoot  E:/all/projects/git/dictorpus/public
</VirtualHost>
```