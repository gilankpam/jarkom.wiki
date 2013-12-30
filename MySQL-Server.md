## Installasi

`apt-get install mysql-server`

## Remote Mysql

### Memperbolehkan akses mysql dari luar

Edit konfigurasi mysql di `/etc/mysql/my.cf` comment pada baris `bind 127.0.0.1`

### Membuat database

```
mysql -u root -p
```
```
> CREATE DATABASE test_db;
```

### Tambahkan remote user pada database 'test_db'

```
> GRANT ALL PRIVILEGES ON test_db.* TO user@host IDENTIFIED BY 'password';
```
