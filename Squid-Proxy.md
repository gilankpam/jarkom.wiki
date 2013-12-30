# Installasi dan konfigurasi squid proxy pada debian 7

## Installasi

`apt-get install squid3`

## Konfigurasi (minimal)

Tambahkan acl untuk network yang akan menggunakan squid proxy, contoh 192.168.1.0/24, tambahkan line berikut pada /etc/squid3/squid.conf

`acl localnet src 192.168.1.0/24`

`http_access allow localnet`

## Restart squid proxy

`/etc/init.d/squid3 restart`

