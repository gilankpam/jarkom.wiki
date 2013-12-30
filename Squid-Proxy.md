# Installasi dan konfigurasi squid proxy pada debian 7

## Installasi

`apt-get install squid3`

## Konfigurasi (minimal)

Tambahkan acl untuk network yang akan menggunakan squid proxy, contoh 192.168.1.0/24, tambahkan line berikut pada /etc/squid3/squid.conf

```
acl localnet src 192.168.1.0/24
http_access allow localnet
```

Jika server terkoneksi dibelakang firewall (harus pake proxy kayak di UNY) tambahkan cache_peer pada

```
cache_peer proxy.uny.ac.id parent 3128 0 default
```

Tambahkan iptables rule supaya trafic yang masuk diredirect ke proxy

```
iptables -t nat -A PREROUTING -s 192.168.1.0/24 -i eth1 -p tcp -m tcp -j REDIRECT --to-ports 3128
iptables -t nat -A OUTPUT -s 192.168.1.0/24 -p tcp -m owner ! --uid-owner 13 -m tcp -j REDIRECT --to-ports 3128
```

## Restart squid proxy

`/etc/init.d/squid3 restart`

