# Introduction #

Let's setup LAMP and laravel. 

Enable mod_rewrite for Apache 2.4 (read [How to enable mod_rewrite for Apache 2.2](http://stackoverflow.com/questions/869092/how-to-enable-mod-rewrite-for-apache-2-4), [Enabling mod_rewrite on Windows Apache for URL rewriting](https://webdevdoor.com/php/mod_rewrite-windows-apache-url-rewriting).

See [Grant privilegies](https://github.com/componavt/piwidict/wiki/Getting-started-Piwidict#grant-privilegies) in Piwidict project.

See Laravel [installation](https://laravel.com/docs/5.0#server-requirements).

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


## Ubuntu 17.04 ##

```
sudo apt-get update
sudo apt-get install php-mbstring php-xml php-curl
cd path-to-dictorpus-project
composer update
php artisan key:generate
php artisan cache:clear
```

If laravel is failing check the log file to see the cause:
```
dictorpus-project/storage/logs/laravel.log
```

# MySQL #
```
CREATE USER 'vepkar_user'@'localhost' IDENTIFIED BY 'some password';
GRANT ALL ON vepkar.* TO vepkar_user@'localhost' identified by 'some password';
FLUSH PRIVILEGES;
```
