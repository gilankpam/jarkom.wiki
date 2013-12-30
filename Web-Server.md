### Install LAMP stack debian

***

Apache

`sudo apt-get install apache2`

Install php dan teman-temannya

`sudo apt-get install php5 php5-mysql libapache2-mod-php5`

Install wordpress dengan domain gilankpam.com

Tambah virtual host apache dan bikin folder

`/etc/apache2/sites-available/gilankpam.com`

```
<VirtualHost *:80>
    ServerName gilankpam.com
    DocumentRoot /var/www/gilankpam.com/public_html
</VirtualHost>
```

`sudo mkdir /var/www/gilankpam.com/public_html -p`

`cd /var/www/gilankpam.com/public_html`

Download wordpress

`sudo wget http://wordpress.org/latest.tar.gz`

Extract file

`sudo tar xfvz latest.tar.gz && mv wordpress/* . && rm -r wordpress`

Bukak gilankpam.com di web browser
